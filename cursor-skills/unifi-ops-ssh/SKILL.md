---
name: unifi-ops-ssh
description: >-
  Safe SSH execution layer for UniFi changes. Use when a fix designed by a unifi-* domain
  skill needs to run against a real device (gateway, switch, AP). Owns SSH inventory
  lookup, risk classification, rollback capture, ephemeral-CLI warnings, and the Always
  Works (E) gate. No execution without a confirmed inventory entry and a captured rollback.
---

# UniFi Ops — Safe SSH Execution

This is the **only** skill allowed to run write operations against a UniFi device. Every
other unifi-* skill produces a fix; this skill executes it under safety rails.

## Pre-flight (every time)

Before ANY command runs:

1. **Inventory check.** The target host must exist in `~/.config/unifi-specialist/inventory.yaml`
   (template: [`../unifi-core/references/inventory.example.yaml`](../unifi-core/references/inventory.example.yaml)).
   No inventory entry → no execution. Ask the user to add it.
2. **Reachability check.** `nc -zw3 <host> 22` (or `ssh -o ConnectTimeout=3 <user>@<host> exit`).
   Must succeed before any write op.
3. **Rollback captured.** The inverse command (or original config snapshot) must be
   recorded in your response BEFORE the change command runs. If you can't articulate the
   rollback, you cannot make the change.
4. **Risk classified.** See risk table below. Medium and high require explicit user
   confirmation in this conversation.

## Risk Classification

| Risk | Examples | Auto-execute? |
|---|---|---|
| **safe** | `ip route show`, `ubnt-systool offload`, `nft list ruleset`, `iw dev … station dump`, restart a single AP via `mca-cli` | YES, on user request |
| **medium** | Single firewall allow/deny via UI, single port profile change, AP firmware update on one device, DHCP option change on one VLAN | NO — explicit "yes execute" required |
| **high** | Management VLAN change, "Block All" default policy, controller migration, mass firmware update, STP disable, full backup restore | **NEVER auto-execute.** Always advisory + manual UI step. |

If ambiguous, escalate the classification one level. When in doubt, treat as high.

## Inventory Model

```yaml
site: <name>
devices:
  gateway:
    - name: udm-pro
      role: gateway
      host: 192.168.1.1
      user: root
      ssh_key: ~/.ssh/unifi
      model: UDM-Pro
  switches: [...]
  access_points: [...]
tags:
  multi_gig_clients: [...]
```

Auth: **SSH key only.** Passwords are not supported by this skill.

```bash
# One-time setup the user runs:
ssh-keygen -t ed25519 -f ~/.ssh/unifi
ssh-copy-id -i ~/.ssh/unifi.pub root@<device>
```

## Standard SSH Connection

```bash
ssh -i ~/.ssh/unifi -o ConnectTimeout=5 <user>@<host>
```

Always use `-o ConnectTimeout=5` so a hung host doesn't block diagnosis.

For one-off commands (preferred for ops):
```bash
ssh -i ~/.ssh/unifi -o ConnectTimeout=5 <user>@<host> "<command>"
```

This makes the action atomic and the rollback trivially script-able.

## Rollback Capture (Mandatory)

Before any write op, capture rollback:

| Change type | Rollback capture method |
|---|---|
| Static route add | `ip route show <prefix>` BEFORE; rollback is `ip route del <same-prefix>` (or restore via UI) |
| Firewall rule (CLI temp validation only) | Capture full `nft list ruleset` to a file; rollback = re-apply the saved file |
| Port profile change | Screenshot the current profile assignment in UI; rollback = re-select it |
| Threat Management toggle | Note current mode; rollback = set back to that mode in UI |
| Hardware Offloading toggle | Note current state; rollback = set back |

Rollback must appear in section **C** of your output BEFORE the apply step.

## Ephemeral CLI Warning

CLI changes on UDM/UXG devices are **ephemeral**. The UniFi inform protocol pushes UI-set
config to the device on every reconnect; CLI-set state is overwritten on:
- reboot
- re-provision (e.g. after adopting again)
- Network App configuration push

After **every** CLI change, your response must include:

> **Persistence reminder:** This was applied via CLI for validation. The change will be
> lost on the next reboot or config push from the controller. Mirror it in the UniFi
> Network UI now: [exact UI path].

If the change has no UI equivalent, escalate immediately — that's a sign you're using CLI
for something that should be done via the controller.

## Verification (D) Templates

Hand back to the calling skill, but ensure these run for the most common ops:

| Op | Verification |
|---|---|
| Hardware offload toggle | `ubnt-systool offload` + multi-stream `iperf3 -P 8` |
| Static route add | `ip route get <test-ip>` + `ping -c 4 <target>` |
| Port profile change | `ip addr` from a client in that VLAN + DHCP renewal cycle |
| Firewall rule add | `nft list ruleset \| grep <rule>` + actual client-side action that should/shouldn't work |
| AP restart | UI Devices view shows AP back online + `iw dev <wlan0> station dump` shows clients re-associated |

## Always Works (E) — Final Gate

Before reporting the change as complete:

1. **Verification command ran and output captured.** Quote the actual output, not a
   summary.
2. **Original symptom retested.** Run the exact thing the user said was broken.
3. **Expected result personally observed.** A number, a route, a counter — concrete.
4. **Logs/counters checked.** `journalctl -u unifi-network --since 5m`, `nft list ruleset`
   counters, `dmesg` for hardware errors.
5. **$100 confidence.** Would you bet on this surviving the next reboot, the next
   user-action, the next 24 hours?

If any answer is NO → you are NOT done. Loop back to fix design (`unifi-firewall`, etc.) or
escalate to the user.

## Banned Phrases

Never write any of these:

- "This should work now"
- "Try it now" (without your own prior verification)
- "The logic is correct, so..."
- "I've fixed it" (without observed evidence)

These are the four signals of unverified work. Self-censor. Loop back instead.

## Hand-off

When the (E) gate passes:
- Confirm the persistence reminder is in the user-facing response.
- Confirm the rollback command is documented.
- Close out with the full A/B/C/D/E block.
