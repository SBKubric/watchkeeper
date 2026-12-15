# Watchkeeper — release map

Planning document. No release is available yet.

## Destination

Specify a standalone modular operations system. Its first useful result is a Matrix-only account created from the owner's phone, without an operator shell or directory UI. The person sets a password, enrolls a second factor and signs in to Matrix. Neither operator nor bot handles their password. Prove this path and denial of unrelated access before expanding the product.

Planning is complete when the [decision records](adr.md) and [open decision tickets](questions.md) agree, the first release has testable boundaries and its blockers have evidence-backed answers. Discovery is complete; those answers are not.

## Product boundary

The product ships reusable components and example configurations. Each deployment owns its inventory, mail gateway, access policies, backups and infrastructure automation. Do not put deployment data in this repository or its issues.

## Decisions so far

Deliver vertical slices. A slice includes authorization, failure handling, tests, audit and operator feedback. Each release needs a clean installation, a rollback path and a verifiable acceptance scenario. Dependencies are not a mandate to build later features early.

| Release | Scope | Observable gate |
| --- | --- | --- |
| v0.1 | Go Core, PostgreSQL migrations, secret provider, REST/OpenAPI, Telegram menus, confirmations, audit, LLDAP Identity, CI, backup | Create, list, find and inspect a person, grant or remove the configured Matrix group, initiate reset. Complete the first login without SSH. A stranger receives silence. Do not claim existing Matrix sessions ended. |
| v0.2 | Agent, gRPC/mTLS, reconnect, SQLite buffer, VictoriaMetrics, CPU/RAM/swap/network/filesystems/uptime/systemd, incidents, Telegram graphs, Canary | Disconnect Core; Canary reports loss and recovery, buffered samples return without duplicate incidents. |
| v0.3 | SMART, ZFS, LVM-thin, inodes, growth, backup age, RPO, two destinations and restore evidence | Detect a filling host pool despite free guest space; distinguish a successful upload from a verified restore. |
| v0.4 | Vue/TypeScript Web, OIDC, SSE, dashboards, Identity, incidents, settings, audit | Owner operates earlier features without Telegram. |
| v0.5 | Proxmox, Docker, Kubernetes, overlay, DNS, HTTP/TLS, secrets and identity health, dependency graph | A parent outage groups affected services; VM operations use authorized service APIs, not a root agent. |
| v0.6 | Independent encrypted Matrix client, commands, charts, fallback delivery, invitations and session controls | Verify fallback with Telegram down; validate session termination separately from group removal. |
| v0.7 | Local privileged helper, automation, YAML and Web rule editor, verification and escalation | A failed action stops at its limit and escalates. Agents execute no privileged actions before this release. |
| v0.8 | Provider-independent LLM, incident analysis, filtered on-demand logs, registered tools | Model outage leaves normal functions intact; a model cannot confirm its own action. |
| v1.0 | Security, load, recovery, upgrades, rollback, version compatibility and documentation | Rehearse a fresh install and recovery without relying on the failed component. |

## Not yet specified

Resolve Q1–Q4 in [the research queue](questions.md) before v0.1 implementation. Later gates include channel isolation, metrics cost and deployment-specific storage thresholds. The ADR numbers here are local to Watchkeeper.

## Out of scope

Multi-operator self-service, arbitrary remote shells, dynamic plugins, a second command consumer, HA Core, continuous log ingestion, automatic destructive remediation and exposing private services directly to the internet.
