# Incident write-ups

Short postmortems from the homelab and small-business systems I run. Each one follows the same blameless format: what happened, impact, how it was found, root cause, fix, and what changed so it does not happen again.

Everything is redacted: no IP addresses, hostnames, account IDs or credentials. The timelines, causes and fixes are real.

| Incident | Area | Lesson |
|---|---|---|
| [A job failed, and so did the alert that should have told me](2026-12-alert-shared-failure-domain.md) | Monitoring, alerting, recovery runbooks | An alert that shares a failure domain with the thing it watches is not an alert |
| [A hosting container could reach every other network, bypassing the firewall and the switch](2026-11-vlan-hop-redteam.md) | Networking, VLANs, virtualization, red teaming | A hypervisor's default bridge behavior can be a bigger attack surface than the firewall, and won't show up in a firewall audit |
| [Building camera network down: dead switch, bad fiber, a VLAN one hop short](2026-11-camera-network-vlan-trunk.md) | Networking, fiber, VLANs, documentation | A rerouted path needs the VLAN on every hop; the L3 core beats a stale spreadsheet |
| [Network dropouts: a NIC hang and a leaking switch](2026-11-network-dropouts.md) | Networking, hardware, monitoring | One symptom had two unrelated causes; a second vantage point found both |
| [Nightly backups stopped silently after a reboot](2026-11-silent-backup-failure.md) | Backups, storage, alerting | A backup job with no failure alert is a guess |
| [DNS leak on a VPN-only container](2026-11-vpn-container-dns-leak.md) | VPN, DNS, firewalling | A working tunnel and kill switch do not cover DNS |
| [Hypervisor at 98% swap with almost no load](2026-11-hypervisor-swap-pressure.md) | Virtualization, memory | Guest page cache looks like used memory to the host |
| [Nightly workflow backup stalled after an n8n update](2026-11-n8n-stalled-git-backup.md) | Automation, n8n, backups | "Retry and continue" hid the failure; a read-only copy found the real trigger |
| [Nextcloud phone app kept logging out, only at home](2026-11-nextcloud-app-logout.md) | Reverse proxy, web apps | A proxy that does not pass the original host breaks login flows quietly |

## Format

Every write-up has the same sections, so they can be skimmed:

- **Summary**: two or three sentences
- **Impact**: what was affected and for how long
- **Timeline**: times in Eastern, or relative times where exact schedules are kept private
- **Detection**: how it was noticed
- **Root cause**
- **Fix**
- **Prevention**: what changed afterwards
- **Lessons**
