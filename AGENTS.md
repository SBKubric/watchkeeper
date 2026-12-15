# Working on Watchkeeper

Start with the [release map](docs/map.md), [architecture](docs/adr.md) and [open decisions](docs/questions.md). These describe intent, not shipped features. This repository is public. Use only synthetic examples and reserved domains. Never include a real directory record, host, tenant, credential, reset URL, code, session, raw trace or private tracker reference in a patch, fixture or issue.

## Scope and evidence

- Work on one approved issue and one vertical slice at a time. Research is not authorization to implement. Cite versioned primary evidence, name the alternative rejected and give a reproducible check. Label untested assumptions explicitly.
- Read existing code, tests and manifests first. Use a failing test before implementing behavior; verify both the requested outcome and the denial path. Run checks actually defined by the project. Until a build exists, validate Markdown links and stated invariants; do not invent commands or CI results.
- Use disposable identities and isolated dependencies, never production or a live mailbox. Do not access credentials, deploy, publish, merge, close issues or push without explicit authorization. Report the exact checks run, unresolved risks and rollback implications. Require independent review before acceptance.

## Design boundaries

- A built-in module exposes a typed command group. Keep policy, validation, execution, readback and redacted audit in Core. Each client owns its presentation. Neither a chat callback nor a model output is authorization.
- Map one owner to preconfigured identities. Ignore unknown chat senders. Bind confirmations to the exact intention and expire them. Do not replay old commands after restart or restore. If a change cannot be authorized and audited, refuse it.
- Directory membership, sign-in eligibility, Matrix sessions and room membership are distinct. Verify only the effect requested. Never use account deletion as suspension. Enrollment messages go from the identity provider to the recipient, not through Watchkeeper.
- Only the primary Telegram client polls. Canary reports contact loss and recovery; it cannot take over commands. Unknown measurements are not zero or healthy. Agents initiate authenticated connections and never expose a general shell.
- Keep provider-specific setup outside the product. A new dependency, expanded privileges or changed trust boundary requires an explicit design decision before implementation.
