# 02 — Modules

Each module is a folder with its own tests. A module imports only the ones listed in "May use". Module names of the Lume library are without `std/`.

| Module | What it owns | May use | Lume library | Phase |
|---|---|---|---|:-:|
| `core` | Pure rules: plans, roles, expectations, the verdict of a case, the state of a gap, crash signatures. No I/O | — | `decimal`, `datetime`, `regex` | 1 |
| `forgedb` | The data: table files, the tenant handle, indexes in memory, backup and restore. The only module that opens a table | — | `persist`, `table`, `query`, `hash` | 1 |
| `schema` | The numbered changes of the layout, with their way back | `forgedb` | — | 1 |
| `store` | Every read and write the product does, by name (`member_by_email`, `run_add`). Tenant rows only through a tenant handle | `core`, `forgedb`, `schema` | — | 1 |
| `auth` | Sign-up, sign-in, sessions, roles, API tokens | `core`, `store` | `session`, `password`, `jwt`, `totp`; later `webauthn`, `oidc`, `saml` | 1, 11 |
| `api` | Routes, JSON in and out, WebSocket, the OpenAPI file | `core`, `store`, `auth`, `queue` | `httpd`, `json`, `config`, `observe`, `otlp`, `redact` | 1 |
| `pages` | Pages made by the server (sign-in, reports that must open without scripts) | `core`; `store` and `gaps` for the types of what a page shows | `html` | 1 |
| `queue` | What a job is; putting, taking, giving back when its time passes | `core`, `store` | `cron` | 2 |
| `corpus` | Receiving a project or a case, unpacking, hashing. Files are kept by `forgedb` (by hash, in the tenant's folder) until `blob` exists | `core`, `store`, `forgedb` | `deflate`, `zstd`, `hash`, `yaml` | 2 |
| `blob` | Logs and archives in an object store | — | `s3` | 2 |
| `runner` | Asking `api` for a job, running a Lume tool confined, sending the answer | `core`, the API only | `confine`, `supervise`, `process`, `par`, `json`, `sh`, `http` | 2 |
| `compare` | Two runs into verdicts; the report | `core`, `store` | `table`, `query`, `csv` | 3 |
| `gaps` | Gaps, their cases, state per delivery, the pt-BR export | `core`, `store`, `compare` | — | 4 |
| `reduce` | Shrinking a failing program while it still fails the same way | `core`, `queue` | `regex`; commands `fmt`, `check --json` | 5 |
| `bisect` | Finding the delivery, then the commit, where a verdict changed | `core`, `queue`, `store` | `sh`; command `channel` | 5 |
| `evidence` | The chain of hashes over verdicts, the signed head, the offline check | `core`, `store` | `hash`, the ML-DSA signatures of the library | 6 |
| `mutate` | Making mutants of correct programs; the soundness score | `core`, `queue`, `corpus` | `regex`; commands `expand`, `query` | 7 |
| `claims` | Turning what a document of Lume says (examples, `lume explain CODE`, the list of modules) into cases, and telling which are false | `corpus` | `json`; commands `manual --json`, `help --json`, `explain` | 7 |
| `hooks` | Telling a team, at an https address of its own, that a run ended or two runs were compared: signed, sent by another program, tried again later | `core`, `store` | `http` (policy `"https+public"`), `hash` (`hmac_sha256`), `session`, `json` | 11 |
| `answers` | From an error message to its gap | `core`, `store`, `gaps` | `regex`, `table` | 8 |
| `targets` | A case run as a native program and as a WebAssembly module, answers compared (command `same`) | `runner/given` | `confine`, `wasmrun`; `build --target wasm32-wasi` | 9 |
| `aiscore` | The tasks, the calls to a model, the score; a program by itself (`forgescore`) | `runner/given` | `confine`, `http`, `json`; command `manual ai` | 13 |
| `shadow` | The same questions to two instances, answers compared (`forge shadow`) | the API only | `http`, `json` | 14 |
| `web` | The playground as an application of the page | the API only (by hand: issue 52) | `web`, `json` (target `wasm32-web-dom`) | 8 |
| `play` | The playground: a program as a case of no project, kept as a case of one when asked | `store`, `corpus`, `queue` | `httpd` (WebSocket for the live run) | 8 |
| `metrics` | What the library of a delivery offers, what changed from one to the next, and times and sizes of fixed programs | `forgedb`, `store`, `runner/given` | `confine`, `text`; command `exports` | 9 |
| `fuzzing` | What a campaign found, kept once for each kind of failure; the campaign on the readers of the library | `core`, `store`, `corpus` | command `fuzz` | 10 |
| `vectors` | A program that runs Wycheproof files (ACVP: planned) | nothing of LumeForge | `json`, `lcrypto_tls`, `encoding` | 10 |
| `billing` | The plan a team pays for, by the signed messages of Stripe; payment and invoices are pages of Stripe | `store` | `webhook`, `json` | 11 |
| `notify` | The mail of a forgotten password | `store`, `hooks` | `smtp`, `session`, `hash` | 11 |
| `sso` | A member signs in at the identity provider of the server | `store`, `auth` | `oidc`, `saml` | 11 |
| `passkeys` | Passkeys of a member; the page is `web/key.src` | `store`, `auth` | `webauthn`, `ctap` (CBOR) | 11 |
| (in `api/main`) | Where keys come from: the environment, then a vault | — | `config`, `vault` | 11 |
| `cli` | The `lumeforge` command | the API only | `lume new client` (`apiclient`), `keychain`, `sh` | 12 |
| `mcp` | MCP tools over the API | the API only | command `lume mcp` | 12 |
| `desk` | Desktop client | the API only | `uikit`, `winsys`, `cocoa` | 12 |
| `plugins` | The check a team writes itself, as WebAssembly with limits | nothing of LumeForge | `wasmrun` | 16 |
| `pkgs` | A package registry for Lume | `store`, `forgedb` | `lpkgreg`, `lpkg` (part of the toolchain: the rules of the format are its own); command `pkg` | 16 |

## Rules

1. `core` has no `use` of anything that does I/O. Every function there with a rule in it has `requires`/`ensures` or a `law`, and `lume prove core/...` is part of `lume verify`.
2. `web`, `cli`, `desk` and `mcp` know the server only through the client generated from the OpenAPI file. The file is written once, in `api`.
3. `runner` never imports `forgedb`, `store`, `auth`, `billing` or `secrets`.
4. A module of the library with state `tested` is named as such in the module's own README, with what its row in `lume manual ai` says it was run on. `research` is never used (ADR-004).
5. Done means a test ran and would have failed otherwise.
