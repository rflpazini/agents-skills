---
name: unifi-dns-dhcp
description: >-
  UniFi DNS and DHCP configuration — per-VLAN DNS, custom resolvers (Pi-hole/Unbound),
  split DNS, and DHCP option safety. Use when the symptom involves name resolution failing
  after a config change, clients pulling wrong leases, or split-DNS misbehavior. The dig
  pre-flight rule is non-negotiable here.
---

# UniFi DNS & DHCP

Produces sections **B (validation)** and **C (fix)** for DNS/DHCP problems.

## The DNS Pre-flight Rule

Before recommending a custom DNS server in DHCP options, **always** validate it from
outside the network first:

```bash
dig @<custom-ns-ip> google.com +timeout=2
```

If this fails or times out, **do not deploy**. All DHCP clients will lose name resolution
on the next lease renewal — typically within 24 hours. This is one of the highest-impact
self-inflicted outages in home/SMB networks.

This rule is repeated on every DHCP-DNS recommendation. Repeat it to the user verbatim.

## DHCP Configuration Locations

UI: Settings → Networks → [Network] → DHCP section.

Per-network (per-VLAN) options:
- DHCP Range
- DNS Server (override) — supports per-VLAN custom resolver
- Default Gateway (rare; use only for advanced split-routing)
- DHCP Leases (reservations via Clients → [Client] → Network → Fixed IP)

Global options:
- Settings → Networks → [Default Network] → DHCP — applies if a network doesn't override.

## Per-VLAN DNS (recommended)

For split DNS or per-zone filtering, configure DNS per VLAN, NOT globally. This is critical:

| Use case | Per-VLAN DNS |
|---|---|
| Pi-hole/Unbound for Trusted, public DNS for Guest | YES |
| Different DNS filtering for kids' devices | YES |
| Internal name resolution for a homelab subnet only | YES |

UI: Settings → Networks → [Network] → DHCP → DNS Server → enter the resolver IP(s).

### Validation

```bash
# From a client in the affected VLAN, AFTER lease renewal:
cat /run/systemd/resolve/resolv.conf      # Linux
scutil --dns | grep "nameserver"          # macOS
ipconfig /all                             # Windows
```

Expected: the custom resolver IP appears as the active DNS server.

```bash
# Confirm name resolution actually works through it:
dig google.com
dig <internal-domain.lan>                 # if you have internal names
```

### Fix sequence (with rollback)

Before changing:
- Capture current DNS Server values per VLAN (screenshot the UI screen).
- `dig @<new-ns-ip> google.com +timeout=2` — must succeed.

Apply:
```
UI: Settings → Networks → [Network] → DHCP → DNS Server → set <new-ns-ip>
```

Stage: change ONE network first (e.g. a test VLAN). Force a client lease renewal.
Validate name resolution. Only then roll out to other VLANs.

Rollback: re-enter the original DNS Server values from your screenshot.

## Split DNS (Internal vs External)

Goal: `service.example.com` resolves to a LAN IP from inside, public IP from outside.

UniFi options:

1. **DNS Filters / DNS Records** (modern Network App): UI → Settings → Routing → DNS →
   add an internal A record. Cleanest path for simple cases.
2. **External resolver** (Pi-hole / Unbound / AdGuard Home): runs on the LAN, configured
   per VLAN as the DNS Server. Allows full local zones, blocklists, conditional forwarding.

Recommend external resolver if:
- You need blocklists / ad-blocking
- You have multiple internal zones
- You need split-horizon for many domains

Recommend UniFi DNS Records if:
- You have 1–5 internal overrides
- You want zero extra infrastructure

## Pi-hole / Unbound Integration

If the user runs Pi-hole on a static IP inside the LAN:

1. Set the host to a static IP via DHCP reservation (Clients → [Pi-hole] → Fixed IP).
2. In Pi-hole's upstream config, point to a real upstream (1.1.1.1, Unbound, etc.).
3. In UniFi: Settings → Networks → [each VLAN that should use Pi-hole] → DHCP → DNS Server
   → Pi-hole IP.
4. Force lease renewal on a test client; validate resolution works.
5. Roll out to remaining VLANs.

### Common breakage

- **Pi-hole goes down** → entire network loses DNS. Mitigate: secondary DNS in DHCP options
  (e.g. `<pihole-ip>, 1.1.1.1`). Note: many clients only use the primary; a secondary
  resolver is best-effort.
- **Pi-hole upgrade kills resolution** → keep a 5-second `dig @<pihole>` smoke test in a
  cron / monitor.

## DHCP Reservations

UI: Clients → [Client] → Network → Fixed IP. Or: Settings → Networks → [Network] → DHCP →
Static DHCP Leases.

The reservation must be inside the DHCP range OR explicitly outside it (depends on UniFi
version; modern versions accept both, older versions reject reservations outside the
configured range).

## Verification (D) for any DNS/DHCP change

After every change, on a real client in the affected VLAN:

```bash
# Force a fresh lease (Linux example)
sudo dhclient -r <iface>
sudo dhclient <iface>

# Confirm new DNS server is active
cat /run/systemd/resolve/resolv.conf

# Confirm resolution works for both public and (if applicable) internal names
dig google.com
dig <internal-domain.lan>

# Confirm a real application works
curl -v https://google.com
```

## Always Works gate (E)

For DNS/DHCP, the gate must answer:

1. Did I run `dig @<new-ns> google.com` BEFORE deploying? (paste output)
2. Did I force a lease renewal on a real client and observe the new DNS server in
   `resolv.conf`?
3. Did I resolve both a public name AND an internal name (if split DNS)?
4. Did I check Pi-hole / Unbound logs for the lookup arriving as expected?
5. Would I bet $100 this still works tomorrow when leases naturally renew? (Most DNS-DHCP
   outages surface 12–24h later — sleep on it before declaring done if at all unsure.)
