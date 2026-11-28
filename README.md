# SSH Brute Force Detector

A lightweight, two-stage SSH brute-force defense system written in pure Bash, operating as a `systemd` background service.

## TL;DR

- **Real-Time Monitoring:** Continuously tracks `/var/log/auth.log` for failed SSH authentication attempts.
- **Two-Stage Defense Mechanism (`iptables`):**
  - **Stage 1 (Rate Limit):** Throttles new TCP `SYN` connections on port `22` for IPs reaching `LIMIT_ATTEMPTS`.
  - **Stage 2 (Hard Block):** Completely drops (`DROP`) all traffic for IPs reaching `BLOCK_ATTEMPTS` and persists the rule across reboots.
- **System-Wide Alerts:** Sends live terminal broadcast alerts via `wall` and logs incident details to a dedicated alert log.
- **Zero Third-Party Dependencies:** Relies strictly on native POSIX/Linux tools (`bash`, `iptables`, `awk`, `grep`, `sed`, `tail`, `date`).

## Quick Setup

1. Copy the script to `/usr/local/bin/`, set ownership to `root`, and restrict permissions so only `root` can read and execute it:
   ```bash
   sudo cp brute_force_detector.sh /usr/local/bin/
   sudo chown root:root /usr/local/bin/brute_force_detector.sh
   sudo chmod 700 /usr/local/bin/brute_force_detector.sh
   ```
2. Copy the `systemd` service file and enable it:
   ```bash
   sudo cp ssh-log-monitor.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now ssh-log-monitor.service
   ```
3. Check service status:
   ```bash
   sudo systemctl status ssh-log-monitor.service
   ```

## 1. OVERVIEW & ARCHITECTURAL GOALS

An automated intrusion prevention tool designed for Linux. It mitigates brute-force attacks targeting the SSH daemon by analyzing authentication logs in real time and dynamically injecting packet-filtering rules into `iptables`.

Unlike static IP blocking solutions, this script enforces a graduated escalation strategy:

- **Throttling (Rate Limiting):** Temporarily limits new SSH connection rates when suspicious activity is detected, slowing down automated brute-force tools while allowing legitimate users to complete authentication.
- **Hard Blocking (`DROP`):** Drops all packets from an offending IP address and persists the firewall state if aggressive attack behavior continues.

## 2. PREREQUISITES & SYSTEM REQUIREMENTS

- **Operating System:** Linux with `systemd` init manager (compatible with both `iptables-nft` and `iptables-legacy` backends).
- **Privileges:** `root` access (required for `iptables` rule manipulation, persistence, and reading system logs).
- **Core Dependencies:**
  - `bash` (v4.0+ for associative arrays support)
  - `iptables`
  - `tail`, `grep` (with PCRE `-P` support), `awk`, `sed`, `date`
  - `wall` (for system-wide terminal notifications)

## 3. PROGRAM LOGIC & EXECUTION FLOW

### 3.1 Log Ingestion & Stream Parsing
The script continuously monitors authentication logs via `tail -F -n 0 /var/log/auth.log`, filtering line-by-line for `"Failed password for"`:
- **IP Extraction:** Parsed using Perl-compatible regular expressions (`grep -oP`).
- **Username Extraction:** Parsed via `awk`, handling both valid system accounts and `invalid user` log formats.

### 3.2 Sliding Window Counter
- Uses a Bash associative array (`ATTEMPTS`) mapping each source IP address to a space-separated list of UNIX timestamps (`date +%s`).
- On every failed login event, timestamps older than `FRAME` seconds are pruned, and the remaining active entries determine the current threat count (`COUNT`).

### 3.3 Rule Escalation & Firewall Management
Rules are inserted at the **top of the `INPUT` chain (`-I INPUT`)** to ensure immediate evaluation before any permissive firewall rules:

- **Stage 1: Connection Rate Limiting (`--syn`)**
  - **Trigger:** `COUNT == LIMIT_ATTEMPTS`
  - **Condition:** Executed only if neither a Stage 1 `DROP` rule nor a full Stage 2 `DROP` rule currently exists for the source IP.
  - **Action:** Inserts a paired ruleset at the top of `INPUT` targeting new TCP `SYN` packets (`--syn`) on port `22`:
    1. Inserts a `DROP` rule for incoming `SYN` packets on port `22/tcp` from the source IP.
    2. Inserts an `ACCEPT` rule with `--limit` and `--limit-burst` directly above it, throttling new SSH handshakes while permitting already-established connections to complete.

- **Stage 2: Hard `DROP` & Persistence**
  - **Trigger:** `COUNT >= BLOCK_ATTEMPTS`
  - **Condition:** Executed if no full `DROP` rule currently exists for the source IP.
  - **Action:**
    1. Removes both Stage 1 rules (`ACCEPT --limit` and `DROP --syn`) for the source IP.
    2. Inserts a full `DROP` rule at the top of the `INPUT` chain (`-I INPUT`).
    3. Persists the updated firewall configuration to `/etc/iptables/rules.v4` via `iptables-save` (if `/etc/iptables` exists) so the block survives a system reboot.
    4. Deletes the IP's timestamp history from the active `ATTEMPTS` associative array (`unset`), resetting its in-memory failed-attempt counter.

## 4. CONFIGURATION REFERENCE

All configurable parameters are defined at the top of `brute_force_detector.sh`:

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `OUTPUT_FILE` | `/var/log/failed_attempts_ssh/alert.log` | Destination file for security incident alerts. |
| `FRAME` | `60` | Sliding time window (in seconds) for evaluating failed attempts. |
| `LIMIT_ATTEMPTS` | `5` | Failed attempts threshold to trigger Stage 1 (Rate Limiting). |
| `BLOCK_ATTEMPTS` | `10` | Failed attempts threshold to trigger Stage 2 (Hard `DROP`). |
| `RL_RATE` | `6/minute` | `iptables` limit parameter governing accepted new SSH connections per minute. |
| `RL_BURST` | `3` | `iptables` limit-burst parameter for initial allowed `SYN` packets. |

## 5. SYSTEMD SERVICE DEPLOYMENT

Service Configuration File (`ssh-log-monitor.service`):

```ini
[Unit]
Description=SSH Brute Force Detector Service
After=network.target

[Service]
Type=simple
ExecStart=/bin/bash /usr/local/bin/brute_force_detector.sh
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
```

## 6. MAINTENANCE & OPERATIONAL COMMANDS

### Verifying Service Logs
```bash
journalctl -u ssh-log-monitor.service -f
```

### Checking Active Firewall Rules
```bash
sudo iptables -L INPUT -v -n --line-numbers
```

### Unblocking an IP Address
1. Find the rule line number:
   ```bash
   sudo iptables -L INPUT -n --line-numbers | grep <TARGET_IP>
   ```
2. Delete the rule by its line number:
   ```bash
   sudo iptables -D INPUT <LINE_NUMBER>
   ```
3. Persist the updated ruleset so the unblocked IP remains allowed after a reboot:
   ```bash
   sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
   ```

## 7. KNOWN LIMITATIONS & FUTURE IMPROVEMENTS

- **IPv4 Only:** Currently manages IPv4 rules via `iptables`. Future iterations could add parallel `ip6tables` support or migrate to native `nftables` dynamic sets (`nft set`) for unified dual-stack filtering.
- **Distributed Low-and-Slow Attacks:** In-memory tracking entries in `ATTEMPTS` are cleared upon reaching `BLOCK_ATTEMPTS`. Implementing a periodic garbage-collection pass would reclaim memory from single-attempt scanners that never reach the block threshold.
- **Global Ruleset Persistence:** `iptables-save` dumps the entire active firewall state. On hosts running Docker or VPN interfaces that dynamically inject their own chains, isolating detector rules into a dedicated custom chain (e.g., `SSH_DETECTOR`) would provide cleaner separation.
