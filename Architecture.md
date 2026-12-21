# Architecture V2

Cible : architecture a la Bruce, adaptee aux contraintes d'Evil (pas de PSRAM sur Cardputer, ~80K heap) et au parc de devices existant.

## 1. Couches

```
main.cpp
  -> Kernel (core/)            possede les ressources partagees
       Display / Canvas        un seul owner du framebuffer
       Input                   clavier Cardputer / IMU AtomS3 / tactile CYD-Core2 (via Board)
       Config / Storage        SD / NVS
       RadioArbiter            garantit une seule pile radio residente (WiFi XOR BLE)
       Menu + MenuItems        dispatch par categorie
  -> Modules (modules/)        features isolees, une par fichier
  -> Board (boards/)           pins + display + input + capabilities par carte
  -> HAL (hal/)                acces bas niveau
```

Le noyau APPELLE les modules via une interface. Les modules ne touchent jamais directement WiFi/BLE/Display : ils passent par le noyau. C'est ce qui rend le teardown et l'arbitrage possibles.

## 2. Le contrat Module (coeur du design)

```cpp
struct Module {
  virtual const char* name() const = 0;
  virtual Caps        caps() const = 0;   // WIFI, BLE, SD, HAT_SUBGHZ, ...
  virtual uint16_t    heapBudgetK() const = 0;

  virtual bool enter() = 0;   // alloue ; false si echec (le noyau refuse proprement)
  virtual void loop()  = 0;   // une frame
  virtual void exit()  = 0;   // LIBERE TOUT. appele par le noyau, toujours.
};
```

Pourquoi ca regle les crashs V1 :
- `exit()` est appele par le **noyau**, pas par le module -> impossible d'oublier le teardown.
- `heapBudgetK()` + `caps()` -> le noyau fait un pre-check (heap suffisant ? radio dispo ?) avant `enter()`, et refuse proprement au lieu de crasher (OOM).
- `caps()` declenche l'arbitre : si un module demande BLE alors que WiFi est actif, le noyau descend WiFi avant d'entrer.

## 3. Multi-device (priorite)

Objectif : **un seul codebase, N cartes**, fini les forks par device.

### Board descriptor
Chaque carte fournit un `boards/<board>/board.cpp` + `boards/pinouts/<board>.h` :
```cpp
struct Board {
  // identite + capabilities
  const char* id;            // "cardputer", "atoms3r", "cyd", "core2", "tab5"
  uint32_t    caps;          // KEYBOARD | IMU | TOUCH | SD | HAT_BUS | PSRAM | ...
  // display
  int   width, height; uint8_t rotation; bool hasColor;
  // input
  InputKind input;           // KEYBOARD / IMU_TILT / TOUCH
  // pins (HAT bus, LED, IR, SD...)
  Pins pins;
  // hooks specifiques
  void (*begin)();
};
```
Le noyau lit le Board au boot et adapte display/input/pins. Les modules interrogent `board.caps` (ex : un module NFC s'auto-desactive si `!(caps & HAT_BUS)`).

### Strategie par famille
- **Famille S3** (Cardputer, AtomS3/R, AWOK, CYD, Core2) : meme SoC -> **un codebase, un binaire par board** via envs PlatformIO qui ne changent que le Board + les flags. C'est la ou on tue le plus de forks.
- **Tab5 = ESP32-P4** : autre SoC + WiFi par co-proc C6 + ecran 1280x720. **Meme codebase des modules**, mais **env + HAL separes** (un binaire P4 distinct). On ne vise PAS un binaire unique pour tout.
- **Slaves C3/C5/C6** : co-processeurs, firmware separe (hors de ce repo ou dans un sous-dossier dedie).

### PlatformIO
Un `env` par board. Exemple :
```ini
[env:cardputer]   board = m5stack-stamps3 ; build_flags = -DBOARD_CARDPUTER
[env:atoms3r]     board = m5stack-atoms3  ; build_flags = -DBOARD_ATOMS3R
[env:cyd]         board = esp32dev        ; build_flags = -DBOARD_CYD
[env:tab5]        platform = ... (P4)     ; build_flags = -DBOARD_TAB5
```

## 4. Arbitre radio + budget heap

- `RadioArbiter::acquire(WIFI|BLE)` : descend l'autre pile (deinit(false) BLE / esp_wifi_stop) avant d'allouer, verifie heap avant == heap apres au teardown.
- Table de budget par module (`heapBudgetK()`), pre-check dans le noyau avant `enter()`. Reprend l'idee du garde R2 deja prouve en V1, mais centralise et systematique.

## 5. Migration (strangler-fig, PAS big-bang)

La V1 est deployee et marche. On ne gele pas, on ne reecrit pas d'un coup.

1. **Noyau d'abord** : Display/Input/Config/Menu/RadioArbiter + l'interface Module + le Board descriptor (Cardputer en premier board).
2. **Migrer module par module**, du plus recent au plus vieux (les `src/*.h` de la V1 sont deja a mi-chemin) : chaque module devient un `modules/<sys>/<feat>.cpp` qui implemente `Module`.
3. **Ajouter les boards un par un** une fois le noyau stable (S3-family d'abord, Tab5/P4 ensuite).
4. On peut s'arreter a n'importe quelle etape : chaque module migre gagne son teardown propre.

Reference de ce qui marche deja cote qualite (a reprendre en V2) : le teardown de Wardriving (le plus propre de la V1), les fixs anti-crash recents (releaseBLE=deinit(false), garde heap, teardown portail Karma).
