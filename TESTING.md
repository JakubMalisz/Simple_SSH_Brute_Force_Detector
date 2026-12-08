# Testing & Validation

This document outlines the testing methodology, attack simulation, and verification results for the **SSH Brute Force Detector**.

## 1. Test Environment

Testing was conducted in an isolated two-node virtual network using Parrot OS on both hosts:

| Role | Host IP | Configuration & Tools |
| :--- | :--- | :--- |
| **Defender** | `10.0.0.1` | `ssh-log-monitor.service` active, `iptables` |
| **Attacker** | `10.0.0.2` | `Hydra v9.5` (`thc-hydra`) |

### Detector Thresholds Under Test
- `FRAME=60`
- `LIMIT_ATTEMPTS=5`
- `BLOCK_ATTEMPTS=10`
- `RL_RATE="6/minute"`
- `RL_BURST="3"`

---

## 2. Attack Simulation (Attacker — `10.0.0.2`)

A multi-threaded dictionary attack (`-t 4`) was launched against a non-existent account (`testuser`) with session restore prompts disabled (`-I`):

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt -u -t 4 -I ssh://10.0.0.1
```

**Observed Behavior:**
- Hydra initiated 4 parallel tasks (`max 4 tasks per 1 server`).
- Effective throughput degraded steadily (`19.00 tries/min` -> `11.67 tries/min` -> `9.00 tries/min`) as new TCP handshakes were rejected by `iptables`, until the session was stopped with `Ctrl+C`.

**Note:** With the default parameters and 4 parallel threads (`-t 4`), the permanent Stage 2 `DROP` engaged almost immediately.

![Attacker Hydra Output](assets/attacker-output.png)

---

## 3. Defense Verification (Defender — `10.0.0.1`)

### 3.1 Two-Stage Rule Escalation & Alerts

Both defense stages and their corresponding `wall` / `alert.log` notifications were verified on the Defender node:

- **Stage 1 (`5` Failed Attempts — Rate Limiting):** Broadcasted `AUTHENTICATION ATTEMPTS RATE LIMIT EXECUTED` and inserted the paired `--syn` rules (`ACCEPT` with `limit: avg 6/min burst 3` followed by `DROP`) on port `22/tcp` at the top of the `INPUT` chain.
- **Stage 2 (`10` Failed Attempts — Hard Block):** Broadcasted `HOST BLOCKED`, removed both Stage 1 rules, and replaced them with a global `DROP` rule for `10.0.0.2` at the top of `INPUT`.

![Defender Stage 1 and Stage 2 Alerts and Rules](assets/defender-iptables-alerts.png)

### 3.2 Firewall Rule Persistence

Persistence across reboots was verified by inspecting `/etc/iptables/rules.v4`:

```bash
grep "10.0.0.2" /etc/iptables/rules.v4
```

![Defender Rules Persistence](assets/defender_iptables.png)

---

## 4. Post-Test Cleanup

After completing validation, the test block was removed from both active memory and persistent storage on the Defender node:

```bash
sudo iptables -D INPUT -s 10.0.0.2 -j DROP
sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
```
