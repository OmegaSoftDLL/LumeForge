# Roadmap

Each phase ends when its "done when" is true: a test ran and would have failed otherwise. Phases 1 to 4 are the smallest product that already helps Lume; the rest widens what is exercised.

## Progress

| Phase | State |
|---|---|
| 0. Research, plan, documents | **done** 2026-12-27 |
| 1 to 10 | planned |

## Phases

| # | Phase | Delivers | Done when |
|:-:|---|---|---|
| 0 | Plan | These documents | The owner answers the open questions below |
| 1 | The shell and the data | `forgedb` on `std/persist`, measured; then, from `lume new saas` with its PostgreSQL part replaced: tenants, members, sign-in, roles, projects. Modules `core`, `forgedb`, `schema`, `store`, `auth`, `api`, `pages` | `lume verify` passes; the test with two tenants over HTTP shows neither sees the other; a kill in the middle of a change loses nothing acknowledged; a backup restores; the numbers of `03-DATA-MODEL.md` are written down; `core` is proven |
| 2 | Corpus and runner | Upload of a project or case; jobs; a confined runner that executes `check`, `test`, `prove`, `build` with the installed delivery | LumeScada is uploaded and its run gives the same pass/fail as running the commands by hand; a case that loops for ever is killed; a case that tries the network fails |
| 3 | Comparison | Two deliveries side by side, verdicts, the report | The three regressions LumeScada reported between 2026.51.34 and 35 come out as `regressed`, from their repro programs, with nobody telling LumeForge |
| 4 | Gap tracker | Gaps with cases and "done when"; state per delivery; pt-BR export | The 51 gaps of LumeScada are imported and LumeForge's open/closed list for 2026.52 equals the hand-kept one, or each difference is explained |
| 5 | Browser app and playground | `web` in Lume (wasm), live run log over WebSocket, the playground | A snippet typed in the page runs on two deliveries and shows both answers; a browser test drives it |
| 6 | Numbers | Compile time, size, `any` count, API diff per delivery | The `any` count of `std/uikit` is published for two deliveries; a made-up slow-down of 20% is flagged |
| 7 | Fuzz and vectors | Campaigns on the library parsers; Wycheproof cases | A crash planted in a test parser is found, deduplicated, and closed after the fix by a re-run |
| 8 | Money and companies | Plans and limits, Stripe, mail, webhooks out, passkeys, OIDC, SAML, secrets from a vault | A test tenant pays in Stripe test mode and its limit rises; sign-in through a Keycloak works both ways |
| 9 | Other clients | `lumeforge` CLI, MCP server, desktop client, all from the generated client | An agent asks through MCP whether a gap is open and gets what the page shows |
| 10 | Wider | Tenant plugins in WebAssembly, runners on Windows and ARM64, a package registry, signed reports | Set when phase 9 ends |

## Open questions for the owner

| # | Question | What is assumed until answered |
|:-:|---|---|
| Q1 | ~~The name~~ | Answered 2026-12-27: `LumeForge` (ADR-009) |
| Q2 | ~~Git~~ | Answered 2026-12-27: its own public repository (ADR-010) |
| Q3 | Where it runs in production | Developed on Windows and WSL; deployment decided in phase 2 |
| Q4 | Can older deliveries (2026.51.34, 35) be installed side by side with `lume channel add`? Phase 3 needs at least two | Phase 3 waits for the answer |
| Q5 | ~~May LumeForge use the other Lume projects and the source tree of Lume as corpus?~~ | Answered 2026-12-27: yes, all of them are the owner's |
| Q6 | Internal tool only, or sold to others? Prices? | Built as a real SaaS; first tenants are your projects |
| Q7 | Documents in English as in LumeScada and LumeOS, or Portuguese? | English; the gaps file in pt-BR |
| Q8 | ~~Which PostgreSQL~~ | Answered 2026-12-27: none. The database is Lume (ADR-011) |
