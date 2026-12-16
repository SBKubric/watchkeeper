# Telegram v0.1: delivery and acceptance

[Contract](README.md) · [Decisions](decisions.md) · [Product map](https://github.com/SBKubric/watchkeeper/issues/1)

Planned work, not release evidence. Follow the sequence below. Each slice must exercise its own denial paths before handoff. Do not postpone audit, safe recovery or transactional enqueueing until the history and delivery screens exist.

## [T1 — Authenticate owner updates and deduplicate long polling](https://github.com/SBKubric/watchkeeper/issues/10)

Direct prerequisites: none.

Build the minimal Go Bot API transport and a single polling loop behind a typed Core interface.

- Reject invalid configuration before polling. Check private chat, sender and chat IDs on every message and callback; strangers receive no reply.
- Simulate duplicate updates and crashes around durable progress in PostgreSQL. Do not lose accepted work or dispatch twice. Never persist raw chat text.
- Use a local API emulator. Verify that errors and logs never expose the bot token.

## [T2 — Build bilingual menus and owner preferences](https://github.com/SBKubric/watchkeeper/issues/11)

Direct prerequisites: T1.

Provide inline navigation, guided input and persistent preferences.

- Test /start, /users, /history and /status in Russian (default) and English. Show only available actions, including the unresolved count.
- Refresh data on navigation. Expire idle drafts after 15 minutes by default and discard them on restart.
- Persist locale, time zone, notification preferences, quiet hours and page size. Deny security or connection changes through chat.

## [T3 — Report component health and safe diagnostics](https://github.com/SBKubric/watchkeeper/issues/12)

Direct prerequisites: T2.

Expose read-only checks for Core, PostgreSQL, Telegram, Identity Writer, LLDAP, Authelia and the secret provider.

- Show version, uptime, pending approvals, unresolved cases, latency and check time. Distinguish healthy, degraded, unavailable and unknown. Stale data is unknown.
- Block unsafe actions immediately when dependencies fail. Exercise database loss and expired credentials; never bypass authorization.
- Expose no shell, SQL, raw provider errors, configuration, logs or restart controls.

## [T4 — List, find and inspect managed accounts](https://github.com/SBKubric/watchkeeper/issues/13)

Direct prerequisites: T2, T3.

Extend the typed read boundary in #3; do not repurpose recovery observations as directory search.

- Paginate and search only accounts created and tracked by the writer. Refuse unmanaged, privileged, service and replaced identities.
- Show name, login and verified Matrix membership. Mask email, audit before revealing it and remask after 30 seconds by default.
- Test concurrent changes and reused names. Do not expose another identity’s history.

## [T5 — Confirm account creation and Matrix access together](https://github.com/SBKubric/watchkeeper/issues/14)

Direct prerequisites: T4.

Extend Core in #4 for one approval covering two distinct effects. Do not chain independent approvals in the client.

- Collect login, display name and email. Freeze both effects before approval. Grant only against the verified UUID created by this request.
- Test double taps, cancellation, expiry, collisions, lost receipts and a crash between steps. Invalidate pending approvals and review handles on Core restart, even in the same generation.
- Keep the account on confirmed grant failure; require fresh approval to grant again. Quarantine uncertainty without replay. Persist audit and important notification work with the result.
- Provide shareable instructions only. Never relay enrollment secrets or claim first login; see #2.

## [T6 — Grant and revoke Matrix membership safely](https://github.com/SBKubric/watchkeeper/issues/15)

Direct prerequisites: T5.

Expose typed membership changes for the configured Matrix service only.

- Require a fresh confirmation bound to actor, chat, identity, operation, parameters and expiry. Reject stale or altered requests.
- Read back the exact membership and verify unrelated privileges remain unchanged. Reject arbitrary groups and identity replacement.
- Warn that revocation does not end existing sessions. No account deletion, suspension or profile edits.

## [T7 — Review uncertain outcomes without replay](https://github.com/SBKubric/watchkeeper/issues/16)

Direct prerequisites: T6.

Connect the attention queue to Core reconciliation in #5.

- Discover interrupted work after restart. Keep changes blocked for each unresolved target.
- Recheck on explicit acknowledgement with a short-lived single-use handle. Reject changed evidence, expired handles and concurrent reuse.
- Never write to the directory during review. A found account after uncertain creation requires investigation. No override or claim of historical success.

## [T8 — Render history from redacted audit events](https://github.com/SBKubric/watchkeeper/issues/17)

Direct prerequisites: T7.

Group existing append-only events by operation; extend coverage without duplicating the source of truth.

- Show newest first, ten per page by default. Filter by identity, action, result, period and module. Open a safe detail view.
- Use pseudonymous identifiers and closed reason codes. Test redaction, ambiguous identity mapping and audit failure.
- Cover lifecycle, settings and disclosure events without fabricated directory actions. Assess the three-year retention target; do not assume capacity.

## [T9 — Deliver important notifications through a durable outbox](https://github.com/SBKubric/watchkeeper/issues/18)

Direct prerequisites: T8.

Complete the delivery worker and incident state machine. Earlier slices must already enqueue important events transactionally.

- Simulate Telegram loss, lost send acknowledgement and worker restart. Retry delivery only, never the directory operation.
- Exercise 30-second probes, three failures, two successes and 30-minute reminders. Group repeats and bypass quiet hours for critical events.
- Verify best-effort behavior during database loss without claiming durability. Do not start a second command consumer.

## [T10 — Verify the phone workflow and recovery boundaries](https://github.com/SBKubric/watchkeeper/issues/19)

Direct prerequisites: T9.

Run cross-slice acceptance and obtain independent review before release.

- Exercise the emulator, isolated PostgreSQL, mTLS writer and disposable directory. Include denial paths, races, restart, restore and rollback.
- With separate permission use a test bot and disposable identity on a phone. Prove recipient-only password setup and MFA, Matrix login and denial of unrelated access.
- Record sanitized evidence and outstanding risks for #2, #3, #4 and #5. Do not infer release readiness from emulator tests.
