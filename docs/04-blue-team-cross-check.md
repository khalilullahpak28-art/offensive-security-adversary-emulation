# Phase 4 — Blue Team Cross-Check

This phase turned back to the existing SOC (Wazuh, Suricata, Zeek — from Projects 1–4) to answer: **what did our own monitoring actually catch from this attack?**

## Finding 1: No Host-Based Visibility on the Target

Checking Wazuh's registered agents confirmed Metasploitable was **never enrolled as an agent**. This means Wazuh had zero visibility into anything happening on the host itself — the exploit, the root shell, the credential access — none of it, simply because there was no agent present to report it.

This is not a detection-tuning problem. It's a monitoring-coverage problem: **you cannot detect what you don't monitor**, no matter how good your rules are.

## Finding 2: Network-Based Monitoring Required Real Troubleshooting

Since no host agent existed, network-based monitoring (Suricata + Zeek) was the only possible visibility layer left. Getting it to actually work uncovered a chain of five distinct, real issues — documented here in full because the debugging process itself is a legitimate part of the finding.

### Bug 1 — Zeek wasn't running
Zeek isn't managed via `systemd` in this install; it has its own control tool.
```
sudo /opt/zeek/bin/zeekctl status
# Name  Type        Host       Status
# zeek  standalone  localhost  stopped
```
Fixed with:
```
sudo /opt/zeek/bin/zeekctl deploy
```

### Bug 2 — Zeek was watching the wrong network interface
```
cat /opt/zeek/etc/node.cfg
# interface=eth0
```
Metasploitable's traffic was on `vboxnet0` (Host-only, `192.168.56.x`), not `eth0`. Zeek could have run indefinitely while seeing none of the relevant traffic. Fixed by editing `node.cfg` to `interface=vboxnet0` and redeploying.

### Bug 3 — Wazuh agent's log-forwarding path was stale
After fixing Zeek's interface, `ossec.conf` on the agent still pointed to an old log location:
```xml
<location>/home/khalil/zeek-logs/conn.log</location>
```
Corrected to Zeek's actual current output path:
```xml
<location>/opt/zeek/logs/current/conn.log</location>
```

### Bug 4 — A soft restart wasn't enough
Editing the config alone didn't apply it — `systemctl restart wazuh-agent` did not pick up the change. Confirmed via the agent's live internal state file:
```
sudo cat /var/ossec/var/run/wazuh-logcollector.state
# "location": "/home/khalil/zeek-logs/conn.log"   <- still the OLD path
```
A **full stop/start** (not a restart) was required to force the agent to reload:
```
sudo /var/ossec/bin/wazuh-control stop
sudo /var/ossec/bin/wazuh-control start
```
After this, the state file confirmed the corrected path was being actively read, with a live event/byte count.

### Bug 5 — Dashboard search needed the correct index and field syntax
Because no custom Wazuh alert rule exists yet for Zeek's connection logs, this data lands in the **archive index** (`wazuh-archives-*`), not the default alerts index Discover searches by default. In addition, the correct field syntax required combining the `data.` prefix with the **underscore** field names (e.g. `data.id_resp_h`), reflecting a field-renaming fix carried over from Project 4 that maps Zeek's native dotted field names (`id.resp_h`) to underscore equivalents for Wazuh/OpenSearch compatibility. Earlier searches failed simply from combining the wrong prefix with the wrong field-name variant.

## Result After Fixes

Zeek successfully captured full connection-level detail for both:
- The **SSH login** (`data.id_orig_h`, `data.id_resp_h`, `data.id_resp_p: 22`, exact session duration)
- The **actual FTP exploit traffic** — multiple connections to port 21, matching Metasploit's multi-stage backdoor-trigger behavior

Both fully visible in the Wazuh dashboard once searched correctly.

**Suricata:** Confirmed running and correctly configured on the right interface throughout. It logged **zero alerts** on the SSH login — consistent with expected signature-based detection behavior, since a login using valid (if weak) credentials doesn't match any known "attack" signature. Whether it alerted on the FTP exploit itself was not conclusively verified before moving on, and is flagged here as an open item rather than a confirmed finding.

📸 `screenshots/phase4/`

## Key Takeaway

Monitoring infrastructure fails silently and **in layers**. A service can be "running" while watching the wrong network. A config file can be edited correctly but not actually applied. Data can arrive at a SIEM but stay invisible simply because of which index or field syntax is searched. Each of these was a distinct, realistic failure mode — not one bug, but a chain of them, each needing a different diagnostic approach to isolate. This is arguably the most valuable part of the whole engagement: real SOC pipelines break exactly like this in practice.
