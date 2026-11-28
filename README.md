# Fail2ban for Proxmox VE

> Brute-force protection for SSH and Proxmox VE login page via log monitoring and automatic IP banning.

<p align="center">
  <img src="img/banner.png" alt="Fail2ban for Proxmox VE">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Proxmox%20VE-8.3-E57000?style=flat-square&logo=proxmox" alt="Proxmox VE 8.3">
  <img src="https://img.shields.io/badge/Debian-Bookworm-A81D33?style=flat-square&logo=debian" alt="Debian Bookworm">
  <img src="https://img.shields.io/badge/Fail2ban-1.0.2-blue?style=flat-square" alt="Fail2ban">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License MIT">
</p>

---

## Table of Contents

- [Overview](#overview)
- [Protection Coverage](#protection-coverage)
- [Prerequisites and Project Structure](#prerequisites-and-project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Verification and Monitoring](#verification-and-monitoring)
- [Testing](#testing)
- [Blocked IP Management](#blocked-ip-management)
- [Troubleshooting](#troubleshooting)
- [Support and Bug Report](#support-and-bug-report)
- [License](#license)

---

## Overview

Fail2ban is an open-source intrusion prevention framework that protects Linux servers from brute-force attacks by monitoring log files (e.g., SSH, Apache) for malicious activity. It automatically updates firewall rules (iptables / nftables) to ban IP addresses that exhibit suspicious behavior, such as too many failed login attempts.

In this project, Fail2ban is applied to Proxmox VE to block IPs that repeatedly fail to log in, both via SSH and via the Proxmox login page.

**Tested Version:**

| Component | Version |
| --- | --- |
| Proxmox Virtual Environment | 8.3 |
| OS | Debian Bookworm |
| Fail2ban | 1.0.2 |

---

## Protection Coverage

| Service | Port | Jail | Ban Condition |
| --- | --- | --- | --- |
| SSH | 22 | `sshd` | 3 failed logins within 600 seconds |
| Proxmox Login | 80, 443, 8006 | `proxmox` | 3 failed logins within 600 seconds |

Default ban time: **3600 seconds (1 hour)**.

---

## Prerequisites and Project Structure

### Prerequisites

- `root` access to the Proxmox VE node
- Internet connection for package installation
- Proxmox VE 8.3 already running

### Project Structure

```text
proxmox-fail2ban/
├── img/
│   ├── banner.png
│   ├── test-ssh.png
│   ├── test-sshblock.png
│   ├── test-login.png
│   └── test-block.png
├── jail.local              # Jail configuration for sshd and proxmox
├── proxmox.conf            # Filter regex for pvedaemon log
├── setup-fail2ban.sh      # Automatic installation script
└── README.md
```

---

## Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/anggrdwjy/proxmox-fail2ban.git
cd proxmox-fail2ban
```

### Step 2: Grant Execute Permission

```bash
chmod +x setup-fail2ban.sh
```

> Avoid using `chmod -R 777`. That permission grants write and execute access to all users and is a security risk.

### Step 3: Run Installation Script

```bash
./setup-fail2ban.sh
```

The script performs the following steps:

1. Updates package list (`apt update`)
2. Installs `fail2ban`, `python3-pyinotify`, and `whois`
3. Copies `jail.local` to `/etc/fail2ban/jail.local`
4. Copies `proxmox.conf` to `/etc/fail2ban/filter.d/proxmox.conf`
5. Enables and starts the `fail2ban` service

---

## Configuration

If installation is done manually, use the following configuration.

### 5.1. General Configuration: `/etc/fail2ban/fail2ban.conf`

```ini
[Definition]
allowipv6 = no
```

The `allowipv6 = no` setting is used when the environment only uses IPv4, so Fail2ban does not process IPv6 rules.

### 5.2. Jail Configuration: `/etc/fail2ban/jail.local`

```ini
[sshd]
enabled  = true
port     = ssh
logpath  = %(sshd_log)s
backend  = systemd
maxretry = 3
findtime = 600
bantime  = 3600

[proxmox]
enabled  = true
port     = http,https,8006
filter   = proxmox
logpath  = /var/log/daemon.log
backend  = auto
maxretry = 3
findtime = 600
bantime  = 3600
```

Parameter description:

| Parameter | Function |
| --- | --- |
| `maxretry` | Maximum number of failed attempts before an IP is banned |
| `findtime` | Time window for counting failed attempts, in seconds |
| `bantime` | IP ban duration, in seconds |
| `backend` | Log reading method (`systemd` for journal, `auto` for log file) |

### 5.3. Proxmox Filter: `/etc/fail2ban/filter.d/proxmox.conf`

```ini
[Definition]
failregex = ^.*pvedaemon\[.*authentication failure; rhost=<HOST> user=.* msg=.*$
ignoreregex =
```

This filter detects `authentication failure` log lines from `pvedaemon` and extracts the source IP address from the `rhost` field.

### 5.4. Reload Service

After changing the configuration, reload the service:

```bash
systemctl restart fail2ban
systemctl status fail2ban
```

---

## Verification and Monitoring

### Service Status

```bash
systemctl status fail2ban
```

Expected output example:

```text
● fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-02-28 16:58:19 WIB; 1s ago
   Main PID: 1878499 (fail2ban-server)
```

### Jail Status

```bash
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status proxmox
```

### Log Monitoring

```bash
tail -f /var/log/fail2ban.log
```

Example log when jail is active:

```text
2026-02-28 16:58:19,598 fail2ban.filter  [1878499]: INFO  maxRetry: 3
2026-02-28 16:58:19,598 fail2ban.filter  [1878499]: INFO  findtime: 600
2026-02-28 16:58:19,598 fail2ban.actions [1878499]: INFO  banTime: 3600
2026-02-28 16:58:19,598 fail2ban.jail    [1878499]: INFO  Jail 'sshd' started
2026-02-28 16:58:19,599 fail2ban.jail    [1878499]: INFO  Jail 'proxmox' started
```

---

## Testing

### 7.1. SSH Testing (Brute-force SSH Scenario)

Perform 3 failed SSH login attempts from the test IP.

<p align="left">
  <img src="img/test-ssh.png" alt="SSH Testing">
</p>

The test IP will be banned and SSH access will be denied.

<p align="left">
  <img src="img/test-sshblock.png" alt="Blocked IP on SSH">
</p>

### 7.2. Proxmox Login Testing (Failed Login Scenario)

Perform 3 failed login attempts on the Proxmox login page (port 8006).

<p align="left">
  <img src="img/test-login.png" alt="Proxmox Login Testing">
</p>

The test IP will be banned and access to the login page will be denied.

<p align="left">
  <img src="img/test-block.png" alt="Blocked IP on Proxmox Login">
</p>

---

## Blocked IP Management

### Check Banned IP on SSH Jail

```bash
fail2ban-client status sshd
```

Example output:

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     5
|  `- Journal matches:  _SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned: 1
   |- Total banned:     1
   `- Banned IP list:   10.13.3.55
```

### Unban IP on SSH Jail

```bash
fail2ban-client set sshd unbanip 10.13.3.55
```

### Check Banned IP on Proxmox Jail

```bash
fail2ban-client status proxmox
```

Example output:

```text
Status for the jail: proxmox
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     6
|  `- Journal matches:
`- Actions
   |- Currently banned: 1
   |- Total banned:     2
   `- Banned IP list:   10.13.3.55
```

### Unban IP on Proxmox Jail

```bash
fail2ban-client set proxmox unbanip 10.13.3.55
```

> Replace `10.13.3.55` with the IP address that needs to be unbanned.

---

## Troubleshooting

| Symptom | Common Cause | Action |
| --- | --- | --- |
| `proxmox` jail does not block IP | `failregex` does not match log format | Test with `fail2ban-regex /var/log/daemon.log /etc/fail2ban/filter.d/proxmox.conf` |
| Warning `Jail started without 'journalmatch'` | `backend = systemd` without `journalmatch` | Add `journalmatch` or change `backend` to `auto` when using file `logpath` |
| Fail2ban does not run | Invalid configuration | Check with `fail2ban-client -t` and `journalctl -u fail2ban` |
| Own IP is banned | Too many failed attempts | Unban using commands in Blocked IP Management, or add IP to `ignoreip` in `jail.local` |

To add an IP to the exception list:

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 10.13.3.10
```

---

## Support and Bug Report

**Support:**

- GitHub: [github.com/anggrdwjy](https://github.com/anggrdwjy)
- YouTube: [youtube.com/@anggarda.wijaya](https://www.youtube.com/@anggarda.wijaya)

**Bug Report:**

Open an issue on GitHub with as much information as possible:

- Proxmox and Fail2ban Version
- All logs and command output
- Reproduction steps

---

## License

This project is licensed under the **MIT License**. It is free to use, modify, and distribute, including for commercial purposes, as long as the copyright notice and this license are included.

See the full file at [`LICENSE`](LICENSE).
