# 05 — Lume coverage

"Exercise Lume at its maximum capacity" is measured here. Each row is a part of Lume, the module of LumeForge that uses it for a real need, and its state: `planned`, `used` (a LumeForge test depends on it) or `gap N` (it failed; see `04-LUME-GAPS.pt-BR.md`). Today everything is `planned`.

A part of Lume enters this table only when the product needs it. Using a feature just to tick a row is not allowed: it would test nothing real.

## Language

| Part | Where |
|---|---|
| Records, enums, `match`, patterns with guards and ranges | `core` (verdicts, expectations) |
| `requires` / `ensures` / `law`, `lume prove`, `lume certify`, `build --cert`, `verify-binary` | `core` (verdict rule, plan limits, gap state machine) |
| Generics with bounds, traits, `dyn` | `runner` (one trait per Lume tool), `blob` (store behind a trait) |
| `@derive(Serde, Eq, Ord, Hash, Show)` | Every type that crosses the API |
| Errors `T ! E` and `?` | Everywhere; LumeScada found compile-time trouble here (its items 23, 30) |
| Ownership, `using`, `rc` / `arc`, `cell` | `store` (connections), `runner` (child processes, scratch folders) |
| Tasks, `scope` / `spawn`, channels, `mutex`, `atomic` | `runner` (jobs in parallel), `api` (WebSocket fan-out) |
| Effects (`/ pure`), capabilities in `lume.toml` | `core` is pure; `runner` is the only module with process capability |
| Macros, `comptime`, compile-time regex `re"..."` | `api` (route table), `core` (parsing error codes) |
| Units of measure `f64[u]` | `metrics` (ms, bytes: never added by mistake) |
| `decimal` | `billing` |
| `std/rules` (Datalog-like rules) | `gaps` (which gaps a case touches), `auth` (permissions) |
| `std/sh` pipelines | `cli`, `runner` |

## Library and platforms

| Part | Where |
|---|---|
| `httpd`: HTTP/1.1, HTTP/2, HTTP/3, TLS, WebSocket, uploads, metrics | `api`, `play` |
| `persist` (tables in files), `table`, `query`, `kv`, `cron` | `forgedb`, `store`, `queue` |
| `session`, `password`, `totp`, `jwt`, `webauthn`, `oidc`, `saml` | `auth` |
| `web` in the browser, `wasm32-web-dom`, `lume serve` | `web` |
| `html` | `pages` |
| `confine`, `supervise`, `process`, `par` | `runner` |
| `s3`, `zstd`, `deflate`, `hash` | `blob`, `corpus` |
| `webhook`, `smtp`, `http`, `tls` | `billing`, `notify` |
| `config`, `vault`, `kms`, `keychain`, `redact` | `secrets`, `api` |
| `observe`, `otlp` | `api`, `runner` |
| `wasmrun` | `plugins` |
| `uikit`, `winsys`, `cocoa` | `desk` |
| `json`, `yaml`, `csv`, `xml`, `table`, `query` | `api`, `corpus`, `compare` |
| Post-quantum signatures (ML-DSA), chains of hashes | `evidence`: every report |
| `wasmrun`, the `lumb` machine, `build --target` | `targets` |
| `http` read as it comes, `sse` | `aiscore` |

## Tools

| Command | Where |
|---|---|
| `check --json`, `test --coverage`, `prove`, `certify`, `fuzz`, `build`, `verify` | They are what `runner` runs, and what our own CI runs on LumeForge |
| `fmt`, `lsp`, `debug`, `query` | Daily work on LumeForge |
| `new saas`, `new client` | The start of `api`; the client of `web`, `cli`, `desk`, `mcp` |
| `exports`, `doc --json`, `diff-semver` | `metrics` |
| `manual --json`, `help --json`, `explain`, `expand`, `query` | `claims`, `mutate` |
| `build --cert`, `verify-binary`, `certify` | The verdict engine and `evidence`, checked by `lumeforge verify` |
| `channel`, `.lume-version` | `runner` |
| `package docker`, `build --target` (Linux x86-64 and ARM64, Windows, wasm) | Deployment |
| `mcp` | `mcp` |
| `pkg`, `registry` | `pkgs` |
| `audit unsafe` | Our CI: the answer must be "none" |

## Left out on purpose

- Every `research` command and module (`sentience`, the `lume_*` engines, `lconcurrency`, `ai_runtime`, `capsule`): the release build refuses them.
- The clients of database servers (`pgsql`, `pgschema`, `pgtenant`, `jobs`, `pgshare`, `mysql`, `redis`) and `lume db`: the data is kept in Lume (ADR-011). LumeScada exercises the PostgreSQL client.
- Modules that run foreign code (`cpython`, `jvm`, `clr`, `napi`, `cabi`, `lchameleon`, `sqlite`, `duckdb`, `opus`): they would break "Lume only".
- Kernel, FPGA, GPU, quantum and embedded targets: a SaaS has no need of them. LumeOS covers the kernel side. LumeForge does *run* cases for those targets when a tenant's corpus has them.
