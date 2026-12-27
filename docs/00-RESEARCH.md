# 00 — Research

Done on 2026-12-27. Three sources: the web, the installed Lume, and the sibling Lume projects.

## 1. The installed Lume

`lume 1.3.0 (edition 2026)`, delivery `2026.52 (2187f5d9)`. Read: `lume help --all`, `lume manual --pt`, `lume manual ai`, `lume targets`, `docs/what-may-break.md`, `skills/lume/SKILL.md`, and the project `lume new saas` writes.

What matters for a SaaS:

- **A SaaS template exists** (`lume new saas DIR`, maturity `tested`): sign-up, sign-in, panel, JSON API, Argon2id passwords, `lume package docker`. It keeps its data in PostgreSQL. LumeForge starts from it and replaces that part (ADR-003, ADR-011).
- **Lume keeps data without a server:** `std/persist` (`tested`): tables in a file, typed columns, a key, changes whole or not at all, a lock between programs, a hash on each record, compaction and repair; `std/kv` (`stable`): keys and values; `std/table` and `std/query`: filters, groups and sums over rows in memory. `lume manual ai for database` lists only the PostgreSQL tools, so these are easy to miss.
- **Maturity is written beside each thing:** `stable`, `tested`, `research`. `lume build --profile release` refuses `research` modules with [E0221]. LumeForge uses `stable` and `tested` only (ADR-004).
- **The library covers the whole SaaS shell:** `httpd` (HTTP/2, HTTP/3, WebSocket, TLS), `persist`, `table`, `query`, `cron`, `session`, `oidc`, `saml`, `webauthn`, `jwt`, `totp`, `password`, `config`, `vault`, `observe`, `otlp`, `redact`, `webhook` (Stripe, GitHub), `smtp`, `s3`, `decimal`, `html`, `web` (browser, `wasm32-web-dom`), `wasmrun`, `confine`, `supervise`, `cells`, `ocimage`.
- **The tools a language lab needs are commands already:** `check --json`, `test --coverage`, `prove`, `certify`, `build --cert`, `verify-binary`, `fuzz`, `exports`, `doc --json`, `diff-semver`, `channel` (versions side by side), `.lume-version` (a file that picks the delivery), `mcp`, `new client` (typed client from OpenAPI).
- **`lume channel list` answers "no versions in /c/Lume/versions".** Comparing two deliveries needs the older ones installed with `lume channel add`. This is open question Q4.
- **38 targets**; the ones a service needs are `shipped`: `x86_64-linux-elf`, `aarch64-linux-elf`, `x86_64-windows-pe`, `wasm32-web-dom`, `wasm32-wasi`.

## 2. The sibling projects

| Project | `.src` files | What it tells us |
|---|---:|---|
| LumeScada | 490 | Uses PostgreSQL, with the client written in Lume. 51 gaps written for the Lume developers, each with a repro program, and the five design debts D1–D5. Its rules (Lume only, never work around a gap, state the real level) are taken over here. |
| [LumeClaw](https://github.com/OmegaSoftDLL/LumeClaw) | 187 | A personal AI system, 100% Lume, with `.lcert` certificates and post-quantum crypto. |
| LumeOS | 124 | An operating system in Lume; boots in QEMU. Exercises the freestanding targets. It is building its own database in Lume (samples in order on the disk, in the kernel today). |

File counts are ours (excluding `referencia/` and `build/`). The source tree of Lume itself was not read for this research; the owner has since said it may be used as corpus. [LumeDesk](https://github.com/OmegaSoftDLL/LumeDesk) (remote access, mesh VPN and RMM, 100% Lume) is a fourth corpus; its files were not counted.

Together they are about 800 real Lume files that no automatic service compiles when a new delivery comes. That is the corpus.

## 3. The web: how mature languages get this evidence

| Service | What it does | What LumeForge takes |
|---|---|---|
| [Rust Crater](https://github.com/rust-lang/crater) ([guide](https://rustc-dev-guide.rust-lang.org/tests/crater.html)) | Builds and tests every crate with two compiler versions; a regression is "passes with *start*, fails with *end*". No network, pinned dependencies. Known limits: flaky tests, crates that never built. | The core idea (F2): two deliveries, one corpus, a diff. And its lessons: classify `flaky` and `broken-before` apart from `regressed`. |
| [rustc-perf](https://rustc-dev-guide.rust-lang.org/tests/perf.html) ([benchmark suite](https://kobzol.github.io/rust/rustc/2023/08/18/rustc-benchmark-suite.html)) | A *collector* runs benchmarks per compiler build; a *site* shows them over time and comments on regressions. Measures compile time and the speed of compiled programs. | The split collector/site (runner/api) and F4: numbers per delivery. |
| [ClusterFuzz / OSS-Fuzz](https://google.github.io/clusterfuzz) ([fixing a bug](https://google.github.io/clusterfuzz/using-clusterfuzz/workflows/fixing-a-bug)) | Continuous fuzzing; crashes deduplicated by a signature of the stack; test cases re-run daily and the bug is closed when it stops reproducing. | F3 and F5: a gap or a crash is closed by a re-run, never by hand. |
| [Elm package semver](https://discourse.elm-lang.org/t/semver-enforcement/9263) | The tool compares the public API of two versions and says the bump. Covers "will not compile", not "behaves differently". | F8: `lume diff-semver` and `lume exports` between two deliveries of the library, checked against `what-may-break.md`. |
| [Wasp: "a new language for web dev was a mistake"](https://wasp.sh/blog/2026/05/13/new-language-for-web-dev-was-a-mistake) | A team dropped its own web language: developers would not adopt it. | A warning about the market: LumeForge's first customers are the Lume projects themselves, not strangers (see `01-PRODUCT.md`). |

The searches found no open-source project that joins registry, playground, docs and benchmarks in one service, and nothing on a packages site written in a young language by its own team. Those two points are not confirmed either way.

## 3.1 What Lume already keeps about itself

The public repository of Lume has a request ledger (`docs/47-request-ledger.md`) and a page of every false statement its tools accepted (`docs/62-trust-and-false-statements.md`). That page lists rows with **no test** and calls them a debt, tests that no battery runs, and judges that run by hand on no machine. LumeForge is where those run on every delivery: F10 and F13 come from this page, and F15 ties gaps to ledger rows. The ledger itself was not read yet.

## 4. Options weighed

| Option | For Lume | Verdict |
|---|---|---|
| A generic business SaaS (CRM, notes, billing) | Exercises the SaaS shell, but teaches the language nothing it does not learn from the template | No |
| Package registry + docs hosting | Useful later, but there are no third-party packages yet; `lume pkg` and `lume registry` are `tested` and young | Later, inside LumeForge (phase 9) |
| Playground alone | Small; exercises `web` and `confine` only | A feature (F7), not the product |
| **Regression lab for the language** (crater + gap tracker + metrics + fuzz) | Answers D3, D4, D5 directly, has a corpus and customers on day one, and needs the whole SaaS shell | **Chosen** (ADR-001) |
