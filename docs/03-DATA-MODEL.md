# 03 — Data model

PostgreSQL 14 or newer. Schema changes only by migration (`lume db new`, `up`, `down`), each with its way back. Every table marked **T** has `tenant_id` and a row level security policy, forced on the owner too; `lume db tenants` checks it in the tests.

## Shared (no tenant)

| Table | Holds |
|---|---|
| `tenant` | Name, slug, plan, created. The role of `api` may read it and add to it only |
| `delivery` | Version (`2026.52`), hash, date, the text of its `what-may-break` section |
| `runner_node` | A runner: system, architecture, the deliveries it has installed, last seen |
| `public_case` | Cases any tenant may read: the repro programs of the public gaps, the conformance vectors |

## Per tenant (T)

| Table | Holds |
|---|---|
| `member` | E-mail, Argon2id hash, role (`owner`, `admin`, `member`, `viewer`), TOTP secret, passkeys |
| `api_token` | Hash of the token, scopes, expiry, last use |
| `project` | Name, source (archive or git address and revision), the commands that judge it |
| `corpus_case` | A file tree by its hash, the command, the expectation (kind, code, file, line, text), the project or gap it belongs to |
| `run` | Delivery, target, who asked, state, start, end |
| `case_result` | Run, case, status of the tool, diagnostics (JSON), time in ms, peak memory, where the log is, attempt number |
| `comparison` | Two runs; counts per verdict; where the report is |
| `verdict` | Comparison, case, one of `regressed`, `fixed`, `same-pass`, `same-fail`, `flaky`, `broken-before` |
| `gap` | Number, title, text for the Lume developers (pt-BR), "done when", public or not |
| `gap_state` | Gap, delivery, `open` / `closed` / `reopened`, the comparison that says so |
| `metric` | Delivery, project or case, name (`compile_ms`, `binary_bytes`, `any_public`, ...), value |
| `fuzz_campaign`, `fuzz_crash` | Target function, seed, runs; signature, smallest input, first and last delivery where it reproduced |
| `subscription`, `invoice` | Plan, Stripe ids, period; amounts as `decimal` |
| `audit_event` | Who did what, when, from where. Only ever added to |
| `outbox` | Mail and webhooks to send, so that sending is retried and never lost |

The queue tables are those `std/jobs` makes. Sessions shared between `api` machines use `std/pgshare`.

## Rules

1. A verdict and a gap state are written by `compare` and `gaps` only, from results. There is no route that edits them.
2. `case_result` rows are never changed after they are written; a re-run is a new attempt.
3. Logs and archives are in the object store under `tenant/<id>/...`, named by SHA-256; the database keeps the name.
4. Retention: results for ever (they are the history of the language); logs and binaries for a time set by the plan.
