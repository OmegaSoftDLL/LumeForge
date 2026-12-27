# 02 — Modules

Each module is a folder with its own tests. A module imports only the ones listed in "May use". Module names of the Lume library are without `std/`.

| Module | What it owns | May use | Lume library | Phase |
|---|---|---|---|:-:|
| `core` | Pure rules: plans, roles, expectations, the verdict of a case, the state of a gap, crash signatures. No I/O | — | `decimal`, `datetime`, `regex` | 1 |
| `forgedb` | The data: table files, the tenant handle, indexes in memory, backup and restore. The only module that opens a table | — | `persist`, `table`, `query`, `hash` | 1 |
| `schema` | The numbered changes of the layout, with their way back | `forgedb` | — | 1 |
| `store` | Every read and write the product does, by name (`member_by_email`, `run_add`). Tenant rows only through a tenant handle | `core`, `forgedb`, `schema` | — | 1 |
| `auth` | Sign-up, sign-in, sessions, roles, API tokens | `core`, `store` | `session`, `password`, `jwt`, `totp`; later `webauthn`, `oidc`, `saml` | 1, 8 |
| `api` | Routes, JSON in and out, WebSocket, the OpenAPI file | `core`, `store`, `auth`, `queue` | `httpd`, `json`, `config`, `observe`, `otlp`, `redact` | 1 |
| `pages` | Pages made by the server (sign-in, reports that must open without scripts) | `core` | `html` | 1 |
| `queue` | What a job is; putting, taking, giving back when its time passes | `core`, `store` | `cron` | 2 |
| `corpus` | Receiving a project or a case, unpacking, hashing | `core`, `store`, `blob` | `deflate`, `zstd`, `hash`, `yaml` | 2 |
| `blob` | Logs and archives in an object store | — | `s3` | 2 |
| `runner` | Asking `api` for a job, running a Lume tool confined, sending the answer | `core`, the API only | `confine`, `supervise`, `process`, `par`, `json`, `sh`, `http` | 2 |
| `compare` | Two runs into verdicts; the report | `core`, `store` | `table`, `query`, `csv` | 3 |
| `gaps` | Gaps, their cases, state per delivery, the pt-BR export | `core`, `store`, `compare` | — | 4 |
| `web` | The browser application | the API only, through the typed client | `web` (target `wasm32-web-dom`, `lume serve`) | 5 |
| `play` | The playground: a snippet as a short-lived case | `queue`, `runner` | `httpd` (WebSocket) | 5 |
| `metrics` | Compile time, size, `any` count, API diff | `core`, `store`, `runner` | `table`; commands `exports`, `doc --json`, `diff-semver` | 6 |
| `fuzzing` | Campaigns, crash dedup, re-check | `core`, `queue`, `runner` | command `fuzz` | 7 |
| `vectors` | Wycheproof / ACVP files turned into cases | `corpus` | `json`, `hash`, `lcrypto_tls`, `encoding` | 7 |
| `billing` | Plans, the Stripe webhook, invoices | `core`, `store` | `webhook`, `decimal`, `http` | 8 |
| `notify` | Mail and webhooks out | `core`, `store`, `queue` | `smtp`, `http`, `webhook` | 8 |
| `secrets` | Where keys come from | — | `config`, `vault`, `kms`, `keychain` | 8 |
| `cli` | The `lumeforge` command | the API only | `lume new client` (`apiclient`), `keychain`, `sh` | 9 |
| `mcp` | MCP tools over the API | the API only | command `lume mcp` | 9 |
| `desk` | Desktop client | the API only | `uikit`, `winsys`, `cocoa` | 9 |
| `plugins` | Custom checks of a tenant, as WebAssembly with limits | `runner` | `wasmrun` | 10 |
| `pkgs` | A package registry for Lume | `store`, `blob` | commands `pkg`, `registry` | 10 |

## Rules

1. `core` has no `use` of anything that does I/O. Every function there with a rule in it has `requires`/`ensures` or a `law`, and `lume prove core/...` is part of `lume verify`.
2. `web`, `cli`, `desk` and `mcp` know the server only through the client generated from the OpenAPI file. The file is written once, in `api`.
3. `runner` never imports `forgedb`, `store`, `auth`, `billing` or `secrets`.
4. A module of the library with state `tested` is named as such in the module's own README, with what its row in `lume manual ai` says it was run on. `research` is never used (ADR-004).
5. Done means a test ran and would have failed otherwise.
