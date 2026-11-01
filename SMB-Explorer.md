<div align="center">
  <h1>🗂️ SMB Explorer</h1>
  <p>
    A from-scratch <strong>SMB2 client</strong> over WiFi (no library).<br/>
    Discover SMB hosts on the LAN, authenticate, browse shares, pull files, spider for loot, and map access - all from the device.
  </p>
</div>

<hr/>

> **Scope / authorization.** SMB Explorer talks to file servers (NAS, Windows, Samba) and includes credential spraying, pass-the-hash and a write-access probe. Use it **only on networks and hosts you own or are explicitly authorized to assess.**

<h2>🚀 Workflow</h2>

<pre>
WiFi (STA, connected)
      │
      ▼
[1] Discover  → ARP blast the /24, then TCP-probe 445 on responders only
      │
      ▼
[2] Connect   → SMB2 negotiate (2.0.2 / 2.1) + NTLMSSP
      │          anonymous → guest → (optional) user / pass-the-hash / spray
      ▼
[3] Shares    → srvsvc enum, per-share access tags (LOCK = denied)
      │
      ▼
[4] Browse    → navigate folders, download files to SD
      │
      ├── Spider  → recursive tree + loot finder (+secret peek) → SD
      ├── Mirror  → recursive download → SD
      └── Report  → recon + R/W access matrix → SD
</pre>

<hr/>

<h2>🔎 Discovery</h2>

Launch **SMB Explorer** from the menu. It scans the local `/24` in two fast phases:

1. **ARP sweep** - a tiny UDP datagram is sent to every address (this makes the stack resolve ARP the thread-safe way); only hosts that actually answer become live. Seconds, not a per-host port-scan of all 254 addresses.
2. **445 probe** - a short-timeout TCP check on port 445, only on the ARP responders.

Each SMB host is then **identified** (one quick NTLM round) so the host list shows `IP  computer-name`. You can also:

- pick a host and connect,
- `<enter IP>` to target a host manually,
- drop extra targets in `/evil/smb/hosts.txt` (one IP per line) to merge them into the list.

<h2>🔐 Authentication</h2>

On connect the client tries, in order:

| Mode | How |
|------|-----|
| **Anonymous** | NTLMSSP anonymous Type-3 |
| **Guest** | NTLMv2 with an empty password |
| **User / password** | `<login user/pass>` - NTLMv2, accepts `DOMAIN\user` |
| **Pass-the-hash** | `<pass the hash>` - picks an NT hash from SD, never typed by hand |
| **Spray** | `<creds spray>` - tries a wordlist from SD |

- **SMB signing** (HMAC-SHA256) is applied automatically when the server *requires* it, so hardened Windows/Samba targets are reachable; servers that don't require it are untouched.
- A server that silently downgrades a real login to **guest** is detected and rejected.

<h3>Pass-the-hash</h3>

The NT hash always comes from a **capture file on the SD**, never keyboard entry. Put hashes in `/evil/smb/smb_hashes.txt`, one per line, in either format:

```
user:nthash                 (nthash = 32 hex)
DOMAIN\user:rid:lm:nt:::     (pwdump / secretsdump output)
```

`<pass the hash>` lists the entries; pick one to authenticate. (The firmware does not dump hashes itself - get them from secretsdump/mimikatz/pwdump, or `pdbedit -L -w` on a Samba box.)

<h3>Credential spraying</h3>

`<creds spray>` sprays an NTLMv2 wordlist from the SD, with a live **progress bar + current `user:pass`** on screen, and a lockout cap (300 attempts). Two modes:

- **Combo**: if both `/evil/smb/smb_users.txt` and `/evil/smb/smb_pass.txt` exist → users × passwords.
- **Pairs**: otherwise `/evil/smb/smb_creds.txt`, one `user:password` per line.

Seed a ready-made common SMB list to the card from the serial console with `smb_seed` (12 users × 20 passwords = 240 attempts, under the cap). Hits are logged to `/evil/smb/smb_hits.txt`.

<h2>📂 Browsing</h2>

Open a share to navigate it: folders in cyan, files with human-readable sizes, `OK` to open, `DEL` to go up/leave. Shares the current identity can't open are tagged **LOCK**. Open a file to **download it to SD** (`/evil/smb/`). Downloads use a pipelined reader (several reads in flight) so large files are not round-trip-bound.

From inside a folder:

<h3>🕷️ Spider (recursive tree + loot) → SD</h3>

`<spider to SD>` first shows an **extension picker**: toggle the file types you want to collect, `ALL` to select/deselect everything, `(no ext)` for extensionless files (id_rsa, known_hosts…), then **START**. The spider walks the tree iteratively and writes:

- `/evil/smb/spider_<share>.txt` - the full tree (filtered to your extensions).
- `/evil/smb/loot_<share>.txt` - files matching secret/key/config patterns (id_rsa, .kdbx, .env, .ovpn, web.config, shadow…). Small text configs are **peeked**: lines containing `password`, `api_key`, `BEGIN PRIVATE KEY`, tokens… are written next to the hit.

<h3>⬇️ Mirror (recursive download) → SD</h3>

`<mirror to SD>` recursively downloads a folder to `/evil/smb/mirror/<share>/…`, skipping files above a per-file cap.

<h3>📝 Report + access matrix → SD</h3>

`<report+matrix>` writes `/evil/smb/report_<ip>.txt`: host IP, computer name, domain, SMB dialect, signing (required/optional), the identity used, and a per-share **access matrix** - for each share, `R` = readable, `W` = writable. The write probe creates then deletes a temp file (delete-on-close), so it leaves nothing behind (**active check - in scope only on your own targets**).

<h3>ℹ️ Host info</h3>

`<host info>` shows the server's full name / domain / dialect / signing / identity, unclipped.

<hr/>

<h2>💾 SD files</h2>

All under `/evil/smb/`:

| File | Purpose |
|------|---------|
| `hosts.txt` | extra target IPs to merge into discovery |
| `smb_users.txt` + `smb_pass.txt` | combo spray wordlists |
| `smb_creds.txt` | `user:password` pairs for spray |
| `smb_hashes.txt` | NT hashes for pass-the-hash |
| `smb_hits.txt` | successful spray results |
| `spider_<share>.txt` / `loot_<share>.txt` | spider output |
| `mirror/<share>/…` | mirrored files |
| `report_<ip>.txt` | recon + access matrix |
| `session.log` | timestamped action log |

<h2>🔌 Serial control</h2>

Everything is drivable headless over USB serial (type `help` for the full list):

```
smb_discover                         ARP sweep + 445 probe -> hosts
smb_test [ip]                        neg/auth/enum/list-root pipeline
smb_ls   <ip> <share> [path]         list a directory
smb_get  <ip> <share> <path>         download a file to SD
smb_login <ip> <share> <user> <pass> [path]   credentialed login
smb_pth  <ip> <user> <nthash32> [share]       pass-the-hash
smb_spray <ip> [share]               spray the SD wordlist
smb_seed [force]                     write common SMB user/pass lists to SD
smb_report [ip]                      recon + R/W access matrix -> SD
smb_write <ip> <share> [path]        write-access test (active)
smb_spider <ip> <share> [path]       recursive tree + loot -> SD
smb_mirror <ip> <share> [path]       recursive download -> SD
```

<hr/>

<div align="center">
  <sub>Passive discovery and read access by default; spraying, pass-the-hash and the write probe are active - authorized targets only.</sub>
</div>
