# Roadmap

Each phase ends when its "done when" is true: a test ran and would have failed otherwise. Nothing of the plan is optional (ADR-012): the order only says what must exist first. Phases 1 to 7 are what no other service for a language has together.

## Progress

| Phase | State |
|---|---|
| 0. Research, plan, documents | **done** 2026-12-27 |
| 1 to 16 | planned |

## Phases

| # | Phase | Delivers | Done when |
|:-:|---|---|---|
| 0 | Plan | These documents | The owner says "start" |
| 1 | The shell and the data | `forgedb` on `std/persist`, measured; then, from `lume new saas` with its PostgreSQL part replaced: tenants, members, sign-in, roles, projects | `lume verify` passes; the test with two tenants over HTTP shows neither sees the other; a kill in the middle of a change loses nothing acknowledged; a backup restores; the numbers of `03-DATA-MODEL.md` are written down; `core` is proven |
| 2 | Corpus and runner | Upload of a project or case; the queue; a confined runner that executes `check`, `test`, `prove`, `build` with the installed delivery (F1) | LumeScada is uploaded and its run gives the same pass/fail as running the commands by hand; a case that loops for ever is killed; a case that tries the network fails |
| 3 | Comparison | Two deliveries side by side, verdicts, the report (F2) | The three regressions LumeScada reported between 2026.51.34 and 35 come out as `regressed`, from their repro programs, with nobody telling LumeForge |
| 4 | Gaps by impact | Gaps with cases and "done when", state per delivery, the pt-BR export, the order by what each gap blocks, the tie to the request ledger of Lume (F3, F15) | The 51 gaps of LumeScada are imported and the open/closed list for 2026.52 equals the hand-kept one, or each difference is explained; the list is ordered by files blocked |
| 5 | From "it broke" to the cause | Shrinking a failing program to the smallest that still fails; bisection over deliveries, then over commits of Lume (F9) | A regression planted in a 400-line program comes back as at most 15 lines; a known regression is tied to the right delivery, and to the right commit where commits can be built |
| 6 | Evidence that checks itself | Every verdict in a chain of hashes whose head is signed with ML-DSA; `lumeforge verify` checks a report offline; the verdict engine ships with its `.lcert` (F11) | A report with one verdict changed by hand is refused by `lumeforge verify` on a machine that never spoke to the service |
| 7 | Soundness score and true documents | Mutants: correct programs with one error put in; the count the compiler accepts in silence. Every example of the manual, every maturity label and every line of `what-may-break` run as a claim (F10, F13) | A mutant of a kind Lume once accepted (a row of its page of false statements) is flagged on the old delivery and not on the fixed one; a made-up false line of a manual is listed |
| 8 | Browser app, playground, answers | `web` in Lume (wasm), live run log over WebSocket, the playground, and "paste the error, get the gap" (F7, F16) | A snippet typed in the page runs on two deliveries and shows both answers; the message of a known gap finds that gap; a browser test drives both |
| 9 | Numbers and one answer on every target | Compile time, size, `any` count, API diff; the same program native, in WebAssembly and on the `lumb` machine, answers compared (F4, F8, F14) | The `any` count of `std/uikit` is published for two deliveries; a made-up slow-down of 20% is flagged; a planted difference between two targets is found |
| 10 | Fuzz and vectors | Campaigns on the library parsers; Wycheproof and ACVP cases (F5, F6) | A crash planted in a test parser is found, deduplicated, and closed after the fix by a re-run |
| 11 | Money and companies | Plans and limits, Stripe, mail, webhooks out, passkeys, OIDC, SAML, secrets from a vault | A test tenant pays in Stripe test mode and its limit rises; sign-in through an identity provider works both ways |
| 12 | Other clients | `lumeforge` CLI, MCP server, desktop client, all from the generated client | An agent asks through MCP whether a gap is open, and what an error means, and gets what the page shows |
| 13 | The AI-writable score | A fixed set of tasks given to a model with `lume manual ai` only; how many compile and pass at the first try; how often the fix the compiler proposes is right (F12) | Two deliveries get a score from the same tasks and the same model, and running it twice moves the score by less than the stated margin |
| 14 | Tenant zero and the shadow | LumeForge's own code is in the corpus; an instance built with the new delivery answers beside production and the answers are compared (F17) | A delivery that changes one answer of LumeForge is caught by the shadow before it is installed |
| 15 | forgedb for everyone | `forgedb` as a package other Lume projects use; time series on the database of LumeOS when a program can use it (F18) | A second project keeps its data in it; its tests run there |
| 16 | Wider | Tenant plugins in WebAssembly, runners on Windows and ARM64, a package registry, LumeForge running on LumeOS | Set when phase 15 ends |

## Open questions for the owner

| # | Question | What is assumed until answered |
|:-:|---|---|
| Q1 | ~~The name~~ | Answered 2026-12-27: `LumeForge` (ADR-009) |
| Q2 | ~~Git~~ | Answered 2026-12-27: its own public repository (ADR-010) |
| Q3 | Where it runs in production | Developed on Windows and WSL; deployment decided in phase 2 |
| Q4 | Can older deliveries (2026.51.34, 35) be installed side by side with `lume channel add`? Phases 3 and 5 need them | Phase 3 waits for the answer |
| Q5 | ~~May LumeForge use the other Lume projects and the source tree of Lume as corpus?~~ | Answered 2026-12-27: yes, all of them are the owner's |
| Q6 | Internal tool only, or sold to others? Prices? | Built as a real SaaS; first tenants are your projects |
| Q7 | Documents in English as in LumeScada and LumeOS, or Portuguese? | English; the gaps file in pt-BR |
| Q8 | ~~Which PostgreSQL~~ | Answered 2026-12-27: none. The database is Lume (ADR-011) |
| Q9 | Can a runner build Lume from a commit by itself (the compiler builds itself)? Bisection to the commit needs it | Bisection stops at the delivery until it can |
| Q10 | Which model, and whose key, for the AI-writable score? It costs money at every delivery | Decided in phase 13 |
| Q11 | The judges of Lume written in Lean (`--outside`) run on no machine today. May a runner have Lean installed to run them? It is not Lume code, and it only judges | Not run |
