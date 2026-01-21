<div align="center">
  <h1>🔐 Crack NTLMv2 (Offline)</h1>
  <p>
    Embedded NTLMv2 offline password cracking engine for Evil-Cardputer.<br/>
    Optimized for low RAM, SD-based wordlists, and real-time UI feedback.
  </p>
</div>

<hr/>

<h2>📖 Overview</h2>
<p>
This module implements an <strong>offline NTLMv2 password cracking engine</strong>
directly on the ESP32 (M5Stack Cardputer).
</p>

<p>
It is designed to process NTLMv2 challenge-response hashes previously captured
via legitimate security assessments (e.g. SMB relay, Responder, LLMNR poisoning).
</p>

<p>
The cracking process is entirely <strong>offline</strong>:
no authentication attempts are sent to the target system.
</p>

<hr/>

<h2>🎯 Supported Hash Format</h2>

<p>
Each line in <code>ntlm_hashes.txt</code> must follow the standard NTLMv2 format:
</p>

<pre>
username::DOMAIN:SERVER_CHALLENGE:NT_PROOF:NTLMv2_BLOB
</pre>

<p>
Example:
</p>

<pre>
alice::CORP:1122334455667788:9f1c...e42a:0101000000000000...
</pre>

<hr/>

<h2>🧠 How NTLMv2 Works (Simplified)</h2>

<ol>
  <li>Password → UTF-16LE → MD4 → NT Hash</li>
  <li>NT Hash + (USERNAME + DOMAIN) → HMAC-MD5 → NTLMv2 Key</li>
  <li>NTLMv2 Key + (ServerChallenge || Blob) → HMAC-MD5</li>
  <li>Result compared to captured NT Proof</li>
</ol>

<p>
If the computed proof matches the captured one, the password is valid.
</p>

<hr/>

<h2>⚙️ Implementation Details</h2>

<ul>
  <li>Custom <strong>MD4</strong> implementation (NT hash)</li>
  <li>Ultra-light <strong>MD5</strong> optimized for ESP32</li>
  <li>Optimized <strong>HMAC-MD5</strong> (no heap churn)</li>
  <li>Minimal dynamic allocations (low RAM footprint)</li>
  <li>Wordlist streamed line-by-line from SD card</li>
</ul>

<p>
All cryptographic operations are performed locally on the device.
</p>

<hr/>

<h2>📂 Files & Storage</h2>

<table>
  <thead>
    <tr>
      <th>Path</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/evil/NTLM/ntlm_hashes.txt</code></td>
      <td>Captured NTLMv2 hashes</td>
    </tr>
    <tr>
      <td><code>/evil/NTLM/ntlm_wordlist.txt</code></td>
      <td>Password wordlist</td>
    </tr>
    <tr>
      <td><code>/evil/NTLM/ntlm_found.txt</code></td>
      <td>Recovered credentials</td>
    </tr>
  </tbody>
</table>

<p>
If files do not exist, default structures are automatically created.
</p>

<hr/>

<h2>🖥️ User Interface</h2>

<p>
The cracking UI provides real-time feedback:
</p>

<ul>
  <li>Current user being tested</li>
  <li>Number of passwords tried</li>
  <li>Progress bar (wordlist position)</li>
  <li>Hashrate (H/s)</li>
  <li>Immediate success / failure feedback</li>
</ul>

<p>
Controls:
</p>

<ul>
  <li><strong>ENTER</strong>: skip current user</li>
  <li><strong>BACKSPACE</strong>: abort cracking process</li>
</ul>

<hr/>

<h2>🧹 NTLMv2 Hash Cleaner</h2>

<p>
A dedicated cleanup utility is included to sanitize hash files:
</p>

<ul>
  <li>Removes duplicate <code>user::domain</code> entries</li>
  <li>Filters malformed or invalid lines</li>
  <li>Uses 64-bit FNV-1a hashing (low RAM)</li>
  <li>Live progress UI + cancel support</li>
</ul>

<p>
This is especially useful after large Responder or relay captures.
</p>

<hr/>

<h2>⚠️ Limitations</h2>

<ul>
  <li>Wordlist-based (no brute-force masks)</li>
  <li>ESP32 performance ≪ GPU / CPU rigs</li>
  <li>Best suited for weak / reused passwords</li>
</ul>

<p>
This module is intended for:
</p>

<ul>
  <li>Field validation</li>
  <li>Quick wins during engagements</li>
  <li>Educational demonstrations</li>
</ul>

<hr/>

<h2>❓ FAQ</h2>

<h3>Is this an online attack?</h3>
<p>
No. All cracking is done offline against previously captured hashes.
</p>

<h3>Does this replace hashcat?</h3>
<p>
No. This is not a replacement for GPU cracking tools.
It complements them for portability and demonstrations.
</p>

<h3>Why run this on an ESP32?</h3>
<p>
To demonstrate that weak passwords remain weak — even on constrained hardware.
</p>

<hr/>

<h2>⚠️ Legal Warning</h2>

<div style="border:2px solid #ff4444;padding:14px;background:#220000;color:#ffcccc">
  <strong>⚠️ WARNING</strong><br/><br/>
  This module processes authentication material.<br/><br/>
  Use it <strong>only</strong> on systems you own or have explicit authorization to test.<br/><br/>
  Unauthorized use may violate local laws and company policies.
</div>

<hr/>

<h2>📚 References</h2>

<ul>
  <li>MS-NLMP: NTLM Authentication Protocol</li>
  <li>RFC 1320 — MD4 Message-Digest Algorithm</li>
  <li>RFC 2104 — HMAC</li>
  <li>Responder / WPAD capture techniques</li>
</ul>

<hr/>

<p><em>
NTLMv2 was designed to be stronger than NTLM — but passwords remain the weakest link.
</em></p>
