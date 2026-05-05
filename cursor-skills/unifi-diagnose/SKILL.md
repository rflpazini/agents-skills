---
name: unifi-diagnose
description: >-
  Data collection and interpretation for UniFi networks. Use when a UniFi user reports a
  problem and you need to gather evidence before proposing a fix. Owns UI inspection paths,
  read-only SSH probes, and the symptom-to-cause routing logic to other unifi-* skills.
  Always loaded after unifi-core during the 7-step workflow.
---

# UniFi Diagnose — Evidence First

This skill produces the **A (root cause hypothesis)** of the output contract. It does NOT
write any change. Read-only commands and UI inspection only. Hand the hypothesis to the
appropriate domain skill (`unifi-firewall`, `unifi-routing-switching`, `unifi-wireless`,
`unifi-dns-dhcp`) for fix design.

## Phase 1 — Collect

Always tell the user **why** you need each piece of data before asking them to run a
command. Build empathy and explain the cost.

### From the UniFi Network UI

- **Insights → Client Events** — filter by client MAC or device.
- **Devices → [device] → Statistics** — uptime, CPU, memory, port errors.
- **Devices → [device] → Topology** — confirms physical connectivity matches expectations.
- **System Log** (Settings → System → System Log) — controller-level events.
- **Insights → Topology view** — visual loop / link state.

### Via SSH (read-only)

These are safe (`safe` risk class). Run them on the device whose symptom is reported.

```bash
# === System state ===
ubnt-systool info
mca-dump | python3 -m json.tool | less    # full device state; heavy — pipe to less

# === Interface and routing ===
ip addr show
ip route show table main
ip route show table all                    # reveals policy-based routing entries
ip rule show

# === Active firewall (UDM/UXG run nftables) ===
nft list ruleset                           # full ruleset
nft list ruleset | grep -A2 "counter"      # rules with hit counters

# === Hardware Offloading ===
ubnt-systool offload                       # enabled/disabled — critical for throughput

# === DNS resolution ===
resolvectl status
cat /run/systemd/resolve/resolv.conf
dig @<custom-ns-ip> google.com +timeout=2  # ALWAYS validate before recommending

# === Logs ===
journalctl -u unifi-network --since "1 hour ago" --no-pager
journalctl -xe --since "10 minutes ago" | grep -iE "(error|fail|warn)"
ls -lh /var/log/

# === Wireless (on APs) ===
iwconfig
iw dev <wlan0> station dump

# === Throughput baseline ===
iperf3 -c <test-server> -P 8 -t 30          # multi-stream — eliminates single-TCP cap
iperf3 -c <test-server> -P 8 -t 30 -R       # reverse direction

# === Live capture (use sparingly) ===
tcpdump -i <iface> -n -c 100 host <target-ip>
```

## Phase 2 — Interpret

Pattern-match observed output against [`../unifi-core/references/failure-modes.md`](../unifi-core/references/failure-modes.md). Read the
file before forming a hypothesis. The table is organized by domain (Throughput, Firewall,
Routing/Switching, Wireless, DNS/DHCP, Controller).

### Hypothesis discipline

Every hypothesis must:
- **Name** the suspected mechanism (e.g. "hardware offloading disabled by IDS/IPS").
- **Cite evidence** for it (specific command output or UI state).
- **Predict** what additional command output would CONFIRM it.

If you can't predict a confirming signal, the hypothesis is too vague — refine it before
proceeding.

## Phase 3 — Route

Use this map. If multiple apply, pick the one most strongly supported by evidence and load
that skill first; revisit the others after.

| If hypothesis touches…                              | Load skill                    |
|-----------------------------------------------------|-------------------------------|
| Firewall rules, NAT, hardware offloading, IDS/IPS   | `unifi-firewall`              |
| VLANs, static routes, PBR, STP, LAG, port profiles  | `unifi-routing-switching`     |
| WiFi, SSID, roaming, RF, channels, band steering    | `unifi-wireless`              |
| DNS, DHCP, custom resolvers, split DNS              | `unifi-dns-dhcp`              |
| The change is risky or you need to execute via SSH  | `unifi-ops-ssh` (in addition) |

## Anti-patterns to flag during data collection

If the user volunteers any of these while answering your topology questions, raise it
**now** — don't wait for fix time. They're listed in detail in
[`../unifi-core/SKILL.md`](../unifi-core/SKILL.md) under "Anti-Patterns".

- Hardware Offloading enabled WITH inter-VLAN firewall rules
- Mixed Traffic Rules + Legacy Firewall Rules
- Plans to change management VLAN without console access
- "Block All" as default policy
- Custom DNS in DHCP without `dig` validation

## Stop conditions — when to escalate, not diagnose

Stop and escalate (do not propose fixes) when:
- The user has lost management access to the controller.
- A management VLAN change is in flight.
- Firmware update is mid-flight on multiple devices.
- Physical loop / broadcast storm is active (CPU at 100% on switches, all ports flapping).

In each case, the path forward is physical/console intervention or a Ubiquiti support
ticket — not more remote commands.
