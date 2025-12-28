<div align="center">
  <h1>🗂️  LDAPDump</h1>
  <p>
    Enumerate and export Active Directory objects using LDAP and generate standalone, sortable HTML reports.<br/>
    Designed for non-hardened Active Directory environments with standard domain user/credential.
  </p>

<p style="border:2px solid #ff003c; padding:12px; background:#12000a;">
  ⚠️🚨 <strong>LEGAL and AUTHORIZATION WARNING</strong> 🚨⚠️<br/>
  This feature interacts with <strong>directory services and authentication infrastructure</strong>.</br>

  You <strong>MUST</strong> have <u>explicit, written authorization</u> from the system owner
  before performing any enumeration or data collection.<br/>
  Unauthorized use against networks or systems you do not own or have permission to test
  may be <strong>illegal</strong> and could result in serious legal consequences.
</p>

</div>


<hr/>

<div align="center">
  <h2>🚀 Workflow</h2>
  <pre>
Target Input (Single IP or CIDR /24)
              │
              ▼
[1] Network Discovery → Same subnet: ARP sweep · Else: TCP probe on 389
              │
              ▼
[2] LDAP Service Check → Plain LDAP (389), basic bind validation
              │
              ▼
[3] RootDSE Query → read defaultNamingContext · derive domain NETBIOS
              │
              ▼
[4] Credentials → prompt for domain user (auto-normalized to user@domain.tld if needed)
              │
              ▼
[5] Authenticated Bind → retry logic on TCP and bind
              │
              ▼
[6] Paged Enumeration → RFC 2696 paging (cookie-based loop)
              │
              ▼
[7] Data Buckets → Users · Groups · Computers · Policy · Trusts · GPO
              │
              ▼
[8] HTML Reports → /evil/LDAP/<NETBIOS>/domain_*.html
              │
              ▼
[9] On-screen Log → live progress · scrollable viewer at the end
  </pre>
</div>

</hr>
<div align="center">

<h2>✅ Configuration of non-hardened Active Directory</h2>
<p>
On a standard, non-hardened Active Directory, the following conditions are typically sufficient
to perform a full LDAP enumeration and generate the HTML dumps:
</p>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Expected State</th>
      <th>Why it Matters</th>
      <th>Used by this Module</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>LDAP Port</td>
      <td>TCP 389 reachable</td>
      <td>The enumeration uses plain LDAP. If only LDAPS (636) is allowed, the dump will fail.</td>
      <td>✔️ Required (transport)</td>
    </tr>
    <tr>
      <td>Account Type</td>
      <td>Standard domain user</td>
      <td>By default, authenticated users can read most directory objects and attributes.</td>
      <td>✔️ Required (default AD permissions)</td>
    </tr>
    <tr>
      <td>LDAP Signing</td>
      <td>Not required</td>
      <td>If <em>LDAP server signing requirements</em> is set to <strong>Require</strong>, unsigned binds are rejected.</td>
      <td>✔️ Leveraged (unsigned bind allowed)</td>
    </tr>
    <tr>
      <td>Channel Binding</td>
      <td>Not enforced</td>
      <td>Strict CBT enforcement blocks non-bound LDAP/LDAPS clients.</td>
      <td>✔️ Leveraged (legacy compatibility)</td>
    </tr>
    <tr>
      <td>Anonymous LDAP</td>
      <td>Not needed</td>
      <td>The dump relies on authenticated binds, not anonymous access.</td>
      <td>❌ Not used</td>
    </tr>
    <tr>
      <td>LDAP Paging</td>
      <td>Enabled (default)</td>
      <td>Allows large directories to be enumerated using paged results and cookies.</td>
      <td>✔️ Used (standard LDAP mechanism)</td>
    </tr>
    <tr>
      <td>ACL Defaults</td>
      <td>Authenticated Users = read</td>
      <td>Common attributes (users, groups, computers, GPOs, policies) remain readable.</td>
      <td>✔️ Leveraged (broad read access)</td>
    </tr>
  </tbody>
</table>

<p>
<strong>Summary:</strong> reachable LDAP (389) + unsigned LDAP allowed + default read ACLs
+ a normal domain user = full directory dump on a non-hardened AD.
</p>

<hr/>

<h2>📁 Output Files</h2>
<p>
All generated reports are stored on the SD card under:
<code>/evil/LDAP/&lt;NETBIOS&gt;/</code>
</p>

<table>
  <thead>
    <tr><th>File</th><th>Content</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>domain_users.html</code></td>
      <td>Domain users</td>
      <td>Account names, group membership, logon timestamps, password flags, SPNs.</td>
    </tr>
    <tr>
      <td><code>domain_groups.html</code></td>
      <td>Domain groups</td>
      <td>Group hierarchy, members, creation and modification timestamps.</td>
    </tr>
    <tr>
      <td><code>domain_computers.html</code></td>
      <td>Computer accounts</td>
      <td>Hostnames, OS versions, machine flags, last logon data.</td>
    </tr>
    <tr>
      <td><code>domain_policy.html</code></td>
      <td>Password & lockout policy</td>
      <td>Password age, length, history, lockout rules, machine quota.</td>
    </tr>
    <tr>
      <td><code>domain_trusts.html</code></td>
      <td>Trust relationships</td>
      <td>External and forest trusts with direction and type.</td>
    </tr>
    <tr>
      <td><code>domain_gpo.html</code></td>
      <td>Group Policy Objects</td>
      <td>GPO names, paths, extensions, versioning, timestamps.</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>❓ FAQ</h2>
</div>
<h3>❔ What is Active Directory?</h3>
<p>
Active Directory (AD) is Microsoft’s centralized directory service used in corporate networks.
It stores information about <strong>users, computers, groups, policies, and trust relationships</strong>,
and controls authentication and authorization across the domain.
</p>
<p>
In most enterprise environments, Active Directory is the backbone of identity management.
</p>

<hr/>

<h3>❔ What kind of data does this LDAP dump retrieve?</h3>
<p>
This dump extracts <strong>readable directory metadata</strong> from Active Directory using LDAP.
Typical data includes:
</p>
<ul>
  <li>User accounts (names, logon names, group membership, timestamps, flags)</li>
  <li>Group structures and nested memberships</li>
  <li>Computer accounts and operating system details</li>
  <li>Password and lockout policies (domain-wide)</li>
  <li>Trust relationships with other domains or forests</li>
  <li>Group Policy Objects (GPOs) and their configuration paths</li>
</ul>
<p>
<strong>No passwords are retrieved.</strong> The dump only collects what a normal domain user
is allowed to read by default.
</p>

<hr/>

<h3>❔ Why does this work with a normal domain user?</h3>
<p>
In a default Active Directory configuration, the <em>Authenticated Users</em> group has
read access to a large portion of the directory.
</p>
<p>
This is intentional and required for Windows to function properly (logons, group resolution,
policy application). As a result, even low-privileged users can enumerate a significant amount
of information unless the domain has been explicitly hardened.
</p>

<hr/>

<h3>❔ Why does it fail or stop early?</h3>
<p>
The most common reasons are:
</p>
<ul>
  <li><strong>LDAP signing required:</strong> the Domain Controller refuses unsigned LDAP binds.</li>
  <li><strong>Channel Binding enforced:</strong> non-compliant LDAP/LDAPS clients are rejected.</li>
  <li><strong>Port 389 blocked:</strong> LDAP is only accessible via LDAPS (636).</li>
  <li><strong>Invalid credentials:</strong> wrong username, password, or domain format.</li>
  <li><strong>Network filtering:</strong> firewalls block direct access to the DC.</li>
</ul>
<p>
In hardened environments, these protections are expected and effectively prevent this type of enumeration.
</p>

<hr/>

<h3>❔ Does this perform any exploitation?</h3>
<p>
No. This module performs <strong>enumeration only</strong>.
It does not modify directory objects, change passwords, exploit vulnerabilities,
or perform privilege escalation by itself.
</p>

<p>
However, valid credentials are required to operate. On the Cardputer platform,
those credentials can be obtained <em>outside of this module</em> using other techniques,
such as NTLMv2 capture via <strong>Responder</strong> or <strong>WPAD Abuse</strong>.
</p>

<p>
If an NTLMv2 hash is captured and successfully cracked (if the password
exists in a wordlist), the recovered username and password can then be used to authenticate
and run this LDAP enumeration if it's a domain user.
</p>

<p>
<strong>Important:</strong> this LDAP dump module itself <em>requires</em> a valid
user/password pair to function. It does not capture hashes, crack passwords,
or bypass authentication ! it only leverages already obtained credentials
to query directory data.
</p>


<hr/>

<h3>❔ Is this noisy or detectable?</h3>
<p>
LDAP enumeration is generally considered <strong>low-noise</strong>.
However, large paged queries may appear in:
</p>
<ul>
  <li>Domain Controller LDAP logs</li>
  <li>Advanced EDR or SIEM correlation rules</li>
</ul>
<p>
In most environments, this activity blends in with normal directory usage unless strict monitoring is enabled.
Remember that you are not allowed to perform this kind of enumeration without written autorization.
</p>

<hr/>

<h3>❔ When is this useful during a pentest?</h3>
<p>
This dump is typically performed during the <strong>reconnaissance</strong> or
<strong>post-compromise</strong> phase to:
</p>
<ul>
  <li>Understand the domain structure</li>
  <li>Identify high-value users and groups</li>
  <li>Spot misconfigurations (weak policies, excessive privileges)</li>
  <li>Prepare further attack paths (Kerberos, delegation, GPO abuse, trust abuse)</li>
</ul>

<p><em>

