---
name: unifi-firewall
description: >-
  UniFi firewall, NAT, hardware offloading, and IDS/IPS expertise. Use when the hypothesis
  from unifi-diagnose involves traffic being dropped, allowed when it shouldn't, NAT
  loopback issues, throughput caps caused by DPI, or any interaction between Traffic Rules
  and Legacy Firewall Rules. Owns the asymmetric-throughput / offloading playbook.
---

# UniFi Firewall — Rules, Offloading, NAT

This skill produces sections **B (validation)** and **C (fix)** of the output contract for
firewall-domain problems. It assumes `unifi-core` and `unifi-diagnose` have already run.

## The Two Firewall Models — Pick One

UniFi exposes two distinct firewall models. **Never mix them** — evaluation order becomes
undefined.

| Model | UI Path | Mental model |
|---|---|---|
| **Traffic Rules** (modern, zone-based) | Settings → Firewall & Security → Traffic Rules | "WAN/LAN/Guest/VPN zones; rules describe inter-zone flows" |
| **Legacy Firewall Rules** | Settings → Firewall & Security → Firewall Rules | "iptables-style chains: WAN_IN, LAN_IN, WAN_OUT, etc." |

Confirm which model is in use **before writing any rule**. If both contain user-defined
rules, that's the first issue — flag it.

### Zone matrix (Traffic Rules)

When using the modern model, every rule fits into one of these flows:

| From → To | Common use |
|---|---|
| WAN → LAN | Port forwarding, public-facing services |
| LAN → WAN | Internet egress shaping, blocking outbound |
| LAN → LAN | Inter-VLAN access, DMZ separation |
| Guest → LAN | Default deny; explicit allows for printers, casting, etc. |
| VPN → LAN | Remote access scope |

## Hardware Offloading — The Throughput Killer (or Saver)

Hardware offloading lets the gateway's NPU/ASIC handle packet forwarding directly,
bypassing the CPU. Massive throughput gain (multi-gig possible). But:

- **Offloaded traffic is not inspected.** Traffic Rules, Legacy Firewall Rules, and IDS/IPS
  have no effect on offloaded flows.
- Enabling **IDS/IPS / Threat Management** automatically disables offloading on the WAN.
- Enabling certain **Traffic Rules that require inspection** can also force offloading off.

### Validation commands

```bash
ssh <gateway>
ubnt-systool offload          # expected: enabled (for full throughput)
                              # or: disabled (CPU-bound, expect ~900 Mbps inbound on UDM-Pro)
```

UI: Settings → Internet → [WAN] → Advanced → Hardware Offloading toggle.
UI: Settings → Security → Threat Management state.

### Decision tree

```
Is throughput < line rate?
├── YES → Run `ubnt-systool offload`
│   ├── disabled → Is Threat Management on?
│   │   ├── YES → That's why. Decide: throughput vs DPI (see Asymmetric Throughput Playbook)
│   │   └── NO  → Check Smart Queues; check active Traffic Rules with deep inspection
│   └── enabled  → Offloading isn't the cause. Investigate elsewhere.
└── NO → Hardware Offloading is irrelevant to the symptom.
```

## Canonical Playbook: Asymmetric Throughput

User reports download caps below WAN line rate while upload reaches expected speed
(e.g. 2 Gbps plan: 800–900 Mbps down, 1.2–1.3 Gbps up). The asymmetry is the diagnostic
signal — the WAN is genuinely multi-gig, so the cap is being introduced inside the gateway,
asymmetrically on inbound.

### Ranked hypotheses

1. **IDS/IPS / Threat Management enabled** → offloading disabled → CPU-bound DPI caps
   inbound at ~800–950 Mbps on UDM-Pro/SE.
2. **Hardware Offloading manually disabled** (or by a Traffic Rule requiring inspection).
3. **Smart Queues enabled with stale download cap** (e.g. 900 Mbps from a previous plan).
4. **WAN port negotiated at 1 Gbps** despite multi-gig SFP/RJ45 (cable or SFP fault).
5. Single-TCP-stream limit in the user's speed test (eliminate with `iperf3 -P 8`).
6. Test client NIC capped at 1 Gbps (eliminate by checking client link speed).

### B — Validation

```bash
ssh <gateway>
ubnt-systool offload                           # enabled or disabled?
ethtool <wan-iface> | grep -E "Speed|Duplex"   # negotiated speed
```

UI checks:
- Settings → Security → Threat Management — state and mode
- Settings → Internet → [WAN] → Smart Queues — enabled and values
- Devices → Gateway → WAN → Port speed

Multi-stream test from a multi-gig client:
```bash
iperf3 -c <2g+ test endpoint> -P 8 -t 30      # baseline inbound
iperf3 -c <2g+ test endpoint> -P 8 -t 30 -R   # reverse (outbound from gateway view)
```

### C — Fix (with rollback)

Three options, in order of impact. Capture rollback BEFORE applying.

**Option 1 — Restore offloading (highest throughput, less inspection)**

Rollback: note current Threat Management mode (e.g. "Detect & Block"). Re-enable to revert.
```
UI: Settings → Security → Threat Management → Off
```
This is a UI-only change; CLI does not persist. Hand to `unifi-ops-ssh` for SSH-side
verification but not for execution of the toggle itself.

**Option 2 — Keep Threat Management, accept the cap**

No change. Document the trade-off so the user understands why their plan is throttled.

**Option 3 — Reduce inspection scope**

If only certain VLANs need DPI, scope Threat Management to a Traffic Rule subset (newer
Network Application versions). Note: on UDM-Pro/SE this still typically disables offloading
on the WAN — same cap. Validate empirically before recommending.

### Verification (D)

```bash
ssh <gateway>
ubnt-systool offload      # expect: enabled
```

Re-run the user's exact original speed test (whatever showed 800–900 Mbps). The Always
Works gate (E) requires you to **observe the new number** — do not accept "should be
faster".

## NAT Loopback / Hairpin NAT

Symptom: a public domain pointing to a self-hosted service is reachable from outside but
not from inside the LAN.

```bash
# From an internal client:
dig <yourdomain.com>         # returns the public IP
curl -v https://<yourdomain.com>   # times out or hangs
```

Fix path:
- UI: Settings → Networks → [Network] → check Hairpin NAT toggle (modern UniFi)
- Or set up a Port Forward with "Hairpin NAT" enabled
- Or add an internal DNS override pointing the domain to the LAN IP (cleaner, no NAT)

Rollback: remove the hairpin entry or DNS override.

## Common Gotchas

- **Traffic Rules don't apply to hardware-offloaded flows.** Always check offloading state
  before debugging a "rule that doesn't fire".
- **A "Block All" first rule kills validation.** Build allows first, observe, then add
  default deny.
- **Rule ordering in Legacy Firewall Rules matters.** Top-to-bottom evaluation; first match
  wins. UniFi UI doesn't always make this obvious.
- **Counter values are your friend.** `nft list ruleset` shows packet counters per rule —
  use them to confirm rules are being hit.

## Hand-off

Once the fix is designed, hand to `unifi-ops-ssh` for:
- Risk classification (Threat Management toggle = `medium`; firmware on gateway = `high`)
- SSH execution of any read-only verification commands
- Always Works (E) gate before declaring resolved
