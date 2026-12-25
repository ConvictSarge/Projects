# Homelab and Automation Projects

Write-ups of systems I have designed, built and run. Everything here is redacted: no IP addresses, hostnames, account IDs, credentials, client names or personal data. The patterns and lessons are real.

| Project | What it shows |
|---|---|
| [Network modernization for IP video (multi-phase, in progress)](network-modernization/README.md) | An offline, mixed-vendor camera network reconciled from evidence: a read-only collector in plain cmd and curl, MAC/VLAN cross-referencing against the paper runbook, a VLAN/PVID fix that restored live video; roadmap to JSON desired-state profiles, generated vendor configs, camera replacement and drift detection. Updated as each phase lands |
| [Homelab architecture](homelab-architecture/README.md) | Network diagram: edge, VLANs, Proxmox cluster, DNS and reverse proxy, monitoring, backups, remote access |
| [Operations status page](operations-status-page/README.md) | One authenticated page for about 50 services: allow-listed feeds, staleness labels on every figure, attention separated from information; validated 50/50 from outside and inside the network and 80/80 in a browser self-test under the production security policy |
| [Incident write-ups](incidents/README.md) | Postmortems: a job and its alert that shared one failure domain, a self-red-team exercise that found a hosting container could bypass both the firewall and the switch to reach every VLAN, a building's camera network restored over a borrowed fiber trunk (VLAN missing one hop upstream), network dropouts, a silent backup failure, a VPN DNS leak, hypervisor swap pressure, an n8n update that stalled the nightly workflow backup, a reverse-proxy host header that broke a phone login |
| [Windows Server and Active Directory lab](windows-ad-lab/README.md) | Unattended Windows Server 2025 install, DC promotion, OUs, GPOs, fine-grained password policy, onboarding/offboarding PowerShell tested on the live domain |
| [Automated backup restore test](restore-test/README.md) | Weekly restore of the newest backup into an isolated throwaway copy, boot and service check, then cleanup |
| [Proxmox tools packaged as n8n workflows](proxmox-tools/README.md) | Nightly restore drill with no-network copies and safety gates, a monthly PDF written by hand in JavaScript, least-privilege tokens, leak-checked packaging and buyer-style import testing |
| [Approval-gated Proxmox fixes in n8n](proxmox-approve-and-apply/README.md) | Report-to-action workflows: findings confirmed across runs, a signed approval form with a whitelist, re-check right before the change, snapshots and config-digest locking, read-back verification, unit tests with mocked n8n globals |
| [Monitoring as code](monitoring-as-code/README.md) | Prometheus, Proxmox, blackbox and SNMP exporters, Loki with Vector, provisioned Grafana; validated with promtool |
| [Sysadmin scripts](sysadmin-scripts/README.md) | Bash tools with real exit codes: backup age, certificate expiry, DNS leak check, Proxmox health |
| [Router firewall control script](router-firewall-control/README.md) | Bash on the router: iptables and conntrack to block a VLAN or single devices, or allow only an approved list; idempotent rules, a file lock, a status command, and a guard that keeps the router firewall's own mark-saving rule first |
| [Infrastructure as code for a Proxmox lab](infrastructure-as-code/README.md) | OpenTofu, Ansible, cloud-init, least-privilege API tokens, CI with secret scanning |
| [Monitoring and centralized logging](monitoring-and-logging/README.md) | rsyslog, Uptime Kuma, change-only alerting, watchdogs |
| [Small-business back office on n8n](small-business-automation/README.md) | Workflow design, PostgreSQL, payments sandbox, e-signature, test-first change control |
| [Weekly email list on my own stack](weekly-email-list/README.md) | Double opt-in, logic in PostgreSQL functions behind a least-privilege role, claim-before-send so reruns never double-mail, bot-safe confirm and approve links |
| [Per-business website concept images](outreach-concept-builder/README.md) | Python, headless Chromium and a local LLM: parked-domain and bot-wall detection, grounded copy only, brand logo and colours, seeded design variety, watermarked renders for cold email |
| [Website SEO audit to Lighthouse 100](website-seo-audit/README.md) | Audit findings checked before fixing, rules enforced by an idempotent Python step in the site generator, structured data from on-page facts only, a CSP lesson, results checked with Lighthouse and the schema.org validator |
| [Store sales webhook](store-sales-webhook/README.md) | n8n webhook with HMAC over the raw body, claim-before-work deduplication, API read-back, opt-in-only newsletter adds |
| [Rules-based market scanner with paper trading](market-signals/README.md) | Python service behind n8n, Discord bot, enforced API budget, size-only-shrinks risk rule, simulated trades with exposure caps; no advice, no real money |
| [Mission Control dashboard](mission-control/README.md) | A live business and automation dashboard served entirely by n8n webhooks: health by owner, approvals, money and usage gauges, 24-hour replay, test data kept out of live numbers |
| [Usage and budget watches](usage-watches/README.md) | Hourly and daily n8n checks on pay-as-you-go services: spend from balance drops, pace and runaway alerts, one alert per problem via INSERT ... ON CONFLICT |
| [Spoken morning recap](morning-voice-recap/README.md) | Local text-to-speech (Home Assistant + Piper) in two voices, overnight alerts from one log, one Discord DM with a text fallback |
| [Email triage with local LLMs](email-triage-local-llm/README.md) | Self-hosted AI, failure handling, retry queues, human review |
| [Self-hosted voice and chat assistant](self-hosted-assistant/README.md) | Least-privilege tool design, secret masking, Home Assistant, CalDAV |
| [A narrow, audited bridge to coding-agent sessions (TEST-commissioned)](agent-bridge/README.md) | An MCP server with no shell: designated sessions only, deny lists, idempotent directives, hash-chained audit logs, a vault-jailed notes interface; 32/32, 14/14 and 20/20 tests; the final provider leg is not yet proven and not claimed |
| [A team of scoped AI agents in n8n, isolated at the database](scoped-ai-agent-team/README.md) | Ten n8n AI agents for a small business back office, limited by per-agent database roles, safe views, who-may-ask-whom and verified orders, with the tests I ran. |
| [ro-ssh: a read-only SSH wrapper](ro-ssh/README.md) | A wrapper that lets automation inspect a remote host through an allowlist of read-only commands, with output filtering and redaction, instead of handing it a shell. |
| [An isolated test environment inside a production automation host](isolated-test-environment/README.md) | How I gave an automation host a separate test store, config and destination so a workflow could run end to end without touching production state. |
| [Making two hosts enforce the same agent permissions](agent-permission-parity/README.md) | Permission drift between two machines measured with a fixed case runner, then closed with stricter-or-equal policy and a rollback on each host: 61 of 70 to 70 of 70. |
| [Taking alert credentials out of every sender](alert-route-hardening/README.md) | Consolidating dozens of copies of an alert credential into one reverse-proxy front door with an allowlist, repointing 39 active senders in a staged cutover. |
| [Fixing a knowledge-base access gate that pointed at dead paths](vault-access-governance/README.md) | After a reorganization, 9 of 11 access-control patterns pointed at paths that no longer existed. Repairing them restored reads and decision-log writes that had failed silently. |
| [Replacing model calls with plain code where a model adds nothing](deterministic-workflows/README.md) | Classifying all 30 AI-credential workflows, then replacing model calls with deterministic code steps for jobs that have one correct answer: same output, no model call. |
| [Recording a payment exactly once](square-payment-idempotency/README.md) | A guarded database update that records a paid invoice once and only once, with the customer-facing welcome separated onto a branch a human releases. |
| [Making an incident log tell the truth](incident-lifecycle/README.md) | Deduplicating identical incident rows, auto-resolving the ones that clear, and triaging the stale backlog: 254 unresolved rows down to 201 without deleting evidence. |
| [Proving a credential backup actually restores](n8n-key-recovery/README.md) | A restore-decrypt drill in an isolated, network-less container: restore a backup, match the key by hash, and confirm every stored credential still decrypts. |
| [A boot-order race that took down DNS, egress and alerts](boot-order-dns/README.md) | A post-reboot DNS race that silently killed egress and alerts, and the boot-order fix that restored the whole chain. |
| [Recovering a whole lab in the right order](cold-start-runbook/README.md) | A cold-start runbook and an enforced startup order for a whole virtualization lab, so quorum and storage come up before the services that need them. |
| [One writer, read-only replicas: keeping a knowledge base consistent](vault-sync-inventory/README.md) | One canonical writer and read-only replicas for a shared knowledge base, with the sync notes, infrastructure map and health check brought up to date. |
| [When a hand-off fails, someone has to own it](failed-handoff-ownership/README.md) | Bounded retries, a dispatcher step and escalation for work hand-offs that used to fail silently, plus an acknowledgement deadline for returns. |
| [Keeping test data out of real operational numbers](test-data-fencing/README.md) | Keeping test rows out of real operational counts and alerts, after a nightly figure turned out to be entirely test data. |
| [Routing routine alerts through a classifier instead of straight to me](alert-classifier-routing/README.md) | Routing routine, non-urgent watchdog alerts through a classifier that turns them into one task and one decision item, leaving urgent paths untouched. |
| [One input contract instead of five parsers](status-report-contract/README.md) | Replacing five different parsers with one canonical parser for the ID list that feeds a status-report consolidation step. |
| [An order from the assistant can be created, but not opened, without me](order-confirmation-guard/README.md) | Verifying that a voice assistant can create a pending order but cannot open one, because opening needs an out-of-band confirmation only I can complete. |
| [Closing the last writer that bypassed the shared publish path](legacy-writer-migration/README.md) | An estate-wide inventory that found the last workflow writing directly to a coordination log, then routed it through the shared publish path. |
| [Replacing a shared vault-read service with a scoped, authenticated gateway](vault-read-gateway/README.md) | Replacing a shared vault-read service with one authenticated, scoped gateway for an assistant: read-only paths plus write access to its own inbox only. |
| [Alerting that still works when the automation host is down](host-independent-alerting/README.md) | An external dead-man heartbeat and an emergency alert path that do not run through the automation host, so an outage of the host is still reported. |
| [Keeping an automation host from fighting itself](automation-host-hygiene/README.md) | A poller bounded to one run at a time, a 1 GB cap on temp space, a test instance retired with its data kept, and legacy schedules switched off. |
| [Locking down privileged database writes and the ledger](database-write-lockdown/README.md) | Revoking PUBLIC execute on privileged PostgreSQL functions and making a ledger immutable, with a row hash that makes any rewrite visible. |
| [Making an outage detector tell the truth](truthful-outage-detection/README.md) | A watchdog that blamed the wrong cause, fixed to report what it actually measured, plus a pause-and-restore package proven in an isolated test instance. |
| [A runbook gateway with an explicit authority switch](gated-runbook-gateway/README.md) | Recovery and patching runbooks behind a gateway with an authority switch, quorum, backup, scope and rate guards, and an append-only audit chain. |
| [Catching tests that pass for the wrong reason](catching-false-passes/README.md) | A mocked path replaced by a real one, permission drills where a denial is the pass, and an evidence review rebuilt to fail closed: 39 of 39 assertions. |
| [Backup and configuration hygiene](backup-config-hygiene/README.md) | Every workflow export parsed, stale task definitions cleaned, 354 duplicate copies archived, and missing records restored and hash-verified. |
| [The Discord command center](discord-command-center/README.md) | Running automation from Discord: commands tied to an identity registry, one message and thread per request, approvals with buttons, and a hard rule that a chat reply can never approve money, contracts or production. |
| [Scoped Gateway for a Secondary AI Integration](scoped-ai-integration-gateway/README.md) | Verifying a scoped, read-only integration gateway without adding another actor with production authority. |
| [Evidence Pointers Instead of Narrative Claims](evidence-pointers-over-narrative/README.md) | Giving an independent reviewer stable, checkable references instead of asking them to trust a completion report. |
| [Routing Engineering Status to Its Owner Instead of the Human](status-routing-not-escalation/README.md) | Routing routine engineering status to the responsible subsystem while preserving genuine owner decisions. |
| [Cutting Over a Remote Ops Dashboard Without a Big-Bang Risk](ops-dashboard-safe-cutover/README.md) | Bringing an operations dashboard live through existing authenticated control paths. |
| [Locking Down Publicly-Reachable Automation Webhooks](public-webhook-allowlisting/README.md) | Restricting public automation hooks and verifying the boundary from allowed and unlisted hosts. |
| [A Fail-Closed, Multi-Agent Consensus Mechanism](fail-closed-consensus-mechanism/README.md) | Deploying a three-agent quorum mechanism that defaults to inaction when agreement is missing. |
| [Truthful Status Rollups When the Roster Changes](truthful-status-rollups/README.md) | Distinguishing missing status inputs from a genuine zero-blocker result. |
| [A Deterministic, Fail-Closed Defense for a Public Contact Form](deterministic-contact-form-defense/README.md) | Testing layered form defenses with concurrent requests and a single-use challenge token. |
| [Vetting Third-Party Repositories Before Giving an Agent New Capabilities](vetting-third-party-agent-skills/README.md) | Evaluating repository licensing and independently testing fresh implementations before deployment. |

## Environment

- Two-node Proxmox VE cluster (VMs and LXC containers) with an Unraid NAS for storage and backups
- Linux and Windows Server guests; a lab Active Directory domain
- Docker for most services; Cloudflare Tunnels for anything public
- PostgreSQL with per-role access and row-level security
- n8n for automation; small Python services where n8n is the wrong tool
- Prometheus, Grafana, Loki and Uptime Kuma for monitoring; Discord and phone push for alerts

## How I work

- Test in a sandbox copy first, keep a rollback version, make the smallest change, verify on the live system.
- Write down what changed, why, and how to undo it.
- Alerts should be rare and mean something.
