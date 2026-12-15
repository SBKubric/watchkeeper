# Watchkeeper — draft architecture decisions

These records capture design intent, not implemented behavior. Open details are in [the decision queue](questions.md).

## ADR-001 · A modular core with independent clients

Use a Go modular monolith on a dedicated VM outside the cluster being monitored. A built-in module registers a command group, typed arguments, permissions, audit semantics and any metrics, events and rules. Agent collectors and client presentations are optional. Clients implement their own menus and charts; a new command does not automatically acquire a UI. Telegram, Matrix and Web share operations, not business logic duplicated in handlers. Use REST/OpenAPI and SSE; Go for chat clients and Vue/TypeScript for Web. Run server components in Compose. Keep vendor integrations replaceable.

## ADR-002 · Owner and authority

Map one owner to explicitly configured Telegram and Matrix IDs and OIDC issuer/subject. No chat enrollment. Ignore unknown chat senders. READ requires no confirmation; WRITE requires confirmation; DISRUPTIVE shows consequences and requires explicit approval; DESTRUCTIVE requires fresh Web 2FA and is unavailable before that mechanism exists. Bind approval to owner, operation, target, parameters and expiry. Audit initiator, channel, time, target, changes, approval, execution and verification, including automated actions. Never record secrets.

LLDAP owns accounts and group membership. Authelia authenticates; Matrix maintains its own sessions. Manage only Matrix membership, never general administrator groups. Removing a group does not terminate a session. Distinguish access withdrawal from irreversible deactivation. Do not use the Telegram bridge as an administrative endpoint.

## ADR-003 · Agents initiate connections

Go agents run under systemd and open persistent bidirectional gRPC/Protobuf streams over mTLS. Support externally issued PKI credentials and single-use enrollment, distinct identities, renewal and revocation. States: pending, online, degraded, offline, maintenance, revoked, retired. Reconnect as the same verified identity. Buffer bounded telemetry in SQLite, expire stale commands and report capabilities. Install and update through deployment tooling; Core reports version mismatches, never pushes executables.

Agents run unprivileged. A separate local helper later accepts only typed, locally allowed operations over a Unix socket. Core cannot grant arbitrary host access. Offline agents continue checks and only explicitly authorized local rules once automation ships.

## ADR-004 · Observe failures independently

Only the primary Telegram client receives commands. Edge Canary observes heartbeats and sends alerts via the same bot, never polls for updates or executes commands. Core monitors Canary in return. Telegram credentials are not inherently send-only. Loss of contact is not proof of power loss. Start with 15 s Core heartbeats, warning at 60 s, critical at 3 min, reminders every 30 min and recovery after three consecutive heartbeats. Agent heartbeat is independently 10 s.

Use PostgreSQL for operations, configuration, incidents and audit; VictoriaMetrics for series. Database loss blocks mutations; telemetry should continue where possible. Metrics-store loss buffers samples. Identity outage blocks new Web logins, not independently authenticated channels. On secret-provider failure honor existing credential lifetimes, fail closed for missing grants and keep collecting. No implicit disk cache of secrets. Back up PostgreSQL, configuration, agent registry, policies and audit to two encrypted destinations; verify restores. Metric history tolerates bounded loss. Buffers and caches are disposable.

## ADR-005 · Measurements, events and incidents

A metric measures; an event records a change; an incident tracks a problem through detection, acknowledgement, work, recovery and closure. Model dependencies as a graph with discovery and manual corrections. Deduplicate, group and inhibit downstream symptoms; keep suppressed evidence. Support maintenance, cooldown, hysteresis, escalation, interactive cards and recovery notifications. Severity: INFO, WARNING, CRITICAL, EMERGENCY. Self-monitor queues, delay, buffers, stores, clients, delivery, certificates, rules and Canary. A safe self-test distinguishes channel acceptance from human acknowledgement.

Initial collection intervals: 15 s CPU/RAM/network; 30 s services, containers, guests and Kubernetes; 1 min filesystems; 5 min ZFS; 15 min SMART and backup checks; 6 h TLS. Allow per-object overrides and bounded diagnostic bursts. Retention targets: raw 30 days, five-minute aggregates six months, hourly aggregates two years; incidents two years, automation history one year, audit three years. Validate feasibility before promising these targets.

## ADR-006 · Bounded remediation

Git owns deployment and security ceilings. Operational settings live in the backed-up database; secrets stay in the configured provider. Threshold precedence: global, module, group, object. Support thresholds, absence, rates, predictions, states, composite and schedule conditions. Defer statistical anomaly detection. YAML and Web share a rule model: trigger, conditions, actions, verification, retries, cooldown, escalation. Default OBSERVE; SUGGEST requests confirmation; AUTO requires explicit bounded authorization. No automatic deletion, shutdown of the hypervisor, policy elevation or disclosure of secrets.

The optional LLM can analyze filtered telemetry and bounded log excerpts and request registered commands through normal authorization. It has no direct shell, secret, database or agent access. No autonomous approval. Deterministic monitoring and recovery work without a model.