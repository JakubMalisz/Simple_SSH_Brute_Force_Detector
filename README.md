# SSH Brute Force Detector

A lightweight, two-stage SSH brute-force defense system written in pure Bash, operating as a `systemd` background service.

## TL;DR

- **Real-Time Monitoring:** Continuously tracks `/var/log/auth.log` for failed SSH authentication attempts.
- **Two-Stage Defense Mechanism (`iptables`):**
   - **Stage 1 (Rate Limit):** Restricts SSH connection bandwidth for IPs exceeding `LIMIT_ATTEMPTS`.
   - **Stage 2 (Hard Block):** Completely drops (`DROP`) traffic for IPs exceeding `BLOCK_ATTEMPTS`.
- **System-Wide Alerts:** Sends live terminal broadcast alerts via `wall` and logs event details to a dedicated log file.
- **Zero Third-Party Dependencies:** Relies strictly on native POSIX/Linux tools (`bash`, `iptables`, `awk`, `grep`, `sed`, `tail`).

##  Quick Setup

1. Copy the script to `/usr/local/bin/`, set ownership to root, and restrict permissions so only root can read and execute it:
   ```bash
   sudo cp brute_force_detector.sh /usr/local/bin/
   sudo chown root:root /usr/local/bin/brute_force_detector.sh
   sudo chmod 700 /usr/local/bin/brute_force_detector.sh
   ```
2. Copy the systemd service file and enable it:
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



Automated intrusion prevention tool designed for Linux. It mitigates brute-force attacks targeting the SSH daemon by analyzing authentication logs in real time and dynamically injecting packet-filtering rules into iptables.



Unlike static IP blocking solutions, this script enforces a graduated escalation strategy:

- Throttling (Rate Limiting): Temporarily limits login attempt rates when suspicious activity is detected, preventing brute-force efficiency while reducing false-positive impact on legitimate users.

- Hard Blocking (DROP): Permanently (or until rule flush) drops all packets from an IP address if aggressive attack behavior continues.







## 2. PREREQUISITES & SYSTEM REQUIREMENTS



- Operating System: Linux with systemd init manager.

- Privileges: root access (required for iptables rule manipulation and reading system logs).

- Core Dependencies:

  - bash (v4.0+ for associative arrays support)

  - iptables

  - tail, grep, awk, sed

  - wall (for system user notifications)






## 3. PROGRAM LOGIC & EXECUTION FLOW

### 3.1 Log Ingestion & Stream Parsing
The script continuously monitors authentication logs via `tail -F -n 0 /var/log/auth.log`, filtering line-by-line for `"Failed password for"`:
- **IP Extraction:** Parsed using Perl-compatible regular expressions (`grep -oP`).
- **Username Extraction:** Parsed via `awk`, handling both existing system users and `invalid user` log formats.

### 3.2 Sliding Window Counter
- Uses a Bash associative array (`ATTEMPTS`) mapping each source IP address to a space-separated list of UNIX timestamps.
- On every failed login event, timestamps older than `FRAME` seconds are pruned, and the remaining active entries determine the current threat count (`COUNT`).



### 3.3 Rule Escalation & Firewall Management

Rules are inserted at the **top of the `INPUT` chain (`-I INPUT`)** to ensure immediate evaluation before any permissive firewall rules:

- **Stage 1: Rate Limiting**
  - **Trigger:** `COUNT == LIMIT_ATTEMPTS`
  - **Condition:** Executed only if neither a `DROP` rule nor a Rate Limit rule currently exists for the source IP.
  - **Action:** Inserts an `iptables` rule at the top of `INPUT` matching port `22/tcp` traffic with `--limit` parameters.

- **Stage 2: Hard `DROP`**
  - **Trigger:** `COUNT >= BLOCK_ATTEMPTS`
  - **Condition:** Executed if no `DROP` rule currently exists for the source IP.
  - **Action:**
    1. Removes the existing Rate Limit rule (`-D INPUT`) for the IP.
    2. Inserts a full `DROP` rule at the top of the `INPUT` chain (`-I INPUT`).
    3. Persists the updated firewall configuration to `/etc/iptables/rules.v4` via `iptables-save` (if `/etc/iptables` exists) so the block survives a system reboot.
    4. Clears the IP's tracking history from memory.


## 4. CONFIGURATION REFERENCE



All configurable parameters are defined at the top of brute_force_detector.sh:



| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `OUTPUT_FILE` | `/var/log/failed_attempts_ssh/alert.log` | Destination file for security incident alerts. |
| `FRAME` | `60` | Sliding time window (in seconds) for evaluating failed attempts. |
| `LIMIT_ATTEMPTS` | `5` | Failed attempts threshold to trigger Stage 1 (Rate Limiting). |
| `BLOCK_ATTEMPTS` | `15` | Failed attempts threshold to trigger Stage 2 (Hard `DROP`). |
| `RL_RATE` | `1/minute` | `iptables` limit parameter governing accepted connection frequency. |
| `RL_BURST` | `1` | `iptables` limit-burst parameter for initial packet burst size. |


## 5. SYSTEMD SERVICE DEPLOYMENT



Service Configuration File (ssh-log-monitor.service):


```bash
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



### Verifying Service Logs:

`journalctl -u ssh-log-monitor.service -f`



### Checking Active Firewall Rules:

`sudo iptables -L INPUT -v -n --line-numbers`



### Unblocking an IP Address:

- Find rule line number

`sudo iptables -L INPUT -n --line-numbers | grep <TARGET_IP>`



- Delete rule by line number

`sudo iptables -D INPUT <LINE_NUMBER>`
