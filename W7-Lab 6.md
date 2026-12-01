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

**Finding:** The first `apt update` failed with `Temporary failure resolving 'http.kali.org'` (no network in the VM). After fixing the VM network, `apt update` fetched 77.7 MB from `mirror.aktkn.sg`. The `lab` folder already existed, so I used `cd ~/lab` and `mkdir -p http-server`. The server then printed `Serving HTTP on 0.0.0.0 port 8000`.

![apt update failure and fix](screenshots/a1_apt_update.png)
![server running](screenshots/a1_server_running.png)

### A2. Basic scan (step 8)

```bash
nmap -p 8000 localhost
```

**Output:** `8000/tcp open http-alt`, scanned in 0.06 s.

**Analysis:** The port is open. `http-alt` is only a label that Nmap takes from the port number (8000 is registered as http-alt in `nmap-services`). Nothing has been probed yet, so the name is unverified.

![nmap basic](screenshots/a2_nmap_basic.png)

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

![nmap -sV, -v, -sT](screenshots/a3_nmap_options.png)
![nmap -sS](screenshots/a3_nmap_sS.png)
![server log after -sV](screenshots/a3_server_log.png)

### A4. Scanning another site (step 12)

Target: `scanme.nmap.org` (provided by the Nmap project for testing).

```bash
nmap -F scanme.nmap.org              # top 100 ports
nmap -p 1-1000 scanme.nmap.org       # ports 1-1000
sudo nmap -sV -p 22,80 scanme.nmap.org
sudo nmap -O -p 22,80 scanme.nmap.org
sudo nmap -O -p 1-100 scanme.nmap.org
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

![scanme top 100](screenshots/a4_scanme_100.png)
![scanme 1-1000](screenshots/a4_scanme_1000.png)
![scanme -sV and -O](screenshots/a4_scanme_sV_O.png)
![scanme -O 1-100](screenshots/a4_scanme_O_1_100.png)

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

![msf search and options](screenshots/b_msf_options.png)
![msf SYN result 127.0.0.1](screenshots/b_msf_syn_localhost.png)
![msf SYN result 10.0.2.15](screenshots/b_msf_syn_eth0.png)
![msf TCP result and nmap cross-check](screenshots/b_msf_tcp.png)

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

![Nessus hosts / vulnerabilities](screenshots/c1_nessus_summary.png)
![Critical finding details](screenshots/c1_nessus_critical.png)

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

![packet1 list](screenshots/c2_packet1_list.png)
![packet1 IP and ICMP expanded](screenshots/c2_packet1_ttl.png)
![packet1 conversations and protocol hierarchy](screenshots/c2_packet1_stats.png)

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

![packet2 SYN filter](screenshots/c3_syn_filter.png)
![packet2 SYN/ACK filter](screenshots/c3_synack_filter.png)
![packet2 RST filter (0 packets)](screenshots/c3_rst_filter.png)
![packet2 port 4444 session](screenshots/c3_port4444.png)
![packet2 TCP conversations](screenshots/c3_conversations.png)
![packet2 Follow TCP Stream, port 4444](screenshots/c3_follow_stream.png)

---

## Conclusion

- Scanning turns raw targets into actionable data: live hosts, open ports, service versions and known vulnerabilities.
- Different scan methods gave the same result on an open port but differ in speed, visibility and detail (`-sT` vs `-sS` vs `-sV`).
- Tools can disagree. Metasploit's SYN module missed an open port that Nmap and Metasploit's TCP module found, so findings should be cross-checked.
- OS fingerprinting (`-O`) was distorted by NAT. Banner-based service detection was more reliable.
- Nessus finds known vulnerabilities, not just ports. The scanned host had critical, confirmed problems such as a bind shell, a root backdoor and an end-of-life OS.
- Scanning must only be done on authorised targets (my own VM and `scanme.nmap.org`).
