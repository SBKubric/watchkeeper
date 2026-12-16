# Telegram v0.1: design decisions

[Owner workflow](README.md) · [Acceptance checks](acceptance.md)

## TG-01 — Keep the adapter in process

Use typed Go interfaces instead of another network service. The adapter verifies private chat type, sender and chat IDs on every update. Core checks the configured owner and channel and owns authorization, validation, execution, readback and redacted audit. Unknown senders receive no response, including to callbacks. No chat enrollment. A chat PIN is not an independent factor: compromise of the owner session exposes the allowed operations. This is a logical boundary, not process isolation. A separate service would need an authenticated interface.

Keep transport, handlers, menus, dialogs, rendering and locales under `internal/telegram` as needed. Compose them in `cmd/watchkeeper`. Keep identity, notification, health and configuration logic outside presentation. No direct database access or directory administrator credential in the adapter.

## TG-02 — Poll through one minimal client

Use one primary long poller instead of an inbound webhook. Canary only reports contact loss and recovery; it never consumes commands. Use the Go standard library rather than an SDK for `getMe`, `getUpdates`, `sendMessage`, `editMessageText`, `editMessageReplyMarkup`, `answerCallbackQuery` and `deleteMessage`. This limits dependencies but requires transport contract tests and token redaction, including URL errors.

Deduplicate `update_id` and store processing progress through Core in PostgreSQL. A received update is not a completed operation. Prove the checkpoint boundary by interrupting processing before and after commit. Use opaque confirmation references, atomic claims and stable writer request IDs. Do not claim exactly-once behavior across independent systems.

## TG-03 — One approval, two verified effects

Prefer one explicit approval over two prompts for onboarding. Bind owner, channel, target, validated parameters, both actions, generation and expiry. Preserve each step’s outcome. Prove crash safety between steps before enabling this workflow. Standalone changes need fresh approval. Repeated taps or stale buttons cannot authorize a second write.

## TG-04 — Invalidate rather than resume

Start one active Core with previous workers stopped. Before accepting commands, invalidate all pending approvals and outstanding review handles even within the same generation. Quarantine interrupted execution. This does not replace rotating the external authorization generation after a database restore. For rollback, pause dispatch, retain audit and writer evidence and reconcile against the live directory. Never restore membership from stale application data.

Read startup parameters, owner IDs and timeouts from configuration or environment. Obtain the bot token and audit keys from the secret provider. Keep the generation outside database backups. Refuse command processing on unsafe configuration.

## TG-05 — One audit trail and a durable outbox

Build history from append-only PostgreSQL events rather than another history store. Include proposals, confirmations, cancellations, expiry, creation, grants, revocations, refusals, failures, verification, reconciliation, email disclosure, settings and lifecycle events. Record time, pseudonymous actor, channel and target, action, outcome and bounded reason code. Exclude email, secrets, message text, ordinary navigation, list views and stranger traffic. Validate retention capacity before committing to three years.

Commit important notification jobs with the result and audit event. Retry delivery, never the action. Lost delivery acknowledgements may cause duplicate messages. API acceptance is not proof of receipt. During database failure emergency reporting is best effort only. Verify recovery without flooding the owner with obsolete alerts.
