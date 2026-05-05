---
name: unifi-routing-switching
description: >-
  UniFi VLANs, static and policy-based routes, STP/RSTP, link aggregation (LAG/LACP), and
  switch port profiles. Use when the diagnosis points to a routing or layer-2 issue: wrong
  subnet on a VLAN, static route not taking effect, STP convergence outages, LAG not
  aggregating, or trunk port misconfiguration. Always loaded after unifi-core/unifi-diagnose.
---

# UniFi Routing & Switching

Produces sections **B (validation)** and **C (fix)** for routing/L2 problems. Read-only
data collection lives in `unifi-diagnose`; execution lives in `unifi-ops-ssh`.

## VLANs

### Trunk vs Access port

Every switch port is one of:

- **Access (untagged)** — single VLAN, untagged frames; for end devices.
- **Trunk (tagged)** — multiple VLANs, tagged frames; for uplinks to other switches/APs/gateways.
- **Hybrid** — one untagged "Native" VLAN plus tagged VLANs (most common for AP uplinks).

**The most common failure**: Native VLAN mismatch on a trunk. The connected device expects
untagged traffic on VLAN X, but the switch port has Native VLAN Y → DHCP fails or pulls the
wrong subnet.

### Validation

```bash
ssh <gateway>
ip addr show           # confirm gateway interface IPs per VLAN
```

UI: Devices → [Switch] → Ports → [Port] → Profile. Note Native VLAN and Tagged VLANs
explicitly. Compare to what the connected device (AP, switch, server) expects.

### Fix

UI: Devices → [Switch] → Ports → [Port] → Port Profile → set:
- Native Network: the untagged VLAN the connected device expects
- Tagged Networks: every VLAN that should traverse this trunk

Rollback: previous Port Profile assignment. Capture it BEFORE changing.

## Static Routes

UI: Settings → Routing → Static Routes → Create Entry.

Fields:
- Destination network: e.g. `10.10.20.0/24`
- Type: Next-hop (most common) or Interface
- Next-hop IP: e.g. `192.168.1.1`

### Validation

```bash
ssh <gateway>
ip route show table main                      # static route should appear here
ip route get <destination-ip-in-target-net>   # confirm path resolution
```

### Common pitfall

If the route works for users but not for the gateway itself (e.g. monitoring traffic), it's
likely a Policy-Based Routing rule overriding the main table. See PBR section.

## Policy-Based Routing (PBR)

Available in Network App 7.4+. UI: Settings → Routing → Policy-Based Routes.

Use when you need to send specific traffic out a different interface (e.g. VPN provider for
one VLAN only).

### Validation

```bash
ssh <gateway>
ip rule show                  # PBR rules; lower priority = checked first
ip route show table all       # routes per table
ip route show table 100       # example custom table; replace with actual table id
```

### Common pitfall

PBR rules can shadow the default route for management traffic. If the controller suddenly
can't reach the internet but clients can, check PBR before anything else.

### Fix

Capture rollback (the existing rule order from `ip rule show`) BEFORE editing.

UI: Settings → Routing → Policy-Based Routes → adjust source, destination, gateway,
priority. Lower priority = evaluated first.

## STP / RSTP

Spanning Tree prevents loops. **Never disable it without a complete physical loop audit.**

### Validation

```bash
ssh <switch>
# View per-port STP state via UI; CLI access varies by switch model.
```

UI: Devices → [Switch] → Ports → [Port] → STP state (Forwarding, Blocking, Listening,
Learning, Disabled).

### Common configuration

- **Edge ports** (end devices): enable PortFast / Edge Port. Skips the listening/learning
  phase, ports come up faster.
- **Uplink ports** (switch-to-switch, AP uplinks): leave full STP/RSTP. NEVER enable
  PortFast on a port that might form a loop.
- **STP priority**: set the most central switch as root bridge (lower priority = root).

### Anti-pattern

Disabling STP on any port to "fix" a slow boot. Symptom returns later as a broadcast storm
when someone plugs a cable wrong. Always solve root cause (PortFast for edge, leave RSTP
elsewhere).

## Link Aggregation (LAG / LACP)

UI: Devices → [Switch] → Ports → Create Port Group → select 2+ ports → choose LACP.

Both ends must support LACP. Common breakage: the switch is configured for LAG, the
connected device (NAS, server) is not, or vice versa.

### Validation

```bash
# On Linux client side:
ethtool <bond-iface>
cat /proc/net/bonding/<bond-iface>
```

UI: Devices → [Switch] → Ports → port group page shows aggregation state.

### Common pitfall

Hashing algorithm. If LAG is up but traffic only uses one member, the hash is collapsing
flows to a single member. UniFi default (L2) hashes by MAC; for VM hosts where MAC
diversity is low, switch to L3+L4 (IP+port) hashing if available.

## Verification (D) for any routing/switching change

After every change:
```bash
# From a client in the affected scope:
ping -c 4 <target>
traceroute <target>          # confirm path matches the intent

# On gateway:
ip route get <test-ip>       # active path resolution
```

For VLAN changes, additionally:
```bash
# Renew DHCP on a client in the affected VLAN
sudo dhclient -r <iface>
sudo dhclient <iface>
ip addr show <iface>         # confirm correct subnet
```

## Always Works gate (E)

Hand to `unifi-ops-ssh`. Reality-check questions for this domain:

1. Did I observe `ip route` output containing the new route?
2. Did I successfully reach the target from a client (not just from the gateway)?
3. Did I check `journalctl` for STP topology change events after the port change?
4. Did I confirm the rollback command would restore prior state?
5. Would I bet $100 the next reboot doesn't re-break this? (CLI changes are ephemeral —
   confirm UI persistence)
