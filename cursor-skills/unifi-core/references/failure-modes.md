# UniFi Failure-Mode Catalog

Symptom → likely cause → data to confirm. Used by `unifi-diagnose` for first-pass triage.
Each row is intentionally narrow; if multiple match, run them all.

## Throughput

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| Download caps below WAN line-rate while upload is fine (e.g. 900 Mbps down / 1.3 Gbps up on a 2 Gbps plan) | Hardware Offloading disabled by IDS/IPS or Smart Queues; CPU-bound DPI on inbound | `ubnt-systool offload`; Settings → Security state; Settings → Internet → Smart Queues values |
| Both directions cap at exactly 1 Gbps | WAN port negotiated 1G despite multi-gig SFP/RJ45 capability | `ethtool eth0` (or WAN interface); UI Devices → Gateway → WAN → Speed |
| Throughput collapses periodically every few minutes | Smart Queues + DPI fighting offloading; or AQM CPU saturation | Top during a test (`top -d1`); `journalctl -u unifi-network --since 10m` |
| Wired client sees half-duplex / CRC errors | Cable/SFP fault; auto-neg failure | UI Devices → [Switch] → Ports → Statistics; `ethtool <iface>` on gateway |

## Firewall / NAT

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| Traffic drops on VLAN after enabling a firewall rule | Hardware Offloading bypassing the firewall | `ubnt-systool offload`; `nft list ruleset \| grep -c packets` |
| Allow rule appears correct but traffic still blocked | Mixed Traffic Rules + Legacy Firewall Rules (undefined order) | Check Firewall & Security → Traffic Rules vs Firewall Rules; pick one |
| Internal users can't reach a public domain that resolves to a self-hosted service | Hairpin NAT / NAT loopback missing | `dig <domain>` from a client; `nft list table ip nat` |
| Guest VLAN clients can reach LAN | Guest network not actually isolated; missing zone-based deny | UI Settings → Networks → [Guest] → Guest Hotspot toggle; Traffic Rules between zones |

## Routing / Switching

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| DHCP clients on a tagged VLAN get the wrong subnet | Trunk port profile misconfigured (Native VLAN mismatch) | UI Devices → [Switch] → Ports → Profile; `ip addr` on gateway |
| Static route works locally but not for management traffic | PBR rule conflicts with default-gateway lookup | `ip route show table all`; `ip rule show` |
| Random short network outages on a switch | STP convergence after topology changes; or RSTP disabled on uplink | UI Devices → [Switch] → Ports → STP state; `journalctl` for spanning-tree events |
| LAG link doesn't aggregate; traffic uses only one member | LACP not configured on both ends, or hashing algo not matching traffic shape | UI Port Group config; switch-side LACP state |

## Wireless

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| Client roams between APs but loses connectivity briefly | Fast Roaming (802.11r) mismatch — APs on different firmware majors | UI Devices → all APs → Firmware version; SSID → Advanced → 802.11r toggle |
| Dense deployment has poor 2.4 GHz performance | 40 MHz channel width on 2.4 GHz (co-channel interference) | UI Settings → WiFi → [SSID] → 2.4 GHz channel width |
| iOS/Android clients stick to a distant AP | BSS Transition (802.11v) disabled; client clinging to first association | SSID → Advanced → 802.11v; AP Insights → roaming events |
| 5 GHz throughput far below expected | DFS channel triggering radar avoidance, or wrong country code | AP Spectrum view; UI Settings → System → Country |

## DNS / DHCP

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| All clients lose name resolution after a config push | Custom DNS pushed via DHCP, nameserver unreachable | `dig @<custom-ns> google.com +timeout=2` from outside the network |
| Some clients resolve, others don't, after split DNS rollout | Per-VLAN DNS missing on the affected network | UI Settings → Networks → [Network] → DHCP → DNS Server |
| Pi-hole/Unbound stops being used | Client cached prior DHCP lease with old DNS | Force lease renewal on the client; `cat /run/systemd/resolve/resolv.conf` |

## Controller / Management

| Symptom | Likely Cause | Data to Confirm |
|---|---|---|
| Controller unreachable after management VLAN change | Locked out of management interface | Physical/console access required — refuse to recommend without it |
| Devices stuck "Adopting" or "Disconnected" | Inform URL mismatch (controller hostname vs device-cached URL) | `mca-cli` on device → `set-inform`; controller logs |
| Network App update bricks a feature | Major-version upgrade with breaking change (e.g. 7.x → 8.x firewall model) | Check Ubiquiti Community release thread; rollback via UI Settings → System → Firmware |
