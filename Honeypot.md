# Honeypot

## Overview
A Honeypot is a security mechanism designed to detect and analyze unauthorized access attempts. This honeypot mimics a real Telnet service, allowing attackers to interact with what appears to be a legitimate system, while in reality, their activities are logged and analyzed.

<div align="center">
  
  Here the demo video :
  
  <a href="https://youtube.com/shorts/P73wcEghjso" >
      <img alt="Demo Video" src="https://img.youtube.com/vi/P73wcEghjso/0.jpg" width="33%" height="33%"/>
  </a>

Thanks to hosseios for the video ! 
</div>

## High-Interaction Honeypot
This honeypot operates as a high-interaction system, simulating an available telnet connexion that can be granted with any credentials, meaning it provides an extensive and realistic shell-like environment. Unlike low-interaction honeypots that only simulate limited services, this setup allows an attacker to enter commands and explore the system as if they were using a real terminal. This approach provides valuable insights into attacker behaviors, techniques, and potential vulnerabilities they attempt to exploit.

## Functionality
- **Sending alert :** You can configure a webhook to see any interaction in config.txt. Can be used as a canary. (ex:Discord,Telegram,Webhooksite,SIEM)
- **Simulated Login System:** The honeypot prompts for a username and password, logging any credentials entered.
- **Shell Environment:** It interprets a variety of standard Linux commands such as `ls`, `pwd`, `whoami`, `cat`, and network-related commands like `ifconfig`.
- **Logging & Monitoring:** Every command entered is captured and stored on sdcard.
- **User Interaction Simulation:** The system responds with realistic outputs, making the experience convincing for the attacker.

## Interpreted Commands
The honeypot supports numerous commands to enhance realism, including but not limited to:

### System Information Commands
- `whoami` - Displays the current user.
- `uname -a` - Prints system kernel details.
- `hostname` - Shows the system hostname.

### File Management
- `ls` - Lists directory contents.
- `cd` - Changes directories.
- `cat` - Reads file contents (simulated with fake sensitive data).

### Process & System Monitoring
- `ps aux` - Displays active processes.
- `top` - Simulates process monitoring.
- `uptime` - Shows system uptime.

### Network Commands
- `ifconfig` - Displays fake network configurations.
- `ping` - Simulates ICMP request responses.
- `netstat -an` - Shows fake open ports and connections.

### Package Management & Services
- `apt-get install` - Simulates package installation.
- `service status` - Displays fake service status.
- `systemctl restart` - Mimics restarting services.

### Privilege Escalation Attempts
- `sudo` - Prompts for a password and denies permission.
- `su` - Attempts to switch users but fails.

## Purpose & Security Implications
The goal of this honeypot is to gather intelligence on unauthorized access attempts. It provides security professionals with valuable data on attacker behavior, allowing for improved security measures and threat detection. However, it should be deployed in a controlled environment and monitored to prevent unintended risks.

<hr/>
<h2>❓ FAQ</h2>

<h3>❔ What protocol does the honeypot emulate?</h3>
<p>A fake Telnet service on port 23. It accepts connections, logs commands entered by the attacker, and displays them on screen in real-time.</p>

<h3>❔ Can alerts be sent to Discord?</h3>
<p>Yes. Set the <code>discordWebhookURL</code> variable in the firmware settings. When a client connects and enters commands, the honeypot sends a webhook with the client IP and the command. The Cardputer must be connected to a network with internet access for this to work.</p>
