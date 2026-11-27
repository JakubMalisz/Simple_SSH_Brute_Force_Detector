# Testing & Proof of Concept (PoC)

This document outlines the validation and stress-testing of the **SSH Brute Force Detector** against an automated dictionary attack.

## 1. Test Environment

- **Target Host (Defender):** `10.0.0.1` (Running `ssh-log-monitor.service`)
- **Attacker Host:** `10.0.0.2` (Parrot OS)
- **Attack Tool:** `THC-Hydra v9.5`
- **Target User:** `testuser`

## 2. Attack Execution

To simulate an active brute-force attack against the SSH daemon, the following Hydra command was executed from the attacker machine (`10.0.0.2`):

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt -u -t 1 10.0.0.1 ssh
```

## 3. Defense Escalation & Timeline

The detector monitored `/var/log/auth.log` in real time and executed the two-stage defense mechanism as failed authentication thresholds were breached:

| Timestamp (UTC) | Event / Stage | Threshold Reached | Action Taken |
| :--- | :--- | :--- | :--- |
| **12:13:00** | Attack Initiated | `0` attempts | Hydra started brute-forcing `ssh://10.0.0.1:22/`. Initial `iptables` `INPUT` chain is empty. |
| **12:13:27** | **Stage 1: Rate Limit** | `LIMIT_ATTEMPTS` (5) | System broadcast `[SSH ALERT]` via `wall`. Injected `iptables` rule limiting `10.0.0.2` on port 22 to `avg 1/min burst 1`. |
| **12:13:57** | **Stage 2: Hard Block** | `BLOCK_ATTEMPTS` (15) | System broadcast `[SSH ALERT]` via `wall`. Replaced rate limit rule with a full `DROP` rule for source `10.0.0.2`. |
| **12:22:01** | Attack Aborted | Connection dropped | Hydra dropped from `13.00 tries/min` to `1.86 tries/min` before terminating with connection errors (`0 valid password found`). |

## 4. Visual Evidence

### Defender Console (`10.0.0.1`) — Live Alerts & `iptables` Rule Progression
Shows the initial clean `INPUT` chain, the `wall` broadcast alerts, the injection of the `limit` rule, and the final `DROP` rule enforcement:

![Defender Alerts and iptables Rules](assets/defender_iptables_alerts.png)

### Attacker Console (`10.0.0.2`) — Hydra Execution & Termination
Shows the gradual throttling of login attempts per minute followed by complete connection failure once the `DROP` rule was applied:

![Attacker Hydra Output](assets/attacker_hydra_output.png)
