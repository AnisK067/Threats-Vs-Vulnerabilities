# IKB21403 Vulnerability Analysis: Lab 5 Enumeration

| | |
|---|---|
| **Name** | `<YOUR NAME>` |
| **Class** | `<YOUR CLASS>` |
| **Course** | IKB21403 Vulnerability Analysis, Chapter 5 Enumeration |
| **Lab dates** | 13 to 16 December 2026 |
| **Challenges attempted** | **30 of 30** (23 full result, 5 limited result, 2 compiled from evidence) |

> All testing was done in an isolated VirtualBox lab network, against machines I own or public practice targets that are intentionally open for learning (`zonetransfer.me`, `ldap.forumsys.com`). No exploitation was performed. Only enumeration and read-only checks.

---

## How to review this report (for the marker)

1. **Section 1** shows the lab setup and which host each challenge used.
2. **Section 2** is a one-page results table with a status for every challenge. Click the number to jump to it.
3. **Section 3** has one block per challenge, always in the same order: *Host, Command, Evidence, Findings, Analysis, Limitations, Mitigation*.
4. **Section 5** (Challenges 22, 26, 30) merges the evidence into the correlation table, profile and scorecard.
5. **Section 6** lists the overall limitations. Where a result is partial or negative, it is stated honestly rather than claimed as a success.

Screenshots are in `images/`, named `chNN_*.png`. Raw outputs, where saved, are in `evidence/`.

**Status key:** ✅ Full result | ⚠️ Limited result (tool ran, expected output not reproduced, reason explained) | 📋 Compiled from earlier evidence

---

## Table of contents

1. [Lab environment](#1-lab-environment)
2. [Results at a glance](#2-results-at-a-glance)
3. [Section A: Basic enumeration (Ch. 1 to 10)](#3-section-a-basic-enumeration)
4. [Section B: Intermediate enumeration (Ch. 11 to 20)](#4-section-b-intermediate-enumeration)
5. [Section C: Advanced enumeration (Ch. 21 to 30)](#5-section-c-advanced-enumeration)
6. [Overall limitations](#6-overall-limitations)
7. [Conclusion](#7-conclusion)

---

## 1. Lab environment

| Role | Machine | IP | MAC | Notes |
|---|---|---|---|---|
| Attacker | Kali Linux (VirtualBox) | 10.0.2.15 | 08:00:27:5a:87:bc | Nmap 7.99, Wireshark 4.6.10, DiG 9.20.23, enum4linux 0.9.1, ike-scan 1.9.6, ntpsec 1.2.5 |
| Victim 1 | Metasploitable 2 (VirtualBox) | 10.0.2.4 | 08:00:27:6a:a5:f6 | Linux 2.6.24-16-server, i686 |
| Victim 2 | Ubuntu 26.04 live session (VirtualBox) | 10.0.2.6 | 08:00:27:42:2d:2f | Services added by me: SNMP, IKE (strongSwan), finger |
| Public targets | `zonetransfer.me`, `ldap.forumsys.com`, `example.com`, `time.google.com` | n/a | n/a | Practice or public servers |

**Network:** all three VMs on the same VirtualBox *NAT Network* (10.0.2.0/24).

**Why a second victim:** a UDP scan (Challenge 26) showed Metasploitable has **no** SNMP (161), NTP (123), LDAP (389) or IKE (500), so those challenges needed another host.

**Setup problems fixed (for transparency):**

- Metasploitable boot: the VM first booted a Kali installer ISO by mistake. I stopped it before installing, removed the VM and recreated it from a fresh `.vmdk` with the optical drive empty.
- Ubuntu VM: the graphics controller was changed from VMSVGA to VBoxSVGA to get past a `vmwgfx` boot error.
- Ubuntu VM clipboard did not work, so I enabled OpenSSH and ran the long commands over SSH from Kali.
- Two VMs on plain NAT could not see each other (both had 10.0.2.15), so they were moved to a shared NAT Network.

**Setup evidence:**

| Evidence | Screenshot |
|---|---|
| Kali `ip addr` | ![](images/setup_kali_ip.png) |
| Metasploitable `ip addr` | ![](images/setup_metasploitable_ip.png) |
| Ping Kali → Metasploitable (TTL 64) | ![](images/setup_ping.png) |
| Ubuntu `ip addr` (10.0.2.6) | ![](images/setup_ubuntu_ip.png) |
| Ubuntu SNMP listening on 0.0.0.0:161 | ![](images/setup_ubuntu_snmp.png) |
| Ubuntu strongSwan loaded | ![](images/setup_ubuntu_ike.png) |
| Ubuntu finger listening on :79 | ![](images/setup_ubuntu_finger.png) |
| SSH from Kali into Ubuntu | ![](images/setup_ssh_ubuntu.png) |

---

## 2. Results at a glance

| # | Challenge | Host | Status | Key result |
|---|---|---|---|---|
| [1](#challenge-1--netbios-enumeration) | NetBIOS enumeration | Metasploitable | ✅ | Hostname METASPLOITABLE, workgroup WORKGROUP, `<20>` file server (via `nmblookup`) |
| [2](#challenge-2--fast-nmap-scan) | Fast Nmap scan | Metasploitable | ✅ | 17 open ports in top 100 |
| [3](#challenge-3--dns-records) | DNS records | example.com | ✅ | A, AAAA, null MX, Cloudflare NS |
| [4](#challenge-4--snmpwalk) | SNMPwalk | Ubuntu | ✅ | `public` works, 80 OIDs |
| [5](#challenge-5--ttl-os-fingerprinting) | TTL fingerprinting | Metasploitable | ✅ | TTL 64 means Linux/Unix |
| [6](#challenge-6--anonymous-ldap-query) | Anonymous LDAP | ldap.forumsys.com | ✅ | Anonymous bind allowed, users listed |
| [7](#challenge-7--smtp-vrfy--expn) | SMTP VRFY/EXPN | Metasploitable | ✅ | VRFY separates real from fake users |
| [8](#challenge-8--ntp-enumeration) | NTP enumeration | time.google.com | ⚠️ | `ntpq` blocked, `ntpdig` shows stratum 1 |
| [9](#challenge-9--ftp-banner) | FTP banner | Metasploitable | ✅ | vsFTPd 2.3.4 |
| [10](#challenge-10--anonymous-ftp-login) | Anonymous FTP | Metasploitable | ✅ | Login allowed, empty root |
| [11](#challenge-11--smb-nse-enumeration) | SMB NSE | Metasploitable | ✅ | Samba 3.0.20, users listed |
| [12](#challenge-12--enum4linux) | enum4linux | Metasploitable | ✅ | 35 users, 5 shares, `tmp` open |
| [13](#challenge-13--nfs-exports) | NFS exports | Metasploitable | ✅ | `/ *` exported, mounted read-only |
| [14](#challenge-14--snmp-nse) | SNMP NSE | Ubuntu | ✅ | sysDescr and full process list |
| [15](#challenge-15--dns-zone-transfer) | DNS zone transfer | zonetransfer.me | ✅ | 53 records transferred |
| [16](#challenge-16--version-detection) | Version detection | Metasploitable | ✅ | 22 open ports with versions |
| [17](#challenge-17--os-detection) | OS detection | Metasploitable | ✅ | Linux 2.6.9 - 2.6.33 |
| [18](#challenge-18--finger-enumeration) | Finger | Ubuntu | ✅ | User details and last-login source leaked |
| [19](#challenge-19--rpc-info) | RPC info | Metasploitable | ✅ | portmapper, nfs, mountd, status, nlockmgr |
| [20](#challenge-20--dnssec-enumeration) | DNSSEC / NSEC | zonetransfer.me | ⚠️ | No NSEC records found |
| [21](#challenge-21--windapsearch-ldap) | Windapsearch | ldap.forumsys.com | ⚠️ | Not Active Directory, tool stopped |
| [22](#challenge-22--correlation-table) | Correlation table | Multiple | 📋 | 35 accounts merged, VRFY confirmed 2 |
| [23](#challenge-23--dns-cache-snooping) | DNS cache snooping | Home router | ⚠️ | Router returned SERVFAIL to `+norecurse` |
| [24](#challenge-24--wireshark-os-detection) | Wireshark OS detection | Metasploitable | ✅ | TTL 64, window 5792 |
| [25](#challenge-25--ike-scan-vpn-fingerprinting) | IKE scan | Ubuntu | ⚠️ | IKE answered, no handshake |
| [26](#challenge-26--full-enumeration-profile) | Full profile | Multiple | 📋 | 10 sections, hosts labelled |
| [27](#challenge-27--ipv6-discovery) | IPv6 discovery | Metasploitable | ✅ | 4 open IPv6 ports |
| [28](#challenge-28--ntp-trace) | NTP trace | time.google.com | ⚠️ | `ntptrace` printed nothing |
| [29](#challenge-29--smtp-enumeration-via-nmap) | SMTP via Nmap | Metasploitable | ✅ | Not an open relay, user-enum script failed |
| [30](#challenge-30--final-ctf-enumeration) | Final scorecard | Multiple | 📋 | 11 confirmed, 2 partial of 13 |

---

## 3. Section A: Basic enumeration

### Challenge 1 — NetBIOS enumeration
- **Host:** Metasploitable 10.0.2.4 | **Tool:** `nmblookup` (Linux equivalent of Windows `nbtstat`)
- **Command:** `nmblookup -A 10.0.2.4`
- **Evidence:** ![](images/ch01_nmblookup.png)
- **Findings:** Hostname `METASPLOITABLE` (`<00>`, `<03>`, `<20>`), workgroup `WORKGROUP` (`<00>`, `<1d>`, `<1e>`), and `__MSBROWSE__<01>`. All entries `<ACTIVE>`.
- **Analysis:** Without authenticating, an attacker learns the machine name, the workgroup and that file sharing (`<20>`) is running. This points to SMB enumeration (Challenges 11 and 12).
- **Limitations:** I used `nmblookup` from Kali instead of Windows `nbtstat -a`, because no Windows VM was used. The tool reported MAC `00-00-00-00-00-00`, which is Samba's placeholder. The real MAC (08:00:27:6A:A5:F6) comes from the Nmap scans. NetBIOS works only on the local segment.
- **Mitigation:** Disable NetBIOS over TCP/IP, and block UDP 137 and TCP 139/445.

### Challenge 2 — Fast Nmap scan
- **Host:** Metasploitable | **Command:** `nmap -F 10.0.2.4`
- **Evidence:** ![](images/ch02_nmap_fast.png)
- **Findings:** 17 open ports (83 closed): 21 ftp, 22 ssh, 23 telnet, 25 smtp, 53 domain, 80 http, 111 rpcbind, 139 and 445 SMB, 513 login, 514 shell, 2049 nfs, 2121 ccproxy-ftp, 3306 mysql, 5432 postgresql, 5900 vnc, 6000 X11. Scan time 0.73 s.
- **Analysis:** Every open port is attack surface. Telnet, FTP and the r-services send data in cleartext, and databases and remote-access services are reachable. The list decides which later challenges can run on this host.
- **Limitations:** `-F` checks only the top 100 ports. The full scan in Challenge 16 found more.
- **Mitigation:** Disable unused and legacy services, restrict databases and NFS to trusted hosts, and use a firewall.

### Challenge 3 — DNS records
- **Host:** `example.com` through the local resolver 192.168.0.1
- **Commands:** `nslookup example.com`, `dig MX`, `dig NS`, `dig AAAA`
- **Evidence:** ![](images/ch03_dns_nslookup.png) ![](images/ch03_dns_ns.png) ![](images/ch03_dns_aaaa.png)
- **Findings:**

| Record | Value |
|---|---|
| A | 104.20.23.154, 172.66.147.243 |
| AAAA | 2606:4700:10::6814:179a, 2606:4700:10::ac42:93f3 |
| MX | `0 .` (null MX, the domain accepts no mail) |
| NS | elliott.ns.cloudflare.com, hera.ns.cloudflare.com |

- **Analysis:** Public DNS shows the infrastructure with no contact with the target: Cloudflare hosts both the site and DNS, IPv6 is supported, and no mail servers exist. NS records are the servers an attacker would test for zone transfers (Challenge 15).
- **Limitations:** Answers were non-authoritative (cached). The IPs belong to a CDN and not the origin server. `dig ANY` was replaced by separate queries because `ANY` is often restricted. `example.com` is a reserved documentation domain.
- **Mitigation:** Use a null MX where no mail is used, restrict zone transfers, and keep internal names out of public DNS.

### Challenge 4 — SNMPwalk
- **Host:** Ubuntu 10.0.2.6 | **Command:** `snmpwalk -v1 -c public 10.0.2.6`
- **Evidence:** ![](images/ch04_snmpwalk.png)
- **Findings:** 80 lines returned with the default community `public`. sysDescr = `Linux ubuntu 7.0.0-30-generic #30-Ubuntu SMP PREEMPT_DYNAMIC ... x86_64`, sysName = `ubuntu`, uptime about 5 min, ifNumber = 2. sysContact and sysLocation are snmpd defaults.
- **Analysis:** Anyone on the network can fingerprint the OS and kernel exactly and learn the hostname and interface count, with no credentials.
- **Limitations:** I configured this service myself on a live-session VM. SNMPv1 sends the community string in cleartext. Output shows numeric OIDs because MIB names were not installed. Only the first 40 lines are in the screenshot.
- **Mitigation:** Use SNMPv3 with authentication and encryption, change the community string, restrict to management hosts, and block UDP 161.

### Challenge 5 — TTL OS fingerprinting
- **Host:** Metasploitable | **Command:** `ping -c 4 10.0.2.4`
- **Evidence:** ![](images/ch05_ttl.png)
- **Findings:** 4/4 replies, TTL = 64 in every reply, average 1.555 ms.
- **Analysis:** TTL 64 indicates Linux/Unix. One ping gives an OS guess without logging in. It agrees with Challenges 17 and 24.
- **Limitations:** TTL is only an indicator, the default can be changed, and each router hop lowers it by 1. Firewalls can block ICMP.
- **Mitigation:** Block ICMP echo or change the default TTL (only a small hurdle).

### Challenge 6 — Anonymous LDAP query
- **Host:** `ldap.forumsys.com` (public test server) | **Command:** `ldapsearch -x -H ldap://ldap.forumsys.com -b "dc=example,dc=com"`
- **Evidence:** ![](images/ch06_ldap_top.png) ![](images/ch06_ldap_end.png)
- **Findings:** Anonymous simple bind succeeded. Returned `cn=admin` (LDAP administrator), and users `newton`, `einstein` (telephoneNumber 314-159-2653) and `tesla` (uidNumber 88888, gidNumber 99999, homeDirectory). Output was cut at 60 lines.
- **Analysis:** Anonymous binds expose usernames, the admin DN, email addresses and POSIX attributes, useful for phishing and password spraying.
- **Limitations:** A public practice server, so open access is intended. Output truncated by `head -60`. Group entries were not enumerated. LDAP was unencrypted on port 389.
- **Mitigation:** Disable anonymous bind, apply ACLs, limit visible attributes, and use LDAPS or StartTLS.

### Challenge 7 — SMTP VRFY / EXPN
- **Host:** Metasploitable | **Command:** `nc 10.0.2.4 25`, then `VRFY root`, `VRFY msfadmin`, `VRFY fakeuser123`
- **Evidence:** ![](images/ch07_smtp_vrfy.png)
- **Findings:** Banner `220 metasploitable.localdomain ESMTP Postfix (Ubuntu)`.

| Command | Reply |
|---|---|
| `VRFY root` | `252 2.0.0 root` (exists) |
| `VRFY msfadmin` | `252 2.0.0 msfadmin` (exists) |
| `VRFY fakeuser123` | `550 5.1.1 ... User unknown in local recipient table` |

- **Analysis:** Different replies for real and fake users make VRFY a user-enumeration oracle. `root` and `msfadmin` also appear in the SMB user lists (Challenge 22).
- **Limitations:** Only three names tested. `EXPN` was not run. A 252 reply is not proof of a login.
- **Mitigation:** `disable_vrfy_command = yes` in Postfix, restrict SMTP, hide banner details.

### Challenge 8 — NTP enumeration
- **Host:** `time.google.com` (public) | **Commands:** `ntpq -p`, `ntpq -c rv`, `ntpdig`
- **Evidence:** ![](images/ch08_ntp.png)
- **Findings:** `ntpq -p` and `ntpq -c rv` both `Request timed out`. `ntpdig` returned `time.google.com 216.239.35.12 s1 no-leap`, offset +28805 s (about 8 h) relative to the Kali VM clock.
- **Analysis:** Google blocks NTP control queries, so no peer list was exposed. A normal time request still shows stratum 1 and the server IP. The offset shows my Kali clock was wrong, not Google's.
- **Limitations:** Only one public server was tested. The lab's expected peer list was not reproduced.
- **Mitigation:** `restrict ... noquery`, disable legacy monitoring commands, and limit NTP to trusted hosts.

### Challenge 9 — FTP banner
- **Host:** Metasploitable | **Command:** `nc 10.0.2.4 21`
- **Evidence:** ![](images/ch09_ftp_banner.png)
- **Findings:** `220 (vsFTPd 2.3.4)`. **Version noted: vsFTPd 2.3.4.**
- **Analysis:** One connection reveals the software and exact version. vsFTPd 2.3.4 is associated with a known backdoor (CVE-2011-2523) in a build distributed in 2011. I did **not** test it, and the banner alone does not prove this copy is affected.
- **Limitations:** Banners can be changed. Port 2121 (ProFTPD) was not banner-grabbed here.
- **Mitigation:** Update the FTP server, customise the banner, and use SFTP.

### Challenge 10 — Anonymous FTP login
- **Host:** Metasploitable | **Command:** `ftp 10.0.2.4` (user `anonymous`)
- **Evidence:** ![](images/ch10_ftp_anon.png)
- **Findings:** `230 Login successful.` Remote system UNIX, current directory `/`. `ls` completed but printed **no files**.
- **Analysis:** Anonymous login gives an unauthenticated entry point. The empty directory means no data was exposed here, but access control is weak.
- **Limitations:** Only the root was listed. Upload permission and hidden files (`ls -a`) were not tested.
- **Mitigation:** `anonymous_enable=NO`, or restrict to a read-only public folder.

---

## 4. Section B: Intermediate enumeration

### Challenge 11 — SMB NSE enumeration
- **Host:** Metasploitable | **Command:** `nmap --script smb-os-discovery,smb-enum-users -p445 10.0.2.4`
- **Evidence:** ![](images/ch11_smb_top.png) ![](images/ch11_smb_bottom.png)
- **Findings:** OS `Unix (Samba 3.0.20-Debian)`, computer name `metasploitable`, domain `localdomain`, FQDN `metasploitable.localdomain`. User list with RIDs (for example root 1000, user 3002, service 3004, postgres 1216, tomcat55 1220). Only `user` is a non-disabled account.
- **Analysis:** The version is old and associated with CVE-2007-2447, which I identified but did not test. The user list feeds password guessing on SSH, Telnet and FTP.
- **Limitations:** "Account disabled" is the SMB status and does not prove an account cannot log in elsewhere. The NetBIOS computer name field was blank.
- **Mitigation:** Disable null sessions, upgrade Samba, block 139/445.

### Challenge 12 — Enum4linux
- **Host:** Metasploitable | **Command:** `enum4linux -a 10.0.2.4`
- **Evidence:** ![](images/ch12_enum4linux_users.png) ![](images/ch12_enum4linux_shares.png)
- **Findings:** Null session allowed. 35 users with RIDs. Shares: `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`. Anonymous mapping: **`tmp` OK (listing OK)**, the others denied. Workgroup `WORKGROUP`.
- **Analysis:** `tmp` is readable anonymously. The user list adds `msfadmin`, which NSE did not show in my capture.
- **Limitations:** Write access to `tmp` was not confirmed (N/A). `IPC$` listing returned an access-denied error. The password-policy section waited for input.
- **Mitigation:** `restrict anonymous = 2`, remove guest access to `tmp`, upgrade Samba.

### Challenge 13 — NFS exports
- **Host:** Metasploitable | **Commands:** `showmount -e 10.0.2.4`, read-only mount, `ls`
- **Evidence:** ![](images/ch13_nfs.png) ![](images/ch13_nfs_mount.png)
- **Findings:** `Export list for 10.0.2.4: / *`. A read-only mount succeeded and `ls` showed the full root filesystem (`bin`, `etc`, `home`, `root`, `tmp`, `var`, and so on).
- **Analysis:** The whole filesystem is open to any host, which is worse than the lab's `/home` example. An attacker could read password hashes and keys, and if writable could plant files.
- **Limitations:** Mounted read-only (`ro`), so write access and root squashing were not tested. Only top-level directories were listed.
- **Mitigation:** Export only needed directories, restrict by IP, use `ro` and `root_squash`, firewall 111 and 2049.

### Challenge 14 — SNMP NSE
- **Host:** Ubuntu 10.0.2.6 | **Command:** `nmap -sU -p161 --script=snmp-sysdescr,snmp-processes 10.0.2.6`
- **Evidence:** ![](images/ch14_snmp_nse_top.png) ![](images/ch14_snmp_nse_end.png)
- **Findings:** 161/udp open. sysDescr `Linux ubuntu 7.0.0-30-generic ... x86_64`, uptime 6 min 47 s. `snmp-processes` listed the full process table with PIDs, paths and arguments (for example `systemd`, `gjs`, `ptyxis`, `bash`, `snmpd`).
- **Analysis:** The process list is the more serious leak: running software, paths and command-line arguments are visible without credentials.
- **Limitations:** Deliberately misconfigured by me on a live-session VM. Read-only access only.
- **Mitigation:** SNMPv3, non-default community, restrict access, block UDP 161.

### Challenge 15 — DNS zone transfer
- **Host:** `zonetransfer.me` via `nsztm1.digi.ninja` (intentionally open) | **Commands:** `dig axfr zonetransfer.me @nsztm1.digi.ninja`, `dnsrecon -d zonetransfer.me -t axfr`, plus a contrast test
- **Evidence:** ![](images/ch15_axfr.png) ![](images/ch15_dnsrecon_end.png) ![](images/ch15_axfr_refused.png)
- **Findings:** AXFR over TCP returned **53 records** (A, AAAA, NS, CNAME, TXT, NAPTR, SOA) including hosts such as `vpn`, `office`, `owa`, `staging`. `dnsrecon` (after upgrading it from 1.3.1 to 1.6.3 to fix a Python error) also completed. The contrast test against Cloudflare printed `Transfer failed` after **IPv6 connection timeouts**.
- **Analysis:** A full transfer maps the whole domain in one request. The `sqli`, `xss` and `sshock` TXT records are deliberate test strings, not real vulnerabilities.
- **Limitations:** `zonetransfer.me` is open on purpose. The Cloudflare contrast did **not** prove a refusal, because only IPv6 was tried and Kali has no global IPv6. A forced-IPv4 retry (`dig -4`) is the correct test.
- **Mitigation:** `allow-transfer` to named secondaries, TSIG, no internal names in public zones.

### Challenge 16 — Version detection
- **Host:** Metasploitable | **Command:** `nmap -sV 10.0.2.4`
- **Evidence:** ![](images/ch16_sv.png)
- **Findings:** 22 open ports (scan 190 s):

| Port | Service | Version |
|---|---|---|
| 21 | ftp | vsFTPd 2.3.4 |
| 22 | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | telnet | Linux telnetd |
| 25 | smtp | Postfix smtpd |
| 53 | domain | ISC BIND 9.4.2 |
| 80 | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111 | rpcbind | 2 (RPC #100000) |
| 139, 445 | netbios-ssn | Samba smbd 3.X - 4.X |
| 512 | exec | netkit-rsh rexecd |
| 513, 514 | login, tcpwrapped | no version |
| 1099 | java-rmi | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | nfs | 2-4 (RPC #100003) |
| 2121 | ftp | ProFTPD 1.3.1 |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 |
| 5432 | postgresql | PostgreSQL 8.3.0 - 8.3.7 |
| 5900 | vnc | VNC (protocol 3.3) |
| 6000 | X11 | access denied |
| 6667 | irc | UnrealIRCd |
| 8180 | unknown | no version |

- **Analysis:** Versions turn the port list into software that can be checked against vulnerability databases. All are very old. Port 1524 is an unauthenticated root bind shell, the most serious item. The result matches the banner in Challenge 9.
- **Limitations:** Versions come from banners and can be wrong or hidden (8180 and 513 had none). Nmap gives ranges for some. A version number does not prove a service is exploitable.
- **Mitigation:** Update or remove old services, remove the bind shell, close unneeded ports.

### Challenge 17 — OS detection
- **Host:** Metasploitable | **Command:** `sudo nmap -O 10.0.2.4`
- **Evidence:** ![](images/ch17_os.png)
- **Findings:** General purpose, Linux 2.6.X, `cpe:/o:linux:linux_kernel:2.6`, details **Linux 2.6.9 - 2.6.33**, network distance 1 hop. **No accuracy percentage** was printed because Nmap returned a single match.
- **Analysis:** Agrees with TTL 64 (Challenge 5), the Wireshark capture (Challenge 24) and the VM's own 2.6.24 banner.
- **Limitations:** Fingerprinting gives a range, not an exact version, and can be affected by virtualization or firewalls.
- **Mitigation:** Normalise TCP/IP behaviour, but above all upgrade the OS.

### Challenge 18 — Finger enumeration
- **Host:** Ubuntu 10.0.2.6 | **Commands:** `nmap -p79`, `finger @10.0.2.6`, `finger ubuntu@10.0.2.6`
- **Evidence:** ![](images/ch18_finger.png)
- **Findings:** 79/tcp open. `finger @` returned "No one logged on". `finger ubuntu@` returned name "Live session user", home `/home/ubuntu`, shell `/bin/bash`, last login Wed Dec 16 10:42 UTC on pts/1 **from 10.0.2.15** (my Kali VM). It also listed an `installer` account (never logged in).
- **Analysis:** Finger exposes valid usernames, home directories, shells and the source address of the last login, without authentication.
- **Limitations:** I installed fingerd manually (it needed inetd). The empty generic list was probably a permissions effect, not verified.
- **Mitigation:** Remove fingerd and inetd, block TCP 79.

### Challenge 19 — RPC info
- **Host:** Metasploitable | **Command:** `rpcinfo -p 10.0.2.4`
- **Evidence:** ![](images/ch19_rpcinfo.png)
- **Findings:** portmapper (111), status (35367/50741), nfs v2-4 (2049), nlockmgr (50768/55788), mountd v1-3 (52849/53538).
- **Analysis:** Explains Challenge 13: `mountd` and `nfs` are registered, which is why `showmount` and the mount worked. The portmapper also reveals the random high ports.
- **Limitations:** Lists only RPC-registered services. Dynamic ports change after reboot. NFS v2 is old.
- **Mitigation:** Block 111 and RPC/NFS ports, disable `rpcbind` if unneeded.

### Challenge 20 — DNSSEC enumeration
- **Host:** `zonetransfer.me` via `nsztm1.digi.ninja` | **Commands:** `dig +dnssec NSEC`, `dig +dnssec NSEC3PARAM`, `nmap --script dns-nsec-enum`
- **Evidence:** ![](images/ch20_nsec_dig.png) ![](images/ch20_nsec_nmap.png)
- **Findings:** `dns-nsec-enum`: **No NSEC records found.** NSEC and NSEC3PARAM queries returned only the SOA (the authoritative reply has the `aa` flag).
- **Analysis:** No NSEC chain was offered, so zone walking gave nothing. The names were already exposed by the open transfer in Challenge 15.
- **Limitations:** The lab's NSEC disclosure was **not reproduced**. I do not claim the zone uses NSEC3, because NSEC3PARAM returned nothing. Proper demonstration would need my own bind9 zone signed with NSEC.
- **Mitigation:** Use NSEC3 with salt, and restrict zone transfers.

---

## 5. Section C: Advanced enumeration

### Challenge 21 — Windapsearch LDAP
- **Host:** `ldap.forumsys.com` | **Tool:** go-windapsearch built from source | **Commands:** `./windapsearch --dc ldap.forumsys.com -d example.com -m users` and `-m groups`
- **Evidence:** ![](images/ch21_windapsearch.png)
- **Findings:** Both modules stopped with `error getting metadata: attribute defaultNamingContext missing`. No entries returned.
- **Analysis:** Windapsearch targets Active Directory (Domain Admins, Enterprise Admins, Schema Admins). A generic OpenLDAP server has no AD naming context, so the tool exits. Challenge 6 shows what this directory exposes with plain `ldapsearch`.
- **Limitations:** No AD domain controller was available, so the expected privileged groups were **not** reproduced. The failure comes from the target type, not a hardened server.
- **Mitigation:** On real AD, restrict anonymous binds and monitor bulk LDAP queries.

### Challenge 22 — Correlation table
- **Sources used:** (1) SMB null session (Ch. 11 and 12), (2) SMTP VRFY (Ch. 7), (3) service fingerprints from `nmap -sV` (Ch. 16), (4) finger (Ch. 18, Ubuntu).
- **Note:** enum4linux and the NSE script query the same Samba null session, so I count them as **one** source. Their matching RIDs are expected, not independent proof.
- **Evidence:** ![](images/ch22_groups.png) (empty group result) and the screenshots of Ch. 7, 11, 12, 16.

| Username | RID | SMB null session | SMTP VRFY | Service evidence | Group | Notes |
|---|---|---|---|---|---|---|
| root | 1000 | Present | **252 exists** | n/a | none returned | Two sources agree |
| msfadmin | 3000 | Present | **252 exists** | Default login on banner | none returned | Two sources agree |
| user | 3002 | Present, **enabled (acb 0x10)** | not tested | n/a | none returned | Only visibly enabled account |
| service | 3004 | Present | not tested | n/a | none returned | Non-standard account |
| postfix | 1212 | Present | not tested | Postfix on 25 | none returned | Matches service |
| ftp | 1214 | Present | not tested | vsFTPd on 21 | none returned | Matches service |
| proftpd | 1226 | Present | not tested | ProFTPD on 2121 | none returned | Matches service |
| sshd | 1208 | Present | not tested | OpenSSH on 22 | none returned | Matches service |
| telnetd | 1224 | Present | not tested | telnetd on 23 | none returned | Matches service |
| bind | 1210 | Present | not tested | BIND on 53 | none returned | Matches service |
| mysql | 1218 | Present | not tested | MySQL on 3306 | none returned | Matches service |
| postgres | 1216 | Present | not tested | PostgreSQL on 5432 | none returned | Matches service |
| www-data | 1066 | Present | not tested | Apache on 80 | none returned | Matches service |
| irc | 1078 | Present (name `ircd`) | not tested | UnrealIRCd on 6667 | none returned | Matches service |
| tomcat55 | 1220 | Present | not tested | port 8180 unidentified | none returned | Tomcat suspected, **unconfirmed** |
| distccd | 1222 | Present | not tested | no matching port seen | none returned | Service unverified |
| fakeuser123 | n/a | Absent | **550 rejected** | n/a | n/a | Negative control |
| ubuntu (Ubuntu VM) | n/a | n/a | n/a | finger (Ch. 18) | n/a | Different host, shown for completeness |

Remaining SMB-only accounts: nobody, daemon, bin, sys, sync, games, man, lp, mail, news, uucp, proxy, backup, list, gnats, libuuid, dhcp, syslog, klog. Total **35** accounts.

- **Findings:** Three kinds of source agree on `root` and `msfadmin`. Many account names mirror running services. Group data could not be obtained: `enum4linux -G` returned empty lists and a NULL domain SID.
- **Analysis:** Merging sources raises confidence and shows what each tool adds. Service-named accounts reveal installed software even without a port scan. An attacker would start password guessing with `msfadmin`, `user` and `root`.
- **Limitations:** SMB tools share one data source. VRFY tested only three names. The `acb` flag does not show whether an account can log in elsewhere. The Group column could not be filled.
- **Mitigation:** Disable null sessions and VRFY, restrict NFS, avoid exposing account names across services.

### Challenge 23 — DNS cache snooping
- **Host:** home router resolver 192.168.0.1 | **Commands:** `dig example.com @192.168.0.1`, then `+norecurse` for `example.com` and `someunlikelydomain-xyz123.com`
- **Evidence:** ![](images/ch23_cache_snoop.png)
- **Findings:** Normal query returned two A records (TTL 271). Both `+norecurse` queries returned **SERVFAIL** with 0 answers.
- **Analysis:** Cache snooping asks a resolver to answer only from its cache. A returned IP means someone behind it looked the name up recently, which leaks browsing activity. This router rejected every non-recursive query, even for a name known to be cached, so it leaks nothing this way.
- **Limitations:** **Technique not demonstrated.** SERVFAIL does not tell cached from not cached. One resolver tested. A bind9 resolver where I control the cache would be needed for a clean demonstration.
- **Mitigation:** Refuse non-recursive queries from untrusted clients, restrict recursion to internal networks.

### Challenge 24 — Wireshark OS detection
- **Host:** Metasploitable | **Capture:** Wireshark on eth0, filter `ip.addr == 10.0.2.4 && tcp.flags.syn == 1 && tcp.flags.ack == 1`, traffic from `nc -zv 10.0.2.4 21`
- **Evidence:** ![](images/ch24_wireshark.png)
- **Findings:** SYN/ACK 10.0.2.4:21 → 10.0.2.15. **TTL 64**, **window size 5792**, Don't Fragment set, TCP header 40 bytes (options present).
- **Analysis:** TTL 64 means Linux/Unix. Window 5792 is typical of older Linux 2.6 kernels (4 × 1448 bytes). Agrees with `nmap -O`. The lab sheet's example is 5840, so mine differs slightly and I do not claim a match.
- **Limitations:** One packet is a weak indicator. TCP options were not inspected.
- **Mitigation:** Normalise TCP/IP behaviour in a firewall, patch the kernel.

### Challenge 25 — IKE scan VPN fingerprinting
- **Host:** Ubuntu 10.0.2.6 (strongSwan 6.0.4, IKEv1, PSK, `aes128-sha1-modp1024`, configured by me)
- **Commands:** `sudo ike-scan --sport=0 10.0.2.6`, aggressive mode with `-n labserver`, and `--trans='5/128,2,1,2'`
- **Evidence:** ![](images/ch25_ikescan.png)
- **Findings:** Every probe got an IKE reply: `Notify message 14 (NO-PROPOSAL-CHOSEN)` with a responder cookie. **0 handshakes returned.**
- **Analysis:** Replies prove a reachable VPN endpoint without authentication. Because no handshake completed, I **did not observe** the encryption, hash or authentication type, so I do not claim PSK, SHA1 or AES from this scan.
- **Limitations:** Self-configured lab VPN. My transform shorthand may not match the daemon, which may restrict IKEv1 or modp1024. Local issues fixed on the way: Kali's own `charon` held UDP 500 (stopped), and crypto plugins failed on Ubuntu until the extra-plugins package was installed.
- **Mitigation:** IKEv2 with certificates, strong algorithms, limit UDP 500/4500.

### Challenge 26 — Full enumeration profile

Every row names its host, because the evidence comes from several machines.

| # | Section | Host | Evidence | Key facts |
|---|---|---|---|---|
| 1 | Open ports | Metasploitable 10.0.2.4 | ![](images/ch02_nmap_fast.png) | 17 open (top 100), 22 open (full `-sV`) |
| 2 | OS fingerprint | Metasploitable | [Ch. 5](#challenge-5--ttl-os-fingerprinting), [17](#challenge-17--os-detection), [24](#challenge-24--wireshark-os-detection) | TTL 64, Linux 2.6.9 - 2.6.33, window 5792 |
| 3 | Service versions | Metasploitable | ![](images/ch16_sv.png) | vsFTPd 2.3.4, OpenSSH 4.7p1, Samba 3.0.20, BIND 9.4.2, Apache 2.2.8, ProFTPD 1.3.1, MySQL 5.0.51a |
| 4 | SMB users/shares | Metasploitable | [Ch. 11](#challenge-11--smb-nse-enumeration), [12](#challenge-12--enum4linux) | 35 users, shares print$, tmp, opt, IPC$, ADMIN$, only `tmp` anonymous |
| 5 | DNS architecture | Metasploitable plus public | ![](images/ch26_udp_dns.png) | BIND 9.4.2 (CHAOS `version.bind`), 53/udp open, AXFR for `localdomain` failed. example.com on Cloudflare. zonetransfer.me gave 53 records |
| 6 | LDAP users/groups | **ldap.forumsys.com** | [Ch. 6](#challenge-6--anonymous-ldap-query) | Anonymous bind works. Groups not enumerated |
| 7 | NFS exports | Metasploitable | ![](images/ch13_nfs_mount.png) | `/ *`, mounted read-only |
| 8 | SNMP info | **Ubuntu 10.0.2.6** | [Ch. 4](#challenge-4--snmpwalk), [14](#challenge-14--snmp-nse) | `public` works, 80 OIDs, process list |
| 9 | NTP topology | **time.google.com** | [Ch. 8](#challenge-8--ntp-enumeration), [28](#challenge-28--ntp-trace) | Stratum 1, control queries blocked, no chain |
| 10 | RPC services | Metasploitable | ![](images/ch19_rpcinfo.png) | portmapper, nfs, mountd, status, nlockmgr |

**Extra rows:** IKE answered with NO-PROPOSAL-CHOSEN (Ubuntu, Ch. 25). Finger exposes user details (Ubuntu, Ch. 18).

**UDP scan of Metasploitable** (`nmap -sU -Pn -p53,123,161,389,500`): 53 **open**, 123 / 161 / 389 / 500 **closed**. This is the evidence that sections 6, 8 and 9 had to use other hosts.

- **Limitations:** Sections 6, 8 and 9 do not describe Metasploitable. Each is labelled with its real host.

### Challenge 27 — IPv6 discovery
- **Host:** Metasploitable, link-local `fe80::a00:27ff:fe6a:a5f6` | **Command:** `sudo nmap -6 -e eth0 -O fe80::a00:27ff:fe6a:a5f6`
- **Evidence:** ![](images/ch27_ipv6.png)
- **Findings:** 4 open ports: 22 ssh, 53 domain, 2121 ftp (ProFTPD per Ch. 16), 5432 postgresql. OS Linux 2.6.X (2.6.18 - 2.6.34). MAC matches the IPv4 scans, confirming the same machine.
- **Analysis:** IPv6 exposes a different, smaller set of services than IPv4. A firewall that covers only IPv4 leaves these open. The address is built from the MAC (EUI-64).
- **Limitations:** Link-local works only on the same segment. No `-sV` over IPv6, so service names are Nmap's port guesses. Only the top 1000 TCP ports.
- **Mitigation:** Apply firewall rules to IPv6, disable IPv6 if unneeded, use privacy addresses.

### Challenge 28 — NTP trace
- **Host:** `time.google.com` | **Command:** `ntptrace time.google.com`
- **Evidence:** ![](images/ch28_ntptrace.png)
- **Findings:** `ntptrace` (installed with ntpsec) **printed nothing**. The only stratum evidence is `ntpdig`: stratum 1 (Challenge 8).
- **Analysis:** `ntptrace` normally shows a chain to the time source. It relies on control queries, which Google blocks.
- **Limitations:** No chain was produced and I do not invent one. A server I control would be needed.
- **Mitigation:** Restrict control queries and monitoring commands.

### Challenge 29 — SMTP enumeration via Nmap
- **Host:** Metasploitable | **Command:** `nmap -p25 --script=smtp-enum-users,smtp-open-relay 10.0.2.4`
- **Evidence:** ![](images/ch29_smtp_nse.png)
- **Findings:** `smtp-open-relay`: *Server doesn't seem to be an open relay, all tests failed.* `smtp-enum-users`: *Method RCPT returned a unhandled status code* (**no users listed**).
- **Analysis:** Not an open relay, which is a good result. The failed enumeration is a tool limitation: manual `VRFY` in Challenge 7 did separate real from fake users.
- **Limitations:** The script's default RCPT method was not handled. Relay test covers only its own patterns.
- **Mitigation:** Restrict relaying, `disable_vrfy_command = yes`, reject unknown recipients consistently.

### Challenge 30 — Final CTF enumeration

The lab sheet lists 11 bullets but says "10/13 categories". I used the 11 bullets plus **RPC** and **finger** to reach 13.

| # | Category | Status | Host | Evidence |
|---|---|---|---|---|
| 1 | OS Linux | ✅ Confirmed | Metasploitable | Ch. 5, 17 |
| 2 | Dozens of open ports | ✅ Confirmed (22) | Metasploitable | Ch. 16 |
| 3 | SMB guest/null login | ✅ Confirmed | Metasploitable | Ch. 12 |
| 4 | NFS export | ✅ Confirmed (`/`) | Metasploitable | Ch. 13 |
| 5 | SMTP VRFY shows users | ✅ Confirmed | Metasploitable | Ch. 7 |
| 6 | IPv6 responding | ✅ Confirmed | Metasploitable | Ch. 27 |
| 7 | SNMP `public` works | ✅ Confirmed | Ubuntu | Ch. 4, 14 |
| 8 | DNS zone transfer | ✅ Confirmed | zonetransfer.me | Ch. 15 |
| 9 | LDAP anonymous bind | ✅ Confirmed | ldap.forumsys.com | Ch. 6 |
| 10 | NTP upstream servers | ⚠️ Partial | time.google.com | Stratum 1 only, no upstream shown |
| 11 | IKE PSK | ⚠️ Partial | Ubuntu | IKE answered, PSK not observed |
| 12 | RPC services (extra) | ✅ Confirmed | Metasploitable | Ch. 19 |
| 13 | Finger (extra) | ✅ Confirmed | Ubuntu | Ch. 18 |

**Score: 11 confirmed, 2 partial, out of 13.** This meets the 10/13 target **across several hosts**, not on one machine. On Metasploitable alone, 7 categories are confirmed (rows 1 to 6 and 12). Partial items are not counted as confirmed.

---

## 6. Overall limitations

- **Several hosts:** Metasploitable has no SNMP, LDAP, NTP or IKE (UDP scan, Challenge 26). Those results come from the Ubuntu VM or public servers and are labelled.
- **Self-built weaknesses:** SNMP, IKE and finger on Ubuntu were set up by me in a **live session**, so they show how a misconfigured host looks, not a real environment. They disappear on reboot.
- **Public targets:** `zonetransfer.me` and `ldap.forumsys.com` are open for practice and are not typical of real systems.
- **Limited results:** Challenges 8, 20, 21, 23, 25 and 28 did not produce the lab's expected output. Reasons are given in each section, and nothing was claimed beyond what the output showed.
- **Substitutions:** `nmblookup` replaced `nbtstat` (Challenge 1). Separate `dig` queries replaced `dig ANY`.
- **Clock:** the Kali VM clock was about 8 hours off (Challenge 8), so tool timestamps use that clock.
- **Scope:** read-only checks only. No exploitation, no file reads of sensitive content, no password attacks.

## 7. Conclusion

Metasploitable 2 exposes a very large attack surface to unauthenticated enumeration: an exported root NFS filesystem, an open SMB share with a null session, 35 enumerable accounts, outdated service versions, and a root bind shell on port 1524. The Ubuntu lab VM showed how SNMP, finger and IKE leak data when misconfigured. The public targets showed zone transfers and anonymous LDAP. Cross-checking tools (TTL, Nmap, Wireshark, banners, VRFY) gave consistent results, and where tools failed, the report records why instead of filling the gap.

**Main recommendations:** remove legacy services (Telnet, r-services, finger, bind shell), disable null sessions and anonymous access, restrict NFS and SNMP, hide version banners, patch or replace old software, and firewall both IPv4 and IPv6.

---

### Appendix: evidence file checklist

`setup_*` (8), `ch01` to `ch30` screenshots in `images/`. Saved text outputs (if kept): `ch04_snmpwalk.txt`, `ch11_smb.txt`, `ch12_enum4linux.txt`, `ch12_users.txt`, `ch22_groups.txt`. Wireshark capture: `wireshark_eth02JAB03.pcapng`.
