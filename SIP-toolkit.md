<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
  <h1>SIP Toolkit</h1>
  <p>
    The <strong>Session Initiation Protocol (SIP)</strong> is a signaling protocol used to initiate, modify, and terminate real-time sessions involving voice, video, or messaging commonly found in VoIP infrastructures. It operates over UDP port 5060 by default.
  </p>
  <p>
    This toolkit is designed for security researchers and penetration testers aiming to assess SIP-based systems on local networks. <br>It work when the device is connected via Wi-Fi to a network with a <em>flat LAN architecture</em>, where segmentation is weak or misconfigured.<br> In such environments, poorly isolated VoIP devices, misconfigured PBXs, or unfiltered SIP traffic can be discovered and interacted with. <br>
    <strong>However</strong>, its effectiveness is limited on well-segmented networks (e.g. VLAN isolation), or when SIP signaling is transported over TCP/TLS (e.g.&nbsp;port&nbsp;5061) or via SBCs that restrict direct endpoint interaction.
  </p>

  <!-- ========== 1. GENERAL OVERVIEW ========== -->
  <h2 id="general">General Overview</h2>
  <p>
    <strong>SIP Toolkit</strong> groups five modules for SIP
    reconnaissance and stress tests over UDP&nbsp;5060 :<br>
    <em>- SIP Scanner</em><br> <em>- SIP Enumeration</em><br> <em>- SIP Message Spoof</em><br>
    <em>- SIP Flooding</em><br><em>- SIP Ring All</em>  <br>
    Each module opens its own <code>WiFiUDP</code> socket, streams live status
    to the 240 × 135 px IPS display, and can be aborted at any time with the
    <kbd>Backspace</kbd> key.
  </p>

  <!-- ========== 2. TOOL-BY-TOOL DETAILS ========== -->

  <h2 id="scanner">SIP Scanner</h2>
  <p>
    Sends a minimal <code>OPTIONS</code> packet to every host in a single IP
    or CIDR; increments <em>OK/KO</em> counters depending on the response
    (<code>200&nbsp;OK</code> expected).  <br>
    <strong>Goal:</strong> quickly map live SIP devices and gauge basic service
    responsiveness.
  </p>
  <pre><code>
OPTIONS sip:&lt;IP&gt; SIP/2.0
Via: SIP/2.0/UDP &lt;LHOST&gt;;branch=&lt;B&gt;;rport
From: "Evil-Cardputer" &lt;sip:scan@&lt;LHOST&gt;&gt;;tag=1
To: &lt;sip:&lt;IP&gt;&gt;
Call-ID: &lt;CID&gt;
CSeq: 1 OPTIONS
Max-Forwards: 70
User-Agent: Evil-Cardputer/1.4.2
Content-Length: 0</code></pre>

  <h2 id="enum">SIP Enumeration</h2>
  <p>
    Fires successive <code>INVITE</code>s to discover valid extensions; a hit
    is logged if the PBX replies with <code>401</code>, <code>403</code>, or
    <code>407</code>.  
    Two modes are available: a <em>numeric range</em> (e.g.&nbsp;100–999) or
    an <em>embedded wordlist</em> (FreePBX, 3CX, CUCM defaults, etc.).
  </p>
  <ul>
    <li>Incremental hit logging with green highlight</li>
    <li>40 ms delay between packets to avoid RST/ratelimit issues</li>
  </ul>

  <h2 id="spoof">SIP Message Spoof</h2>
  <p>
    Sends a crafted <code>MESSAGE</code> with arbitrary caller name,
    identifier, and content—handy to test filtering rules on phones or
    soft-phones.
  </p>
  <pre><code>From: "&lt;fake caller&gt;" &lt;sip:&lt;fake&gt;@example.com&gt;;tag=3
Content-Type: text/plain
Content-Length: &lt;len&gt;</code></pre>

  <h2 id="flood">SIP Flooding</h2>
  <p>
    Floods a target IP or CIDR with <code>REGISTER</code> requests,
    at 1 – 50 pps (packets per second).  
    A micro-timed loop honors the requested rate without blocking keyboard
    updates.
  </p>
  <ul>
    <li>Immediate stop on <kbd>Backspace</kbd></li>
    <li>Shows total sent and last IP hit on-screen</li>
  </ul>

  <h2 id="ringall">SIP Ring All</h2>
  <p>
    Broadcasts an <code>INVITE</code> to a whole subnet, lets phones ring for
    <em>n</em> seconds, then issues a <code>CANCEL</code>.  
    Optional SDP body can be added for devices requiring
    <code>Content-Type: application/sdp</code>.
  </p>
  <ul>
    <li>≈ 500 pps burst (<code>delay(2)</code> between INVITEs)</li>
    <li>Stores <code>branch</code> and <code>call-id</code> per host to build
        coherent <code>CANCEL</code>s</li>
  </ul>

  <!-- ========== 3. ADVANCED RESOURCES ========== -->
  <h2 id="resources">Advanced Resources</h2>

  <h3>Standards &amp; Reference Docs</h3>
  <ul>
    <li><a href="https://www.rfc-editor.org/rfc/rfc3261" target="_blank">
        RFC&nbsp;3261 – Session Initiation Protocol</a></li>
    <li><a href="https://www.ietf.org/rfc/rfc3428.txt" target="_blank">
        RFC&nbsp;3428 – SIP MESSAGE Method</a></li>
    <li><a href="https://www.ietf.org/rfc/rfc5626.txt" target="_blank">
        RFC&nbsp;5626 – SIP Outbound (relevant to REGISTER flooding)</a></li>
  </ul>

  <h3>Open-Source Tools for Inspiration</h3>
  <ul>
    <li><a href="https://github.com/EnableSecurity/sipvicious" target="_blank">
        SIPVicious</a> – scanning, enumeration, flooding</li>
    <li><a href="https://github.com/assafmo/sipscan" target="_blank">
        sipscan</a> – fast CIDR scanners</li>
    <li><a href="https://github.com/kgretzky/evilginx2" target="_blank">
        EvilGinx 2</a> – useful for comparing SIP vs. HTTP(S) phishing vectors</li>
  </ul>

  <h3>Reading &amp; Case Studies</h3>
  <ul>
    <li><a href="https://media.ccc.de/v/36c3-10853-voip_is_dead_long_live_voip" target="_blank">
        “VoIP Is Dead, Long Live VoIP” – 36C3</a></li>
    <li><a href="https://www.voip-info.org/asterisk-security/" target="_blank">
        Asterisk Security Guide (voip-info)</a></li>
    <li><a href="https://labs.f-secure.com/archive/sip-security-issues" target="_blank">
        F-Secure Labs – SIP Security Issues</a></li>
  </ul>

  <h3>Technical Videos</h3>
  <ul>
    <li><a href="https://www.youtube.com/watch?v=8v0Q7Nwl1cE" target="_blank">
        SIP ENUM Explained – SecurityTube</a></li>
    <li><a href="https://www.youtube.com/watch?v=4acL8eRZT44" target="_blank">
        VoIP Attack Demo: Spoof &amp; Flood (Black Hat)</a></li>
  </ul>
</body>
</html>
