---
name: unifi-wireless
description: >-
  UniFi WiFi diagnosis and tuning — band steering, fast roaming (802.11r/k/v), channel
  width, RF surveys, and SSID design. Use when the symptom is wireless: clients dropping
  during roaming, poor 5 GHz throughput, dense-deployment interference, sticky clients,
  or DFS-related disconnects. Always loaded after unifi-core/unifi-diagnose.
---

# UniFi Wireless

Produces sections **B (validation)** and **C (fix)** for wireless problems. Most fixes are
UI-only; SSH on APs is mostly read-only diagnosis.

## Roaming — 802.11r / k / v

The three roaming standards work together; partial deployments often cause the very
problems they're meant to fix.

| Standard | What it does | When to enable |
|---|---|---|
| **802.11r — Fast Transition (FT)** | Pre-authenticates the client to neighbor APs; faster handoff | Enable ONLY when ALL APs on the SSID support it AND run the same firmware major version |
| **802.11k — Neighbor Reports** | AP tells the client which APs are nearby | Generally safe to enable |
| **802.11v — BSS Transition** | AP tells the client to leave for a better AP | Safe to enable; pairs well with 802.11r |

### Decision tree

```
Multiple APs on same SSID?
├── NO → roaming is irrelevant; skip this section.
└── YES → Are all APs same firmware major version?
    ├── NO → Update firmware first (or revert mismatched APs); do NOT enable 802.11r yet.
    └── YES → Are all APs the same model family (e.g. all U6+, or all U7+)?
        ├── YES → Enable 802.11r + 802.11k + 802.11v.
        └── MIXED → Enable 802.11k + 802.11v only. Test 802.11r per-SSID; some
                    older clients (especially older iOS) misbehave with FT in mixed fleets.
```

### Validation

UI: Settings → WiFi → [SSID] → Advanced → 802.11r toggle.
UI: Devices → [each AP] → Firmware version (must match across the SSID's APs).

### Common pitfall

Mismatched firmware between APs on an 802.11r SSID causes brief disconnects on every roam.
Symptom: VoIP/video calls cut out as the user walks between APs. Fix: align firmware.

## Band Steering

Pushes dual-band clients to 5 GHz when both bands are available.

UI: Settings → WiFi → [SSID] → Advanced → Band Steering.

| Mode | Use when |
|---|---|
| **Off** | Default. Lets clients choose. |
| **Prefer 5 GHz** | Most common pick. Nudges clients without forcing. |
| **Force 5 GHz** | Only if you accept that 2.4-only clients (IoT, some printers) will drop. Avoid in mixed-device homes. |

## Channel Width

Wider channels = more throughput per stream, but more interference in dense deployments.

| Band | Default | When to widen | When to narrow |
|---|---|---|---|
| 2.4 GHz | **20 MHz** | Almost never | Already 20 — leave it |
| 5 GHz | 80 MHz | Sparse deployments, line-of-sight | Dense deployments, condos, shared spectrum: try 40 MHz |
| 6 GHz (WiFi 6E/7) | 160 MHz | Yes — clean spectrum here | If interference appears |

**Anti-pattern: 40 MHz on 2.4 GHz.** Causes co-channel interference because there are
only 3 non-overlapping 20 MHz channels (1, 6, 11). 40 MHz consumes more than half the band
on its own. Don't do it in any urban setting.

## DFS Channels (5 GHz)

DFS channels give you more 5 GHz spectrum but require the AP to detect radar and vacate
the channel for 30+ minutes when triggered.

Symptom: random 5 GHz outages on a specific AP, with the AP suddenly switching channels.

### Validation

UI: Devices → [AP] → 5 GHz → current channel. If it's a DFS channel (52–144 typically),
that's the cause.
AP system log: look for "Radar detected" entries.

### Fix

UI: Settings → WiFi → [SSID] → Channel & Width → fix channel to a non-DFS one (36, 40, 44,
48, 149, 153, 157, 161, 165 in most regions). Capture original setting as rollback.

## RF Survey — Use WiFiman

Before tuning channels by hand, run a survey. WiFiman (Ubiquiti's app) shows you channel
utilization on-site, which is what actually matters — not what's theoretically clean.

Recommend the user run WiFiman from each room they care about, screenshot the channel
utilization graph, and pick the least-used 20 MHz block (2.4) and 40/80 MHz block (5).

## Validation commands (on AP, read-only)

```bash
ssh <ap>
iwconfig                            # current radio state per interface
iw dev <wlan0> station dump         # connected clients with signal/noise
iw dev <wlan0> info                 # channel, width, txpower
journalctl --since "1 hour ago" | grep -iE "(radar|dfs|deauth|disassoc)"
```

## Verification (D) for any wireless change

After SSID/roaming/channel changes, force a client to reconnect (toggle WiFi off/on) and:

```bash
# On the AP
iw dev <wlan0> station dump | grep <client-mac> -A20
# Should show: signal, tx bitrate, rx bitrate, expected throughput
```

UI: Insights → Client Events → filter by client MAC, observe roam events succeed within a
few seconds, no deauth flapping.

For roaming changes specifically: walk the client between two APs and watch
`iw dev wlan0 station dump | grep <mac>` on each AP. The connected_time should reset on the
new AP cleanly.

## Always Works gate (E)

For wireless, "does work" requires:

1. The exact failing client (or representative one) reconnected and observed connected.
2. Walked the building with the client; roaming behaved as expected (no deauth/reassoc
   storms in client events).
3. `iw dev <wlan0> station dump` shows reasonable signal (> -65 dBm) and tx bitrate.
4. AP system log shows no fresh radar / deauth flapping.
5. Would I bet $100 this holds during the user's actual usage pattern (video calls, etc.)?
