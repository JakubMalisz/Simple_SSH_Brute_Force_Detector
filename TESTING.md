# Testing & Validation

This document outlines the testing methodology, attack simulations, and verification results for the tool.

## 1. Test Environment

Testing was conducted in an isolated two-node virtual network using Parrot OS on both hosts:

| Role | Host IP | Configuration & Tools |
| :--- | :--- | :--- |
| **Defender** | `10.0.0.1` | `ssh-log-monitor.service` active, `iptables`|
| **Attacker** | `10.0.0.2` | `Hydra v9.5` (`thc-hydra`) |

### Detector Thresholds Under Test
- `FRAME=60`
- `LIMIT_ATTEMPTS=5`
- `BLOCK_ATTEMPTS=10`
- `RL_RATE="6/minute"`
- `RL_BURST="3"`

---

## 2. Attack Simulations (Attacker — `10.0.0.2`)

### 2.1 Single-Threaded Sequential Attack (`-t 1`)

A baseline dictionary attack was launched against a non-existent account (`testuser`) using a single connection thread:

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt -u -t 1 ssh://10.0.0.1
```

**Observed Behavior:**
- Hydra completed 9 authentication attempts before the detector escalated to Stage 2 (`HOST BLOCKED`).
- Once packets began dropping, effective throughput degraded from `9.00 tries/min` to `1.29 tries/min` before Hydra automatically disabled the target due to connection errors.

![Attacker Single-Threaded Output](assets/attacker_output.png)

### 2.2 Multi-Threaded Concurrent Attack (`-t 4`)

To verify behavior under higher connection concurrency, a 4-thread attack was executed with session restore prompts disabled (`-I`):

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt -u -t 4 -I ssh://10.0.0.1
```

**Observed Behavior:**
- Initial connection attempts peaked at `20.00 tries/min` across 4 parallel tasks (`max 4 tasks per 1 server`).
- Following Stage 1 rate limiting and Stage 2 hard blocking, throughput dropped steadily (`20.00 tries/min` -> `12.00 tries/min` -> `9.14 tries/min`) as new TCP handshakes were rejected by `iptables`.

![Attacker Multi-Threaded Output](assets/attacker_output.png)

---

## 3. Defense Verification (Defender — `10.0.0.1`)

### 3.1 Two-Stage Rule Escalation & Alerts

Both defense stages and their corresponding `wall` / `alert.log` notifications were verified on the Defender node:

- **Stage 1 (`5` Failed Attempts — Rate Limiting):** Broadcasted `AUTHENTICATION ATTEMPTS RATE LIMIT EXECUTED` and inserted the paired `--syn` rules (`ACCEPT` with `limit: avg 6/min burst 3` followed by `DROP`) on port `22/tcp` at the top of the `INPUT` chain.
- **Stage 2 (`10` Failed Attempts — Hard Block):** Broadcasted `HOST BLOCKED`, removed both Stage 1 rules, and replaced them with a global `DROP` rule for `10.0.0.2` at the top of `INPUT`.

![Defender Stage 1 and Stage 2 Alerts and Rules](assets/defender_iptables_alerts.png)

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
