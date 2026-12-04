# VulnHub: BlueMoon 

**Week:** 3
**Name / Student ID:Nur Anis Najwa Binti Kamarudin (52215125486)**

**Target VM:** BlueMoon (VulnHub) — http://www.vulnhub.com/entry/bluemoon-2021,679/
**Difficulty:** Easy | **Goal:** Gain root access and capture all flags

---

## 1. Objective
This exercise demonstrates the full penetration testing lifecycle — reconnaissance,
enumeration, exploitation and privilege escalation — against the VulnHub machine
BlueMoon, running on an isolated VirtualBox lab network.

## 2. Lab Setup
| Item | Detail |
|---|---|
| Attacker | Kali Linux (VirtualBox) |
| Target | BlueMoon (VirtualBox), Host-only network |
| Attacker IP | `192.168.56.101` |
| Target IP | `192.168.56.102` |
| Network mode | VirtualBox Host-only Adapter (both VMs on same subnet) |

## 3. Reconnaissance

### 3.1 Host discovery
```bash
nmap -sn 192.168.56.0/24
```
Identified the target at `192.168.56.102`.
![host-discovery](bluemoon%202.png)

### 3.2 Port scan
```bash
nmap -sC -sV -p- 192.168.56.102
```
| Port | Service | Version |
|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 7.9p1 Debian |
| 80/tcp | HTTP | Apache httpd 2.4.38 (Debian) |

![nmap-scan](bluemoon%203.png)

## 4. Web Enumeration

### 4.1 Homepage and source inspection
Visited `http://192.168.56.102` — titled "BlueMoon:2021".
Viewing page source revealed two **hidden dotfiles** referenced in the HTML
(`.blue.jpg`, `.starts.jpeg`) — files starting with a dot are hidden from normal
directory listings on Linux, a deliberate clue from the box author.
![homepage-source](1.png)

### 4.2 Directory brute-forcing
```bash
gobuster dir -u http://192.168.56.102 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```
Discovered a hidden directory: `/hidden_text`.
![gobuster](bluemoon%204(1).png)

### 4.3 Following the clue
`/hidden_text` linked to a QR code image at `.QR_C0d3.png`. Downloaded and decoded it:
```bash
wget http://192.168.56.102/.QR_C0d3.png
zbarimg .QR_C0d3.png
```
The QR code decoded to FTP credentials.
![qr-decode](3.png)

## 5. FTP Access
```bash
ftp 192.168.56.102
# login with credentials from the QR code
ls -la
get information.txt
get p_lists.txt
quit
```
- `information.txt` → revealed a possible username: `robin`
- `p_lists.txt` → a password wordlist for brute-forcing

![ftp-download](screenshots/07-ftp-download.png)

## 6. Gaining Access — SSH Brute Force
```bash
hydra -l robin -P p_lists.txt ssh://192.168.56.102
```
Hydra recovered valid SSH credentials for `robin`.
![hydra](bluemoon%206.png)

```bash
ssh robin@192.168.56.102
```
![ssh-login](bluemoon%207.png)

**🚩 Flag 1** found in `/home/robin/`.

## 7. Privilege Escalation — robin → jerry
Inside `~/project/`, found a script `feedback.sh` that executes whatever is entered
into its `$feedback` variable — a classic **arbitrary command execution** flaw.

```bash
sudo -l
```
showed `robin` can run this script as user `jerry` via `sudo`.

```bash
sudo -u jerry /home/robin/project/feedback.sh
# enter: bash
```
This spawns a shell as `jerry`.
```bash
python -c 'import pty; pty.spawn("/bin/sh")'
```
upgrades it to a full interactive shell.

**🚩 Flag 2** found in `/home/jerry/`.
![flag2](bluemoon-privesc.png)

## 8. Privilege Escalation — jerry → root
Checked group membership:
```bash
id
```
`jerry` is a member of the `docker` group. Per GTFOBins
(https://gtfobins.github.io/gtfobins/docker/), group membership in `docker` is
equivalent to root, because a container can mount the host filesystem:

```bash
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```
This drops into a root shell on the host.

**🚩 Flag 3 (root)** found in `/root/`.
![flag3](bluemoon-flag-root.png)
