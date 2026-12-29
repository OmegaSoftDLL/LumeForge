# 03 — Data model

The data is kept by `forgedb`, a module of LumeForge written in Lume on `std/persist` (ADR-011). There is no database server. A table is a file; a change to it happens whole or not at all, and is on the disk before it is acknowledged.

## Layout on the disk

```
data/
  schema.tbl                 the version of the layout, and each change applied
  shared/                    tables without a tenant
  tenant/<number>/           everything of one tenant, and nothing of another
    run/<number>/            the large tables, one folder per run
```

A tenant's number is made by the server. Nothing a person types becomes part of a path.

## Shared (no tenant)

| Table | Holds |
|---|---|
| `tenant` | Name, slug, plan, created |
| `delivery` | Version (`2026.52`), hash, date, the text of its `what-may-break` section |
| `runner_node` | A runner: system, architecture, the deliveries it has installed, last seen, the hash of its key |
| `job` | The queue: what to run, for which tenant and run, state, who took it, until when |
| `session` | Signed-in sessions |
| `public_case` | Cases any tenant may read: the repro programs of the public gaps, the conformance vectors, the claims of the documents |
| `error_signature` | The shape of an error message and the gap it belongs to |

## Per tenant

| Table | Holds |
|---|---|
| `member` | E-mail, Argon2id hash, role (`owner`, `admin`, `member`, `viewer`) |
| `factor` | The TOTP key of a member in base32, `asked` or `on`, and the step of the last code taken |
| `api_token` | Hash of the token, scopes, expiry, last use |
| `project` | Name, source (archive or git address and revision), the commands that judge it |
| `corpus_case` | A file tree by its hash, the command, the expectation (kind, code, file, line, text), the project or gap it belongs to |
| `run` | Delivery, target, who asked, state, start, end |
| `run/<n>/case_result` | Case, status of the tool, diagnostics (JSON), time in ms, peak memory, where the log is, attempt number |
| `comparison` | Two runs; counts per verdict; where the report is |
| `run/<n>/verdict` | Comparison, case, one of `regressed`, `fixed`, `same-pass`, `same-fail`, `flaky`, `broken-before` |
| `gap` | Number, title, text for the Lume developers (pt-BR), "done when", public or not |
| `gap_state` | Gap, delivery, `open` / `closed` / `reopened`, the comparison that says so |
| `metric` | Delivery, project or case, name (`compile_ms`, `binary_bytes`, `any_public`, ...), value |
| `cause` | A regressed case: the smallest program that still fails, the delivery and the commit where it began |
| `evidence_block` | A link of the chain: the hash of the one before, the verdicts it covers, and for the head its signature |
| `mutant`, `soundness` | The program, the error put in, what the compiler said; the count per delivery and kind of error |
| `play` | The run of a playground and its case. The case and the run are of project 0; plays are counted apart from the cases of the plan, ten for each |
| `library`, `number` | Shared: the functions each module of a delivery offers, with the notes of the delivery under `*`; the numbers measured on a system |
| `crash` | A failure `lume fuzz` found, once for each function and reason, and the case that runs its input again |
| `claim` | A sentence of a document of Lume, the case that tests it, true or false per delivery |
| `target_answer` | Case, target, the answer; the pairs that differ |
| `ai_task`, `ai_attempt` | The task and its tests; model, delivery, the program it wrote, compiled or not, passed or not |
| `shadow_diff` | A request answered differently by the shadow instance |
| `fuzz_campaign`, `fuzz_crash` | Target function, seed, runs; signature, smallest input, first and last delivery where it reproduced |
| `subscription` | Shared: the id of a subscription at Stripe, the team, the plan it gives now, when Stripe said so. The amounts stay at Stripe |
| `passkey` | Shared: the id of a key, its team and member, the public half, the count of its uses, the name |
| `challenge` | Shared: the hash of a question a device is to sign, until when; taken once |
| `package` | Shared: a version of a package, its team, the key that signed it, the blob of its archive and its entry in the index |
| `shrink`, `shrink_tree` | Of the team: a request for a smaller program of a case, its answer and lines before and after; the tree of the files that stay |
| `provider` | Of the team: the metadata of its identity provider (SAML) and the attribute with the address |
| `reset` | Shared: who forgot a password; `asked` or `sent`, the hash of the code, until when it is good, the tries |
| `audit_event` | Who did what, when, from where. Only ever added to |
| `hook_out` | Shared: the webhooks to send, so that sending is retried and never lost (the mails are in `reset`) |

## Rules

1. Only `forgedb` opens a table file. Tenant tables are reached through a tenant handle (see `ARCHITECTURE.md`).
2. The layout changes only by a numbered change in `schema`, with its way back; `api` refuses to start on a layout newer than it knows.
3. A verdict and a gap state are written by `compare` and `gaps` only, from results. There is no route that edits them.
4. `case_result` rows are never changed after they are written; a re-run is a new attempt.
5. A change that touches two tables (a job taken and a run updated) is ordered so that stopping in the middle leaves something a restart repairs, and a test stops it there.
6. Backup is a copy of `data/` taken under the locks; a test restores one and compares.
7. Logs and archives are files named by their SHA-256 under the tenant's folder, or objects in a store reached by `std/s3`.
8. Retention: results for ever (they are the history of the language); logs and binaries for a time set by the plan.

## Measured in phase 1

`std/persist` is `tested`, not `stable`. Measured with `study/p1.src` and `study/p2.src` (Windows, delivery 2026.52, rows of three columns), and held by the tests of `forgedb`:

| Question | Answer |
|---|---|
| How many rows before opening a table takes more than 100 ms | about 7,000 (1,000 rows 25 ms, 10,000 rows 136 ms, 100,000 rows 1,057 ms) |
| One row by its key, table open | about 25 µs |
| Several programs writing at once | exact (4 programs, 300 changes each: 1200), about 31 ms a change |
| A program killed while it writes | nothing acknowledged is lost, and the table opens (`test_a_kill_loses_nothing_acknowledged`) |
| A backup | restores (`test_a_backup_restores`); each table is copied under its own lock, so two tables of a backup may be of two moments |

What follows for the layout: a table that a request opens stays under a few thousand rows, which is why the large ones are one folder per run. The cost of a change and of opening are in [issue #9](https://github.com/OmegaSoftDLL/LumeForge/issues/9).