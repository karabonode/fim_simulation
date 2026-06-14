# File Integrity Monitoring (FIM) Simulation Lab
### Wazuh SIEM | AlmaLinux | Home Lab Security Operations

<br>

## Overview

This lab demonstrates **File Integrity Monitoring (FIM)** using Wazuh deployed on a cloud-hosted AlmaLinux server. FIM is a core security control that detects unauthorized changes to critical system files, alerting security teams the moment a file is modified, created, or deleted.

---

## What is File Integrity Monitoring?

Wazuh continuously monitors critical system paths. Any change — modification, creation, or deletion — triggers an immediate alert. FIM is essential for detecting:

| Threat | Example |
|--------|---------|
| Backdoor creation | Attacker modifies `/etc/passwd` to add a rogue account |
| Malware staging | Malicious binary dropped into `/usr/bin` |
| Rootkit activity | System binaries tampered with to hide presence |
| Insider threats | Unauthorized edits to sensitive config files |

---

## Lab Environment

| Component | Details |
|-----------|---------|
| **SIEM Platform** | Wazuh (self-hosted) |
| **Monitored Agent** | `karabo.dedicated.co.za` — AlmaLinux (Cloud) |
| **Agent IP** | `165.73.1.10` |
| **FIM Engine** | Wazuh `syscheck` module |
| **Monitored Paths** | `/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, `/boot` |

---

## Lab Phases

### Phase 1 — Verify FIM is Active

SSH into the cloud server and confirm the `syscheck` module is configured and watching critical directories:

```bash
ssh kalikarabo@165.73.1.10

# Check syscheck config
sudo grep -A 20 "<syscheck>" /var/ossec/etc/ossec.conf

# Check last scan time
sudo cat /var/ossec/var/run/wazuh-syscheckd.state
```

Expected output confirms directories being monitored:
```xml
<directories>/etc,/usr/bin,/usr/sbin</directories>
<directories>/bin,/sbin,/boot</directories>
```

---

### Phase 2 — Wazuh Dashboard Setup

Open two tabs on the Wazuh dashboard before running any tests:

**Tab 1:** `☰ → Integrity Monitoring → cloud-almalinux-prod`

**Tab 2 (Security Events DQL):**
```
agent.name: "karabo.dedicated.co.za" and rule.groups: "syscheck"
```

Set time range to **Last 15 minutes** with auto-refresh enabled. This is the live detection window.

---

### Phase 3 — Trigger FIM Alerts

The following tests were run in sequence on the monitored agent:

**Test 1 — Modify a Watched File**
```bash
sudo echo "# FIM test - $(date)" >> /etc/hosts
```

**Test 2 — Create a New File in a Watched Directory**
```bash
sudo touch /etc/fim_test_file.txt
sudo echo "This is a FIM test" > /etc/fim_test_file.txt
```

**Test 3 — Modify a High-Value Target** *(Wazuh watches this very closely)*
```bash
sudo echo "# test" >> /etc/passwd
```

**Test 4 — Delete a File**
```bash
sudo rm /etc/fim_test_file.txt
```

**Test 5 — Modify a Binary Directory** *(High severity)*
```bash
sudo touch /usr/bin/fim_test
sudo rm /usr/bin/fim_test
```

---

### Phase 4 — FIM Alert Rules

| Rule ID | Description | Level | Trigger |
|---------|-------------|-------|---------|
| 550 | Integrity checksum changed | 7 | File modified |
| 554 | File added to system | 7 | New file created |
| 553 | File deleted | 7 | File removed |
| 552 | Audit — who changed the file | 7 | With auditd enabled |
| 591 | File modified in /etc | 7 | Changes to /etc |
| 592 | File added to /etc | 7 | New file in /etc |

---

### Phase 5 — Force an Immediate FIM Scan

By default, Wazuh runs FIM scans every 12 hours. To trigger an immediate scan:

```bash
# Restart syscheck for immediate scan
sudo /var/ossec/bin/wazuh-control restart

# OR send the USR1 signal directly
sudo kill -USR1 $(cat /var/ossec/var/run/wazuh-syscheckd.pid)
```

Alerts appear on the dashboard within 1–2 minutes.

---

### Phase 6 — Verify Results on Dashboard

Navigate to:
`☰ → Agents → karabo.dedicated.co.za → Integrity Monitoring`

Expected findings:

- **Files Added** — `fim_test_file.txt`
- **Files Modified** — `/etc/hosts`, `/etc/passwd`
- **Files Deleted** — removed test files

Confirm with DQL:
```
agent.name: "karabo.dedicated.co.za" and rule.groups: "syscheck"
```

---

## Evidence to Capture

| Artifact | Description |
|----------|-------------|
| FIM Dashboard Screenshot | Shows all changed files detected |
| Alert Detail Screenshot | Rule ID, level, file path, and timestamps |
| Rule IDs Fired | Exact rule per test (550, 553, 554, 591, 592) |
| File Hashes | MD5 / SHA1 / SHA256 — before and after, shown by Wazuh |
| Change Actor | Username shown if `auditd` is enabled on the agent |

---

## Cleanup

After testing, remove all test artifacts from monitored files:

```bash
sudo sed -i '/FIM test/d' /etc/hosts
sudo sed -i '/# test/d' /etc/passwd
```

---

## Key Takeaways

- Wazuh FIM provides **real-time detection** of file system changes across all monitored paths
- Every modification generates a **cryptographic hash comparison** (MD5/SHA1/SHA256) to prove tampering
- Combined with `auditd`, Wazuh identifies **who** made the change, not just what changed
- Rule 550 (checksum changed) is the core FIM rule — fires on any file modification
- `/etc/passwd` and `/usr/bin` are **high-value targets** and trigger elevated attention from Wazuh

---

## Author

**Karabo** — [github.com/karabonode](https://github.com/karabonode)

*Home Lab | SOC Simulation Series | File Integrity Monitoring*
