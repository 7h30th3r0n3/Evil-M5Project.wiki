<div align="center">
  <h1>🗂️ SMB Explorer</h1>
  <p>
    A from-scratch <strong>SMB2 client</strong> over WiFi (no external library).<br/>
    Discover SMB file servers on the LAN, authenticate, browse shares, pull files,
    spider for secrets, spray credentials, and map who can read/write what.
  </p>

<hr/>
<h2>🚀 Workflow</h2>
<pre>
  WiFi connected
      |
      v
  1. DISCOVER    find SMB hosts      (ARP sweep, then port 445; names each host)
      |
      v
  2. CONNECT     log in              (anonymous &gt; guest &gt; user / hash / spray)
      |
      v
  3. SHARES      list the shares     (ones you cannot open are tagged LOCK)
      |
      v
  4. ACT on a share:
       - Browse    walk folders, download files to SD
       - Spider    recursive tree + find and peek secrets   --&gt; SD
       - Mirror    recursive download of a folder           --&gt; SD
       - Report    who can read / write each share          --&gt; SD
</pre>
</div>

<p><i>In plain words: it finds the file servers on your network, logs into them, and lets you
look through and copy their shared folders, flag files that look like secrets, and see what you
are allowed to read or change.</i></p>

<hr/>

<h2>🎯 How It Works</h2>
<p>
<b>SMB</b> (Server Message Block) is the protocol Windows, Samba and almost every NAS use to
share files and printers over a network, on TCP port <b>445</b>. SMB Explorer speaks <b>SMB2</b>
directly from the Cardputer: it was written from scratch over a raw WiFi socket, so no PC and
no helper library are involved.<br/><br/>
The tool first <b>finds</b> the file servers on your subnet, then tries to <b>authenticate</b> to
each one (anonymous, guest, then real credentials if you provide them), <b>enumerates the shares</b>
it exposes, and lets you <b>browse and copy</b> their contents to the SD card. On top of the plain
file access it adds the things you actually want during an assessment: a recursive <b>spider</b>
that flags and peeks into secret-looking files, a <b>credential spray</b>, <b>pass-the-hash</b>, and
a one-file <b>report</b> that shows, per share, whether the current identity can read and write.
</p>

<blockquote>
<b>Authorization.</b> SMB Explorer touches file servers and includes credential spraying,
pass-the-hash and an active write-access probe. Use it <b>only</b> on networks and hosts you own
or are explicitly authorized to assess.
</blockquote>

<hr/>

<h2>🛒 Required Hardware</h2>
<p>
None beyond the Cardputer. SMB Explorer works entirely over WiFi, so no Cap HAT is needed. The
device must already be connected to a network (<code>Connect to network</code> in the main menu,
or Wi-Fi SSID/password saved in <code>/evil/config/config.txt</code>).
</p>

<hr/>

<h2>📦 Modules</h2>

<h3>1) Discover</h3>
<p>Opening <b>SMB Explorer</b> scans the local <code>/24</code> for SMB hosts, fast, in two phases.</p>
<ul>
  <li><b>ARP blast</b>: a tiny UDP datagram is sent to every address on the subnet, which makes the
      network stack resolve ARP for all of them at once. Only hosts that answer are kept. This is
      seconds, instead of a port-scan of all 254 addresses.</li>
  <li><b>445 probe</b>: a short-timeout TCP connection to port 445, only on the ARP responders, to
      confirm they actually speak SMB.</li>
  <li><b>Identify</b>: each SMB host is queried once (an NTLM negotiate round) so the list shows
      <code>IP computer-name</code> instead of a bare address.</li>
  <li>A live progress bar shows <code>arp sweep</code> then <code>check 445</code> then <code>identify</code>.</li>
</ul>

<h3>2) Host list</h3>
<p>The responders are shown as a selectable list.</p>
<ul>
  <li>Pick a host and press <code>Enter</code> to connect.</li>
  <li><code>&lt;enter IP&gt;</code> lets you type a target manually (any IP, on or off the local subnet).</li>
  <li>Extra targets can be preloaded from <code>/evil/smb/hosts.txt</code> (one IP per line); they are
      merged into the discovered list.</li>
</ul>

<h3>3) Connect &amp; Authenticate</h3>
<p>On connect the client negotiates SMB2 and then tries to log in, in order:</p>
<table>
  <tr><th>Mode</th><th>How</th></tr>
  <tr><td><b>Anonymous</b></td><td>NTLMSSP anonymous session</td></tr>
  <tr><td><b>Guest</b></td><td>NTLMv2 with an empty password</td></tr>
  <tr><td><b>Login (user/pass)</b></td><td><code>&lt;login user/pass&gt;</code> action, NTLMv2, accepts <code>DOMAIN\user</code></td></tr>
  <tr><td><b>Pass-the-hash</b></td><td><code>&lt;pass the hash&gt;</code> action, NT hash read from SD</td></tr>
  <tr><td><b>Spray</b></td><td><code>&lt;creds spray&gt;</code> action, NTLMv2 wordlist from SD</td></tr>
</table>
<ul>
  <li>The identity in use is shown as a badge in the title bar: <code>[anon]</code>, <code>[guest]</code> or <code>[user]</code>.</li>
  <li><b>SMB signing</b> (HMAC-SHA256) is applied automatically when the server <b>requires</b> it, so
      hardened Windows and Samba targets stay reachable. Servers that do not require it are untouched.</li>
  <li>A server that silently downgrades a real login to a guest session is detected and rejected.</li>
</ul>

<h3>4) Shares</h3>
<p>Once authenticated, the shares are enumerated over the <code>srvsvc</code> named pipe (the same
method Windows uses) and listed.</p>
<ul>
  <li>Each share the current identity <b>cannot</b> open is tagged <b>LOCK</b> (red), probed up front
      so you see what is reachable before clicking.</li>
  <li>Administrative shares (ending in <code>$</code>) are marked locked by default.</li>
  <li>Open a share with <code>Enter</code> to browse it; if it is denied, the tool offers to spray or log in.</li>
</ul>

<h3>5) Browse</h3>
<p>Walk a share like a file manager.</p>
<ul>
  <li>Folders in cyan, files with human-readable sizes (B / K / M / G).</li>
  <li><code>Enter</code> opens a folder or a file; <code>Backspace</code> goes up a level, or leaves the share from the root.</li>
  <li>Open a file to <b>download it to SD</b> (<code>/evil/smb/</code>). Downloads use a pipelined reader
      (several reads in flight at once) so large files are not limited by network round-trip time.</li>
</ul>

<h3>6) Spider (recursive tree + loot) -> SD</h3>
<p>From inside a folder, <code>&lt;spider to SD&gt;</code> walks the whole subtree and records it.</p>
<ul>
  <li>First an <b>extension picker</b> appears: toggle the file types you want to collect, <code>ALL</code>
      to select/deselect everything, <code>(no ext)</code> for extensionless files (id_rsa, known_hosts),
      then <code>START</code>.</li>
  <li>Writes the full tree to <code>/evil/smb/spider_&lt;share&gt;.txt</code> (filtered to your extensions).</li>
  <li>Writes a <b>loot</b> file <code>/evil/smb/loot_&lt;share&gt;.txt</code> listing files whose name matches
      secret/key/config patterns: <code>id_rsa</code>, <code>.kdbx</code>, <code>.pem</code>, <code>.ppk</code>,
      <code>.env</code>, <code>.ovpn</code>, <code>web.config</code>, <code>shadow</code>, <code>.bak</code>,
      <code>password</code>, <code>wallet.dat</code> and more.</li>
  <li><b>Secret peek</b>: small text configs that match are read and lines containing <code>password</code>,
      <code>api_key</code>, <code>secret</code>, <code>token</code>, <code>BEGIN PRIVATE KEY</code>,
      <code>AKIA...</code> etc. are written right next to the hit.</li>
  <li>Iterative (no deep recursion), bounded and memory-safe; <code>Backspace</code> aborts and saves what was found.</li>
</ul>

<h3>7) Mirror (recursive download) -> SD</h3>
<p><code>&lt;mirror to SD&gt;</code> recursively downloads a folder to <code>/evil/smb/mirror/&lt;share&gt;/...</code>,
recreating the directory structure, skipping files larger than a per-file cap. A live counter shows files,
size and skipped count; <code>Backspace</code> aborts.</p>

<h3>8) Report + access matrix -> SD</h3>
<p><code>&lt;report+matrix&gt;</code> writes <code>/evil/smb/report_&lt;ip&gt;.txt</code> with the full recon:</p>
<ul>
  <li>Host IP, computer name, domain, SMB dialect, signing (required / optional), the identity used.</li>
  <li>A per-share <b>access matrix</b>: for each share, <code>R</code> = readable, <code>W</code> = writable.</li>
  <li>The write test creates then immediately deletes a temporary file (delete-on-close), so it leaves
      nothing behind. This is an <b>active</b> check, for authorized targets only.</li>
</ul>

<h3>9) Host info</h3>
<p><code>&lt;host info&gt;</code> shows the server's full computer name, domain, SMB dialect, signing state
and the current identity, unclipped (useful when a long name is truncated in the lists).</p>

<h3>10) Credential spray</h3>
<p><code>&lt;creds spray&gt;</code> tries an NTLMv2 wordlist from the SD with a live progress bar and the
current <code>user:pass</code> on screen.</p>
<ul>
  <li><b>Combo mode</b>: if both <code>/evil/smb/smb_users.txt</code> and <code>/evil/smb/smb_pass.txt</code>
      exist, it tries users &times; passwords.</li>
  <li><b>Pairs mode</b>: otherwise it reads <code>/evil/smb/smb_creds.txt</code>, one <code>user:password</code> per line.</li>
  <li>A built-in common SMB list can be dropped on the card with the <code>smb_seed</code> serial command
      (12 users &times; 20 passwords = 240 attempts).</li>
  <li>A <b>lockout guard</b> stops after 300 attempts. Successful logins are appended to
      <code>/evil/smb/smb_hits.txt</code>.</li>
  <li>If a share was denied, the tool offers to spray automatically, then to log in manually.</li>
</ul>

<h3>11) Pass-the-hash</h3>
<p><code>&lt;pass the hash&gt;</code> authenticates with an <b>NT hash</b> instead of a password. The hash
always comes from a capture file on the SD, never keyboard entry.</p>
<ul>
  <li>Put hashes in <code>/evil/smb/smb_hashes.txt</code>, one per line, in either format:
    <pre>
user:nthash                 (nthash = 32 hex)
DOMAIN\user:rid:lm:nt:::     (pwdump / secretsdump output)</pre></li>
  <li>The action lists the entries; pick one to authenticate.</li>
  <li>The firmware does not dump hashes itself. Get them from a SAM/NTDS dump
      (<code>secretsdump</code>, <code>mimikatz lsadump</code>, <code>pwdump</code>) or from a Samba box
      with <code>pdbedit -L -w</code>.</li>
</ul>

<hr/>

<h2>📁 SD Card</h2>
<pre>
/evil/smb/
  hosts.txt                 <- extra target IPs to merge into discovery
  smb_users.txt             <- usernames for combo spray
  smb_pass.txt              <- passwords for combo spray
  smb_creds.txt             <- user:password pairs for spray
  smb_hashes.txt            <- NT hashes for pass-the-hash
  smb_hits.txt              <- successful spray results
  spider_&lt;share&gt;.txt         <- recursive tree (spider)
  loot_&lt;share&gt;.txt           <- secret-looking files + peeked lines
  mirror/&lt;share&gt;/...         <- mirrored files
  report_&lt;ip&gt;.txt            <- recon + R/W access matrix
  session.log               <- timestamped action log
</pre>
<p>Template files (<code>smb_creds.txt</code>, <code>smb_hashes.txt</code>) are created with comments the
first time you use the matching feature, so you have somewhere to paste your wordlists.</p>

<hr/>

<h2>⌨️ Keyboard Shortcuts</h2>
<table>
  <tr><th>Context</th><th>Keys</th><th>Action</th></tr>
  <tr><td>Any list</td><td><code>;</code> / <code>.</code></td><td>Navigate up / down</td></tr>
  <tr><td>Any list</td><td><code>Enter</code></td><td>Open / select</td></tr>
  <tr><td>Any list</td><td><code>Backspace</code></td><td>Go up / back / leave</td></tr>
  <tr><td>Spider filter</td><td><code>Enter</code> on an item</td><td>Toggle that extension</td></tr>
  <tr><td>Spider filter</td><td><code>Enter</code> on ALL</td><td>Select / deselect everything</td></tr>
  <tr><td>Spider filter</td><td><code>Enter</code> on START</td><td>Launch the spider</td></tr>
  <tr><td>Spider / Mirror / Spray</td><td><code>Backspace</code></td><td>Abort (keeps what was collected)</td></tr>
  <tr><td>Host info</td><td><code>Enter</code> / <code>Backspace</code></td><td>Back</td></tr>
</table>

<hr/>

<h2>🔌 Serial Control</h2>
<p>Every part of SMB Explorer is drivable headless over USB serial (type <code>help</code> for the full list).
Paths use <code>\</code> separators.</p>
<table>
  <tr><th>Command</th><th>Action</th></tr>
  <tr><td><code>smb_discover</code></td><td>ARP sweep + 445 probe, list hosts</td></tr>
  <tr><td><code>smb_test &lt;ip&gt; [guest]</code></td><td>Full pipeline: negotiate / auth / enum / list root</td></tr>
  <tr><td><code>smb_ls &lt;ip&gt; &lt;share&gt; [path]</code></td><td>List one directory</td></tr>
  <tr><td><code>smb_get &lt;ip&gt; &lt;share&gt; &lt;path&gt;</code></td><td>Download a file to SD</td></tr>
  <tr><td><code>smb_login &lt;ip&gt; &lt;share&gt; &lt;user&gt; &lt;pass&gt; [path]</code></td><td>Credentialed login + list</td></tr>
  <tr><td><code>smb_pth &lt;ip&gt; &lt;user&gt; &lt;nthash32&gt; [share]</code></td><td>Pass-the-hash login</td></tr>
  <tr><td><code>smb_spray &lt;ip&gt; [share]</code></td><td>Spray the SD wordlist</td></tr>
  <tr><td><code>smb_seed [force]</code></td><td>Write common SMB user/pass lists to SD</td></tr>
  <tr><td><code>smb_report &lt;ip&gt;</code></td><td>Recon + R/W access matrix to SD</td></tr>
  <tr><td><code>smb_write &lt;ip&gt; &lt;share&gt; [path]</code></td><td>Write-access test (active)</td></tr>
  <tr><td><code>smb_spider &lt;ip&gt; &lt;share&gt; [path]</code></td><td>Recursive tree + loot to SD</td></tr>
  <tr><td><code>smb_mirror &lt;ip&gt; &lt;share&gt; [path]</code></td><td>Recursive download to SD</td></tr>
</table>

<hr/>

<h2>🔧 Technical Details</h2>
<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>Transport</td><td>Direct-TCP (port 445), 4-byte length prefix, raw WiFi socket</td></tr>
  <tr><td>Dialects offered</td><td>SMB 2.0.2 and 2.1</td></tr>
  <tr><td>Authentication</td><td>NTLMSSP: anonymous, guest NTLMv2, user NTLMv2, pass-the-hash</td></tr>
  <tr><td>NTOWFv2</td><td>HMAC-MD5(MD4(UTF16(pass)), UTF16(UPPER(user)) + UTF16(domain))</td></tr>
  <tr><td>Signing</td><td>HMAC-SHA256, armed only when the server sets SIGNING_REQUIRED</td></tr>
  <tr><td>Share enum</td><td>DCE/RPC over the <code>srvsvc</code> pipe, NetrShareEnum level 1</td></tr>
  <tr><td>Read</td><td>Credit-aware pipeline, up to 8 reads in flight, 8K chunks</td></tr>
  <tr><td>Discovery</td><td>UDP-triggered ARP across the /24, then 445 probe (400 ms cap)</td></tr>
  <tr><td>Write probe</td><td>CREATE with FILE_CREATE + DELETE_ON_CLOSE (leaves nothing)</td></tr>
</table>

<hr/>

<h2>⚖️ Disclaimer</h2>
<p>
Use strictly for <b>authorized security testing and research</b>.<br/>
Discovery and read access are passive; credential spraying, pass-the-hash and the write probe are
<b>active</b> operations against the target.<br/>
Only use SMB Explorer on servers you own or have explicit written authorization to assess.
</p>

<hr/>

<h2>❓ FAQ</h2>

<h3><b>Discovery found fewer hosts than I expected.</b></h3>
<p>
Discovery only lists devices that answer ARP and then accept a TCP connection on port 445. Hosts that
are asleep, firewalled, or not sharing anything over SMB will not appear. You can always add a target by
hand with <code>&lt;enter IP&gt;</code> or in <code>hosts.txt</code>.</p>

<h3><b>A share shows LOCK. What does that mean?</b></h3>
<p>
The current identity (anonymous / guest / your login) cannot open that share. Try <code>&lt;login user/pass&gt;</code>,
<code>&lt;pass the hash&gt;</code> or <code>&lt;creds spray&gt;</code>; the LOCK tags refresh after a successful login.</p>

<h3><b>Does it support SMB1 or SMB3?</b></h3>
<p>
It speaks SMB2 (2.0.2 / 2.1). SMB1 is not implemented. SMB3 is intentionally not offered so that message
signing is always HMAC-SHA256, which keeps the client small and correct; SMB3 encryption was never used by
this tool anyway. Modern Windows and Samba still negotiate 2.1 happily.</p>

<h3><b>Can I pass-the-hash with a hash captured by Responder?</b></h3>
<p>
No. Responder-style captures are <b>NetNTLMv2</b> challenge/response values, which cannot be replayed as a
hash. Pass-the-hash needs the raw <b>NT hash</b> from a SAM/NTDS dump (secretsdump, mimikatz, pwdump, or
<code>pdbedit -L -w</code> on Samba). A NetNTLMv2 capture must be cracked offline instead.</p>

<h3><b>Is the write test safe?</b></h3>
<p>
It creates a uniquely-named temporary file with delete-on-close set, so the server removes it automatically.
It is still a write to the target, so only run it where you are authorized to.</p>

<h3><b>Why is my credential spray capped at 300 tries?</b></h3>
<p>
To avoid locking out accounts. Account lockout policies trigger after a handful of failures; a runaway spray
can lock every account it touches. Keep wordlists small and targeted; the built-in <code>smb_seed</code> list
is sized to stay under the cap.</p>
