# Watchkeeper — open decisions

[Release map](map.md) · [Architecture](adr.md)

## Q1 · How does a new person complete secure enrollment? — v0.1

Authelia delivers enrollment messages to the recipient through an external SMTP gateway. The provider belongs to deployment configuration. Compare a user-initiated password reset with a supported invitation flow. Do not forward reset links, codes or passwords through the owner, chat, logs or audit. Verify expiry, replay rejection, failed delivery and recovery with a disposable identity. Pass when only the recipient handles password and MFA setup and can sign in without receiving unrelated access.

## Q2 · What is the smallest safe directory write boundary? — v0.1

Compare native delegated LLDAP privileges with a narrow server-side intermediary. Check the selected release's permission model and the identity reconciler. Require negative tests for privileged users, service names, arbitrary groups, duplicate emails and attempted privilege escalation. Pass when create/list/grant/revoke is idempotent and a failure after creation cannot grant unrelated access. Distinguish revoking future sign-in from ending live Matrix sessions.

## Q3 · What makes confirmation and retry safe? — v0.1, depends on Q2

Compare single-use server-side intents with signed requests and a replay ledger. Trace a double tap, wrong owner, stale menu, changed parameters, process restart and a directory success followed by database failure. Pass when retries converge to one verified outcome or explicit reconciliation, with a redacted audit trail. Deny destructive operations without fresh Web authentication.

## Q4 · What must a restore recover? — v0.1, depends on Q1–Q3

Compare restoring Core alone with coordinated reconciliation against live identity state. Specify backup owners, migrations, revocation and rollback evidence. Pass when a restored database neither replays approvals nor restores access removed since backup, and the owner can verify a restored account without exposing credentials.

## Q5 · What remains observable during a partition? — v0.2

Compare isolated notification delivery with direct bot-token access on the edge. Preserve one polling client, the same Telegram identity and no Canary control path. Verify heartbeat authenticity, loss of overlay only, home outage, edge outage, OpenBao cold start, simultaneous recovery and unavailable Telegram. Pass when the alert states what was observed, recovery is deduplicated and no second command consumer exists. Document unavoidable blind spots.

## Q6 · Which storage and aggregation strategy fits the budget? — v0.2

Compare scheduled aggregation with native storage capabilities. Measure cardinality, disk growth, late buffered samples and query cost for each retention tier. Pass when a reproducible estimate and replay test support the retention policy or the owner approves a revision. Report assumptions separately from measurements.

## Q7 · What constitutes a failed storage or backup check? — v0.3

Compare fixed thresholds with growth-based lead times per ZFS pool, thin data, thin metadata and guest filesystem. Require measured growth and a documented intervention window. Compare backup age against each declared RPO and require separate evidence of restore. Pass when a healthy guest cannot hide a critical backing pool and a successful upload cannot masquerade as a verified recovery.