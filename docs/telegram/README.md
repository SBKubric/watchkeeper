# Telegram v0.1: owner operations

**Design, not a release.** One owner can create a Matrix-only account from a phone without handling the recipient’s password or second factor. The account, directory group, successful login and active Matrix sessions are separate facts.

[Design decisions](decisions.md) · [Delivery sequence and acceptance checks](acceptance.md)

## Navigation

Use one editable message with inline buttons. Send important outcomes and alerts separately. `/start` returns home. Show only available actions: Users (`/users`), Needs attention with an unresolved count, History (`/history`) and System (`/status`). Refresh data whenever a navigation button is used. Old navigation is not approval. Accept free text only inside a guided step, not as a command interpreter.

Default to Russian and provide English. Store locale, time zone, notification preferences, quiet hours and page size in PostgreSQL. Record event time in UTC. Never expose connection settings or security policy in chat.

## Create a person

1. Collect login, display name and recipient email. Keep unfinished input in memory. Discard it on restart or after 15 minutes of inactivity. Attempt to remove personal input messages after processing; deletion cannot guarantee that no copies remain.
2. Show the exact proposed account and Matrix grant together. Offer **Create and grant Matrix access** or **Cancel**. Freeze both effects in Core. Expire the one-use approval after five minutes by default. A parameter change requires a new proposal.
3. Show creation and membership as separate results. Grant only to the verified identity returned by this creation. A name collision is not proof of identity. Never adopt or delete an account to compensate for failure.
4. If creation succeeded but the grant definitely failed, preserve the account and offer a separately confirmed grant. If either outcome is uncertain, block changes to this target and open a review. Never retry a write on a lost response.
5. Offer a separate forwardable message with public service addresses, login and instructions. The recipient starts password setup and enrolls MFA. Authelia sends verification material directly through an external mail gateway. Do not accept or relay passwords, codes or reset links. Never infer delivery or successful sign-in from membership.

## Manage access

List, search and inspect only writer-managed identities. Show display name, login, masked email, current Matrix membership, appropriate action and history. Keep technical IDs off the card. Audit explicit email disclosure before displaying it. Remask after 30 seconds by default. Never log incoming text. A failure to edit the message does not establish that the address was hidden.

Expose registered services, not arbitrary groups. Matrix is the only service in this release. Require fresh confirmation for a standalone grant or revoke. Revocation does not end existing sessions. No profile edits, account suspension, import or deletion. Keep logins immutable. Future import requires explicit review; irreversible actions require fresh Web authentication with a second factor.

## Review and history

Discover unresolved cases after startup. Read current state without changing the directory. Require explicit acknowledgement with a single-use review handle valid for five minutes by default. Read again before releasing the target. A change or read error requires fresh review. For uncertain creation only verified absence is eligible; an existing account requires investigation. For membership changes the owner may acknowledge verified membership or non-membership. Acknowledgement settles the review, not the historical outcome. No force release.

Group audit events into operations, newest first. Show ten per page by default, with filters by identity, action, result, period and module. Show a login only when the identity mapping is reliable. Limit Telegram to safe details. Full audit browsing is outside this client.

## System and notifications

Show version, uptime, pending and unresolved counts. Offer one or all read-only checks: Core, PostgreSQL, Telegram, Identity Writer, LLDAP, Authelia and the secret provider. Show check time, latency and a safe reason. Distinguish healthy, degraded, unavailable and unknown. Stale results are unknown. No raw errors, shell, SQL, logs, configuration access or restart actions.

Block unsafe actions immediately. Database loss stops mutations; writer loss disables identity management; directory loss makes membership unknown. Warn when authentication is unavailable. Use only valid existing credentials during a secret-provider outage.

Report success in the conversation. Notify immediately for partial or uncertain results and cases requiring attention, including outstanding problems at startup. Do not alert on routine startup, ordinary approval expiry or unknown senders. Critical alerts bypass quiet hours. For component alerts start with checks every 30 seconds, three consecutive failures to notify, two successes to recover and reminders every 30 minutes. Track each problem separately and group repeated notices. Timeouts are configurable outside chat. Infrastructure monitoring is deferred.
