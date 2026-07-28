# Phase 0 & 1 — Target Setup & Reconnaissance

## Target Setup

- Downloaded **Metasploitable2** and imported its `.vmdk` disk directly into VirtualBox. The download ships as pre-built VMware disk files (`.vmdk`, `.vmx`, `.nvram`, `.vmsd`), not an ISO — only the `.vmdk` is needed, since VirtualBox can read it directly without a fresh OS install.
- Set the VM's network adapter to **Host-only Adapter** (`vboxnet0`, `192.168.56.x`) rather than the Internal Network used in Projects 1–3. This was a deliberate correction: Kali is the physical VirtualBox **host**, not a VM, so it can only directly reach machines on a network the host itself has an interface on.
- Booted the VM and confirmed it received an IP via DHCP: `192.168.56.103`.
- Verified connectivity from Kali:
  ```
  ping -c 4 192.168.56.103
  ```

📸 `screenshots/phase0/`

---

## Reconnaissance

### Service and version scan

```
nmap -sV 192.168.56.103
```

Revealed **23 open ports**, many running old, unpatched services:

| Port | Service | Version |
|------|---------|---------|
| 21   | FTP     | vsftpd 2.3.4 |
| 22   | SSH     | OpenSSH 4.7p1 |
| 23   | Telnet  | Linux telnetd |
| 139/445 | Samba | 3.X–4.X |
| 3306 | MySQL   | 5.0.51a |
| 5432 | PostgreSQL | 8.3.0 |
| 6667 | IRC     | UnrealIRCd |
| 8180 | Tomcat  | 1.1 |

The standout: **vsftpd 2.3.4** — a version with a well-documented, intentionally-planted backdoor from a 2011 supply-chain compromise of the official download archive.

### Vulnerability confirmation

```
nmap --script vuln -p 21 192.168.56.103
```

Confirmed **CVE-2011-2523**. Nmap's own vulnerability script actually triggered the backdoor as part of its check and returned `uid=0(root)` — proving in advance that exploitation would yield immediate root access, before Metasploit was even opened.

📸 `screenshots/phase1/`

**Result:** Target vulnerability identified and confirmed exploitable.
