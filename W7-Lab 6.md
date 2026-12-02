# Lab 6: Scanning

**Name:** _Nur Anis Najwa Binti Kamarudin_  
**Class:** _L01-B04_  
**Environment:** Kali Linux 2026.2 (VirtualBox, NAT), Nmap 7.99, Metasploit v6.4.135-dev

---

## Lab A: Nmap

### A1. Setup (steps 1 to 7)

```bash
sudo apt update
mkdir lab
cd lab
mkdir http-server
cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

**Finding:** The first `apt update` fetched 77.7 MB from `mirror.aktkn.sg`. The `lab` folder already existed, so I used `cd ~/lab` and `mkdir -p http-server`. The server then printed `Serving HTTP on 0.0.0.0 port 8000`.

![apt update after fixing the network](l6-1.png)
![setup commands](l6-1%282%29.png)
![server running](l6-2.png)

### A2. Basic scan (step 8)

```bash
nmap -p 8000 localhost
```

**Output:** `8000/tcp open http-alt`, scanned in 0.06 s.

**Analysis:** The port is open. `http-alt` is only a label that Nmap takes from the port number (8000 is registered as http-alt in `nmap-services`). Nothing has been probed yet, so the name is unverified.

![nmap basic](l6-3.png)

### A3. Comparing options (step 9)

```bash
nmap -sV -p 8000 localhost
nmap -v  -p 8000 localhost
nmap -sT -p 8000 localhost
sudo nmap -sS -p 8000 localhost
```

| Command | Service / version | Scan type shown | Time | Difference from the basic scan |
|---|---|---|---|---|
| `-p 8000` | http-alt | (SYN, see note) | 0.06 s | Baseline |
| `-sV` | http, **SimpleHTTPServer 0.6 (Python 3.13.12)** | n/a | 6.44 s | Probes the service and identifies the real software |
| `-v` | http-alt | SYN Stealth Scan | 0.06 s | Same result, plus progress lines ("Discovered open port", raw packets sent 1 (44B) / rcvd 2 (88B)) |
| `-sT` | http-alt | TCP connect | 0.02 s | Same result, uses the OS `connect()`, no raw-packet line |
| `sudo -sS` | http-alt | SYN Stealth Scan | 0.06 s | Same result as `-v` |

**Analysis:**
- All scan types agree that port 8000 is open. The scan type changes how the answer is obtained and how visible it is, not the result.
- `-sV` is about 100 times slower because it sends real probes, but it replaces the guessed label with the actual software and version. A version string like this is what an analyst would map to known CVEs.
- `-v` only adds detail. It does not change the result.
- On this Kali VM, the default scan run without `sudo` already reported "Initiating SYN Stealth Scan", so the default and `-sS` behave the same. `-sT` is the only true connect scan of the three.
- `-sS` sends SYN, receives SYN/ACK and answers RST, so it never completes the handshake. `-sT` completes the full handshake, which makes it noisier and more likely to be logged by the target.

![nmap -sV](l6-4.png)
![nmap -v](l6-5.png)
![nmap -sT](l6-6.png)
![nmap -sS](l6-7.png)

**Server log:** the `http.server` terminal logged the requests made while scanning: `GET / HTTP/1.0`, `POST /sdk` (501), `GET /nmaplowercheck...`, `GET /evox/about` and `GET /HNAP1` (404), and a final `GET / HTTP/1.1` (200). These are the probes `-sV` sends to work out what the service is, which is how it identified SimpleHTTPServer 0.6 (Python 3.13.12). The log also shows a `ConnectionResetError: Connection reset by peer` traceback, which appears when a scan connection is dropped abruptly. It is harmless and does not stop the server.

![server log with scan probes](l6-2.png)

### A4. Scanning another site (step 12)

Target: `scanme.nmap.org` (provided by the Nmap project for testing).

```bash
nmap -p 1-1000 scanme.nmap.org       # ports 1-1000
sudo nmap -sV -p 22,80 scanme.nmap.org
```

| Scan | Open | Closed | Filtered | Time |
|---|---|---|---|---|
| Top 100 ports (`-F`) | 22 ssh, 80 http | 90 | 8 (25, 135, 139, 443, 445, 646, 1026, 1027) | 21.15 s |
| `-p 1-1000` | 22 ssh, 80 http | 430 | 568 | 9470.75 s (about 2 h 38 min) |
| `-O -p 1-100` | 22 ssh, 80 http | 4 (4, 20, 21, 62) | 94 | 13.92 s |

**Analysis:**
- Ports 22 and 80 are open in every scan, so they are reliable results.
- **Closed** means the host replied with RST. **Filtered** means no reply, so a firewall or filter is dropping the probes.
- The 1-1000 scan took far longer than the 100-port scan. Nmap logged `giving up on port because retransmission cap hit (10)`. Filtered ports are slow to scan because Nmap has to wait for replies that never come and then retry.

**Service detection (`-sV -p 22,80`, 14.86 s):**

| Port | Service | Version |
|---|---|---|
| 22/tcp | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (protocol 2.0) |
| 80/tcp | http | Apache httpd 2.4.7 (Ubuntu) |

These versions match an old Ubuntu release that is long out of support. In a real assessment they would be checked against known CVEs.

**OS detection (`-O`):**
- With `-p 22,80`: "No exact OS matches". Guesses were AT&T BGW210 voice gateway (91%), Oracle VirtualBox (90%), Slirp (90%) and QEMU (88%). Nmap warned that results may be unreliable because it found no closed port.
- With `-p 1-100`: the warning disappeared (closed ports were found), but the guesses stayed the same with slightly lower confidence (90%, 88%, 88%, 86%).
- The guesses (VirtualBox, Slirp, QEMU) describe my own VM's virtual NAT network, not the target, whose service banners say Ubuntu. The NAT layer is the most likely cause of the distorted fingerprint.
- **Conclusion:** banner-based `-sV` was more trustworthy than `-O` here. OS fingerprinting is an inference from packet behaviour and is easily distorted by NAT and firewalls.

![scanme 1-1000](l6-8.png)
![scanme -sV](l6-9.png)

### A5. Other options from `nmap --help`

_Add one or two extra scans you tried (for example `-A` or `-Pn`) with a screenshot and a one-line analysis._

---

## Lab B: Metasploit port scanning

```bash
sudo msfdb init
sudo msfconsole
```

```
msf > search portscan
msf > use auxiliary/scanner/portscan/syn
msf auxiliary(scanner/portscan/syn) > set RHOSTS 127.0.0.1
msf auxiliary(scanner/portscan/syn) > set PORTS 8000
msf auxiliary(scanner/portscan/syn) > set THREADS 20
msf auxiliary(scanner/portscan/syn) > show options
msf auxiliary(scanner/portscan/syn) > run
```

Second attempt, using the VM's own address (`ip a` showed `eth0` = 10.0.2.15/24):

```
msf auxiliary(scanner/portscan/syn) > set RHOSTS 10.0.2.15
msf auxiliary(scanner/portscan/syn) > run
```

Fallback with the TCP connect scanner, and a cross-check with Nmap:

```
msf auxiliary(scanner/portscan/syn) > use auxiliary/scanner/portscan/tcp
msf auxiliary(scanner/portscan/tcp) > set RHOSTS 127.0.0.1
msf auxiliary(scanner/portscan/tcp) > set PORTS 8000
msf auxiliary(scanner/portscan/tcp) > set THREADS 20
msf auxiliary(scanner/portscan/tcp) > run
```

```bash
ip a | grep inet
nmap -p 8000 10.0.2.15
```

| Attempt | Tool and method | Target | Result |
|---|---|---|---|
| 1 | Metasploit `portscan/syn` | 127.0.0.1 | Completed, **no open port reported** |
| 2 | Metasploit `portscan/syn` | 10.0.2.15 | Completed, **no open port reported** |
| 3 | Nmap (default SYN scan) | 10.0.2.15 | **8000/tcp open** |
| 4 | Metasploit `portscan/tcp` | 127.0.0.1 | **TCP OPEN** on 8000 |
| 5 | Nmap `-sS` / `-sT` (Lab A) | localhost | **open** |

**Is the result the same as Nmap?**
- Partly. The Metasploit **TCP** scanner agrees with Nmap: port 8000 is open.
- The Metasploit **SYN** scanner reported nothing, even though the port is open (confirmed by Nmap on both addresses and by the TCP module). The run printed the warning `undefining the allocator of T_DATA class PCAPRUB::Pcap`, which suggests the packet-capture layer is involved, but I could not confirm the exact cause. It is a limitation of the SYN module in this environment, not evidence that the port is closed.
- Metasploit only reports open ports. It gives no service name or version, unlike `nmap -sV`.
- **Lesson:** a scanner that finds nothing does not prove a port is closed. Cross-check with a second tool or scan method.

![msf search](l6-b2.png)
![msf option](l6-b3.png)
![msf SYN result 127.0.0.1](l6-b5.png)
![msf SYN result 10.0.2.15](l6-b4.png)

---

## Lab C: Nessus and packet captures

Files from the VLE: `Network_Scan.nessus`, `packet1.pcap`, `packet2.pcap`.

### C1. Nessus scan (`Network_Scan.nessus`)

| Item | Value |
|---|---|
| Scan | My Basic Network Scan (policy: Basic Network Scan) |
| Date | 21 Oct 2021, 09:10:57 to 09:19:41 (about 9 minutes) |
| Host | 192.168.232.139 |
| OS detected | Linux Kernel 2.6 on Ubuntu 8.04 (hardy) |
| Open TCP ports found | 25 |

| Critical | High | Medium | Low | Info |
|---|---|---|---|---|
| 9 | 7 | 30 | 6 | 131 |

**Critical findings**

| Plugin ID | Finding | Port | CVSS | Evidence in the scan | Solution |
|---|---|---|---|---|---|
| 61708 | VNC Server 'password' Password | 5900 | 10.0 | Nessus logged in with the password "password" | Use a strong VNC password |
| 51988 | Bind Shell Backdoor Detection | 1524 | 10.0 | Nessus ran `id` through the open shell | Check for compromise, reinstall the system |
| 46882 | UnrealIRCd Backdoor Detection | 6667 | 10.0 (CVE-2010-2075) | IRC server runs as `uid=0(root)` | Re-download and verify the software, reinstall |
| 11356 | NFS Exported Share Information Disclosure | 2049 | 10.0 (CVE-1999-0170) | The `/` filesystem could be mounted | Restrict NFS exports to authorised hosts |
| 32314, 32321 | Debian OpenSSH/OpenSSL weak random number generator | 22, 25, 5432 | 10.0 (CVE-2008-0166) | Key material is guessable | Regenerate all SSH, SSL and VPN keys |
| 10203 | rexecd Service Detection | 512 | 10.0 | Remote exec service running | Disable `exec` in `inetd.conf` |
| 33850 | Unsupported Unix OS | general | 10.0 | Ubuntu 8.04 support ended in 2011 (Desktop) / 2013 (Server) | Upgrade the OS |

**High findings:** unsupported web server (8180), SSL v2/v3 detection (25 and 5432), ISC BIND denial of service (53/udp), Apache Tomcat AJP "Ghostcat" (8009, CVE-2020-1745, CVSS 7.5, exploited by Nessus), rsh (514) and rlogin (513).

**Notable mediums:** Samba Badlock and SMB signing not required (445), unencrypted Telnet (23), world-readable NFS shares, TLS 1.0 and weak ciphers on SMTP and PostgreSQL (POODLE, FREAK, DROWN, SWEET32, RC4), Tomcat default files (8180), HTTP TRACE allowed (80).

**Analysis:**
- The bind shell (1524) and the UnrealIRCd backdoor (6667) are the most severe: they give an attacker a root command line with no exploit effort, and the scan output confirms both.
- A weak VNC password and a mountable NFS root are almost as serious.
- The attack surface is large (25 open ports) and includes legacy services (telnet, rsh, rlogin, rexec, NFS). Disabling unused services is the quickest fix.
- The root cause is an end-of-life OS that no longer receives patches. Upgrading is the real remediation.
- Nessus differs from Nmap: Nmap finds open ports and service versions, while Nessus matches them to known vulnerabilities and, for some (VNC, bind shell, Ghostcat), actually tests them.
- **Limitation:** the scan is not credentialed, so local vulnerabilities can be missed, and unauthenticated scans can give false positives.

Command used to extract these results from the file:

```bash
python3 - <<'EOF'
import xml.etree.ElementTree as ET
from collections import Counter
r = ET.parse('Network_Scan.nessus').getroot()
h = r.find('Report').find('ReportHost')
names = {0: 'Info', 1: 'Low', 2: 'Medium', 3: 'High', 4: 'Critical'}
c = Counter(int(i.get('severity')) for i in h.findall('ReportItem'))
print('Host:', h.get('name'))
print({names[k]: v for k, v in sorted(c.items(), reverse=True)})
for i in h.findall('ReportItem'):
    if i.get('severity') == '4':
        print(i.get('pluginID'), i.get('pluginName'), 'port', i.get('port'))
EOF
```

![Nessus hosts / vulnerabilities](l6-c15.png)
![Critical finding details](l6-c16.png)

### C2. `packet1.pcap` (Wireshark)

```bash
cd ~/lab
wireshark packet1.pcap &
```

| Item | Finding |
|---|---|
| Packets | 41 |
| Protocol | ICMP echo request and reply only (to be confirmed in Protocol Hierarchy) |
| Hosts | 172.24.20.31 and 171.64.20.62 |
| Timing | One request per second, each answered immediately |
| Frame length | 98 bytes |
| TTL of request | 63 |
| Reply TTL | _fill in from your screenshot_ |
| Capturing device | Source MAC vendor PaloAltoNetw (Palo Alto Networks) |

**Analysis:** This is a ping exchange, not a port scan. Every request received a reply, so the target was alive and reachable. It corresponds to host discovery (ping sweep) in the lecture slides. The request TTL of 63 most likely started at 64 and passed through one hop (the firewall that captured it). Default TTL is only a hint about the OS (64 suggests Linux/Unix, 128 Windows), not proof.

![packet1 list](l6-c1.png)
![packet1 IP and ICMP expanded](l6-c2.png)
![packet1 conversations and protocol hierarchy](l6-c3.png)

### C3. `packet2.pcap` (Wireshark)

```bash
wireshark packet2.pcap &
```

Display filters used:

```
tcp.flags.syn==1 && tcp.flags.ack==0     # probes (SYN)
tcp.flags.syn==1 && tcp.flags.ack==1     # open ports (SYN/ACK)
tcp.flags.reset==1                       # closed ports (RST)
tcp.port==4444                           # session on port 4444
```

| Item | Finding |
|---|---|
| Packets | 794 (ICMP pings throughout, plus TCP) |
| Source | 172.24.20.31 (TTL 63 at capture) |
| Target | 171.64.20.62 (TTL 64, VMware MAC, likely a Linux VM) |
| SYN probes | 11 (1.4% of packets) |
| Ports probed | 4444, 21, 37697, 8888, 9999, 10000, 10001, 10100, 10110, 10111, 10112 |
| SYN/ACK replies | 11, one per probe, so all probed ports were **open** |
| RST packets | 0, so no closed ports |
| Timing | First probe at 6.93 s, last at 311.18 s, one probe every 10 to 60 s |
| Handshake type | Full SYN, SYN/ACK, ACK (connect-style) |

**Port 4444 session:** 12 packets, 844 bytes, from 6.93 s to 55.07 s. After the handshake there are `[PSH, ACK]` packets carrying data in both directions, then `[FIN, ACK]`. This is a real session with data exchanged, not just an open-and-close probe. Port 4444 is commonly used by Metasploit handlers, but the capture alone does not prove what the service was.

**Analysis:**
- One source touched many different ports on one target, which is the pattern of port probing.
- The probes are spread over about five minutes, far slower than a typical Nmap scan, which fits a deliberate slow scan or manual connection checks. That is an interpretation of the timing, not something the capture proves.
- All probed ports answered, so each one had a listening service.
- Full handshakes mean a connect-style method, similar to `nmap -sT`, rather than a SYN scan (which would end with RST and no final ACK).
- A defender would detect this by watching for one source connecting to many distinct ports over time, and by tuning IDS thresholds for slow scans.

![packet2 SYN filter](l6-c11.png)
![packet2 SYN/ACK filter](l6-c12.png)
![packet2 RST filter (0 packets)](l6-c13.png)
![packet2 port 4444 session](l6-c14.png)
![packet2 frame 15 details](l6-c14_tcp_frame.png)
![packet2 TCP conversations](l6-c14_tcp_frame_2.png)
![packet2 Follow TCP Stream, port 4444](l6-c14.png)

---

## Conclusion

- Scanning turns raw targets into actionable data: live hosts, open ports, service versions and known vulnerabilities.
- Different scan methods gave the same result on an open port but differ in speed, visibility and detail (`-sT` vs `-sS` vs `-sV`).
- Tools can disagree. Metasploit's SYN module missed an open port that Nmap and Metasploit's TCP module found, so findings should be cross-checked.
- OS fingerprinting (`-O`) was distorted by NAT. Banner-based service detection was more reliable.
- Nessus finds known vulnerabilities, not just ports. The scanned host had critical, confirmed problems such as a bind shell, a root backdoor and an end-of-life OS.
- Scanning must only be done on authorised targets (my own VM and `scanme.nmap.org`).


# Task W6/W7: File Analysis (Scanning Result)

## Question 1: Analyse `packet1.pcap` and find the flag

**Flag: `SUCTF2023{ai_is_cool}`**

**Steps**
1. Open the file in Wireshark: `wireshark packet1.pcap &`
2. Statistics → Protocol Hierarchy shows 41 packets, all ICMP (20 echo request/reply pairs, one per second).
3. Normal pings are 98 bytes, so apply the display filter `frame.len != 98`. Only **frame 37** remains.
4. Frame 37 is an ICMP echo reply (172.24.20.31 to 171.64.20.62) with **no matching request** and a 28-byte payload instead of the usual 56.
5. The payload (hex `55315644564559794d44497a6532467058326c7a58324e7662327839`) reads as ASCII `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`, which is Base64.
6. Decode it:

```bash
echo U1VDVEYyMDIze2FpX2lzX2Nvb2x9 | base64 -d
```


## Question 2: Analyse `packet2.pcap` and find the flag

**Result:** the file transferred over FTP contains the link `https://tinyurl.com/yr5zprz4`.  
**Flag (text shown by the link):** _write what the link shows after opening it in your VM_

**Steps**
1. Open the file: `wireshark packet2.pcap &`
2. The capture has 794 packets: 668 ICMP pings and 126 TCP packets forming 11 connections. All pings follow the normal pattern.
3. Filter `tcp.flags.syn==1 && tcp.flags.ack==0` shows 11 connections to 11 ports. All received a SYN/ACK, and `tcp.flags.reset==1` shows 0 packets. This is **not a port scan**: every connection carries data.
4. Follow TCP Stream on each port shows a conversation split across ports:

| Port | Direction | Content |
|---|---|---|
| 4444 | client to server | `Hello` |
| 4444 | server to client | `How are you?` |
| 4444 | client to server | `Are you a robot?` |
| 21 (FTP) | both | Anonymous login, then `RETR global_thermonuclear_war.gamerules.txt` (29 bytes) |
| 37697 (FTP data) | server to client | `https://tinyurl.com/yr5zprz4` |
| 8888 | client to server | `Did you ever play tic-tac-toe?` |
| 9999 | server to client | `Yeah. Of course.` |
| 10000 | client to server | `But you don't play anymore?` |
| 10001 | server to client | `No` |
| 10100 | client to server | `Why?` |
| 10110 | server to client | `Because it's a boring game. It's always a tie.` |
| 10111 | client to server | `Exactly. There's no way to win.` |
| 10112 | server to client | `The game itself is pointless.` |

5. The FTP server's reply to `PASV` is `227 Entering Passive Mode (171,64,20,62,147,65)`. The data port is 147 x 256 + 65 = **37697**. Follow TCP Stream on `tcp.port==37697` shows the downloaded file, which holds the link.

```
tcp.port==4444
tcp.port==21
tcp.port==37697
```

## Question 3: Interpret an Nmap output

```
PORT     STATE SERVICE      VERSION
21/tcp   open  ftp          vsftpd 2.3.4
22/tcp   open  ssh          OpenSSH 5.3p1
80/tcp   open  http         Apache 2.2.8
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds Windows 7 Professional 7601 Service Pack 1
```

### 3.1 and 3.2 What can an attacker do, and what vulnerabilities are likely?

| Port | What an attacker can do | Likely vulnerabilities |
|---|---|---|
| 21 vsftpd 2.3.4 | Anonymous or brute-force login, file upload/download, and the backdoor gives a remote shell | The backdoored vsftpd 2.3.4 build (CVE-2011-2523): a username ending in `:)` opens a root shell on port 6200 |
| 22 OpenSSH 5.3p1 | Brute-force or password-guess logins, enumerate valid usernames, use stolen keys for access | Outdated release with known weaknesses, including username enumeration (CVE-2018-15473) and old, weak crypto settings |
| 80 Apache 2.2.8 | Probe web apps and files, read server information, attack hosted apps | End-of-life branch with many CVEs, such as the Range-header DoS (CVE-2011-3192) and cookie disclosure (CVE-2012-0053) |
| 139 netbios-ssn | Enumerate shares, users and hostnames, try null sessions | Information disclosure through NetBIOS/SMB enumeration |
| 445 microsoft-ds (Windows 7 SP1) | Enumerate shares, relay or crack credentials, run code remotely | EternalBlue (MS17-010, CVE-2017-0144) if unpatched, plus SMBv1 weaknesses |

_Note:_ vsftpd, OpenSSH and Apache with these versions look like a Linux host, while port 445 reports Windows 7. One machine would not normally run both, so the output may combine two hosts.

### 3.3 Which one is the highest risk and why?

**vsftpd 2.3.4 on port 21.** The version alone identifies a backdoored build that gives a root shell to an unauthenticated attacker, with no credentials and almost no skill. SMB on port 445 is a close second: if Windows 7 is missing the MS17-010 patch, EternalBlue gives SYSTEM access and can spread automatically. Service Pack 1 alone does not prove the patch is missing.

### 3.4 What attack path can be built from this?

1. Scan and enumerate (`nmap -sV`, SMB and FTP scripts) to confirm versions.
2. Trigger the vsftpd backdoor to get a root shell on the Linux host.
3. Collect credentials, SSH keys and configuration files from that host.
4. Reuse those credentials against SSH (22) and SMB (139/445).
5. Move laterally and persist, then reach data on the web server or shares.

### 3.5 What should be the remediation?

- **21:** remove vsftpd 2.3.4 and install a current, verified build. Disable FTP or replace it with SFTP, and block anonymous login.
- **22:** upgrade OpenSSH, disable password login in favour of keys, restrict access by IP, and add fail2ban.
- **80:** upgrade to a supported Apache 2.4.x, disable unused modules, and apply security headers and a WAF.
- **139/445:** apply MS17-010 and all Windows updates, disable SMBv1, require SMB signing, and block 139/445 at the firewall.
- **Overall:** segment the network, close unused ports, and rescan after the changes.

---

## Question 4: Identify the OS (TTL fingerprinting)

The TTL seen in a packet is the sender's starting value minus one for every router passed. Round up to the nearest default (64, 128 or 255) to guess the OS. This is only a hint, because TTL can be changed.

| Image | TTL | OS | Reason |
|---|---|---|---|
| 1 | 64 (ping to localhost) | Linux/Unix | 64 is the default TTL on Linux and macOS, and localhost has no hops |
| 2 | 255 (Wireshark, 10.1.4.100 to 10.1.4.4) | Network device such as a Cisco router | 255 is the default for Cisco IOS |
| 3 | 128 (reply from 192.168.122.239) | Windows | 128 is the default for Windows |

---

## Question 5: Analyse the Nessus file (Ghostcat)

The answers below come from `Network_Scan.nessus` (plugin 134862, "Apache Tomcat AJP Connector Request Injection (Ghostcat)", risk High). The Nessus results can be read from the file with a short Python script.

| # | Question | Answer |
|---|---|---|
| 1 | Affected port | **8009** (service ajp13) |
| 2 | Affected protocol | **TCP**, using AJP (Apache JServ Protocol) |
| 3 | CVSS score | **7.5** (CVSS v2 base, vector `CVSS2#AV:N/AC:L/Au:N/C:P/I:P/A:P`). The v3 score is **9.8** (`CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`). |
| 4 | Related exploit | Nessus marks `exploit_available: true` ("Exploits are available") and `exploited_by_nessus: true`. A public Metasploit module exists (`auxiliary/admin/http/tomcat_ghostcat`, referencing EDB 48143), and Exploit-DB hosts the Metasploit version (EDB-ID 49039). These module names come from web research, not from the scan file. |
| 5 | CVE | **CVE-2020-1938** (Ghostcat). Nessus also lists **CVE-2020-1745**. |

**What it is:** The AJP connector on port 8009 accepts requests from an unauthenticated attacker, which lets them read files from the web application. If the server also allows file uploads, it can lead to code execution.

**Fix:** upgrade Tomcat to a fixed release (9.0.31, 8.5.51 or 7.0.100 or later), require authorization on the AJP connector, and block port 8009 from untrusted hosts.

```bash
python3 nessus_summary.py          # summary and critical findings
python3 nessus_summary.py 134862   # Ghostcat details
```

---

## Conclusion

- Hidden data can sit in unusual packets (a stray ICMP reply) or be split across many ports with an FTP transfer, so captures need protocol statistics and stream-following, not only a quick look.
- Version banners from Nmap point straight to known vulnerabilities, and vsftpd 2.3.4 is the most severe in this output.
- TTL gives a quick, imperfect hint about the operating system.
- Nessus confirmed the Ghostcat weakness on port 8009 and marked it as exploitable, which makes upgrading Tomcat and closing the AJP port the priority.


