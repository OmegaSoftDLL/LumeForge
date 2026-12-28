# Roadmap

Each phase ends when its "done when" is true: a test ran and would have failed otherwise. Nothing of the plan is optional (ADR-012): the order only says what must exist first. Phases 1 to 7 are what no other service for a language has together.

## Progress

| Phase | State |
|---|---|
| 0. Research, plan, documents | **done** 2026-12-27 |
| 1. The shell and the data | **done** 2026-12-27: `lume verify` passes on the nine files, on Windows and Linux; 13 tests, 6 proofs. Not in it yet: API tokens, a second factor, removing a member (phase 11 and 12) |
| 2. Corpus and runner | **in part** 2026-12-27: a case (one file by a form, or a whole project as a tar archive, plain or in gzip, read by a tar reader written here in Lume) kept by the hash of its files, a run, and the queue of jobs, with their routes; `lume verify` passes on the twelve files. Archives of the tar of Windows, of Linux and of `git archive` give the same tree. Blocked: the confined runner ([issue #1](https://github.com/OmegaSoftDLL/LumeForge/issues/1)), so no job is executed yet. |
| 3. Comparison | **in part** 2026-12-27: the verdict rule proven in `core` (two contracts, five laws), results by attempt, the comparison of two runs and its report, and the side of the server a runner speaks to (take a job, read its files, give the answer); held by a test where the test plays the runner. Not done: the "done when" of the phase (the three regressions of LumeScada found by nobody telling) needs real runs, so it waits for the runner ([issue #1](https://github.com/OmegaSoftDLL/LumeForge/issues/1)) |
| 4. Gaps | **in part** 2026-12-27: gaps with their cases and "done when", the state per delivery written from results when a runner answers (`core_gap_state`, contract and one law proven), the order by cases held back, the pt-BR export, over HTTP. The table of 51 items LumeScada keeps by hand was imported whole by the built server (51 added, none skipped); the situation written by hand stays in the text, since a state comes from results only, and no item has a case yet. The pages of projects, runs, comparisons and gaps are there. Not done: cases for the imported gaps (they need real runs, issue #1) and the tie to the request ledger; two laws of the state wait for [issue #16](https://github.com/OmegaSoftDLL/LumeForge/issues/16) |
| 5 | planned (it needs real runs: [issue #1](https://github.com/OmegaSoftDLL/LumeForge/issues/1)) |
| 6. Evidence | **in part** 2026-12-27: the verdicts of a comparison in a chain of hashes, the head signed with ML-DSA-65 (`evidence`); the server gives the report and its public key; `lumeforge verify REPORT KEY` checks it with no service at hand and ends with status 1 when it is refused. Done by hand with the built server: a report with one verdict changed is refused. Issue #12 was closed by delivery 2026.52.3: `lume build --cert api/main.src` now proves every contract and law of LumeForge. Not done: a whole `.lcert` of the server, refused for two laws of `std/deflate` ([issue #17](https://github.com/OmegaSoftDLL/LumeForge/issues/17)); a second machine was not used, the check ran with the server stopped |
| 7 | planned |
| 8. Browser app, playground, answers | **in part** 2026-12-27: "paste the error, get the gap" (`answers`): a gap has signatures (the code of the error and a piece of its text), and a message finds its gaps by the API, by `forge explain` and by the MCP tool `explain_error`. A signature is not a regular expression yet ([issue #19](https://github.com/OmegaSoftDLL/LumeForge/issues/19)). Not done: `web` in wasm, the live log, the playground (they need real runs) |
| 9 to 11 | planned |
| 12. Other clients | **in part** 2026-12-27: API tokens, and the program `forge` (`cli`): a command line that speaks to the API with a token, held by the HTTP test. The MCP server is there in both transports: `POST /mcp` on the service and `forge mcp` on the standard input and output (tools `list_gaps`, `gap_state`), done by hand with the built programs. Not done: the desktop client, and making the client from an OpenAPI description |
| 13 to 16 | planned |

## Phases

| # | Phase | Delivers | Done when |
|:-:|---|---|---|
| 0 | Plan | These documents | The owner says "start" |
| 1 | The shell and the data | `forgedb` on `std/persist`, measured; then, from `lume new saas` with its PostgreSQL part replaced: tenants, members, sign-in, roles, projects | `lume verify` passes; the test with two tenants over HTTP shows neither sees the other; a kill in the middle of a change loses nothing acknowledged; a backup restores; the numbers of `03-DATA-MODEL.md` are written down; `core` is proven |
| 2 | Corpus and runner | Upload of a project or case; the queue; a confined runner (**blocked by [issue #1](https://github.com/OmegaSoftDLL/LumeForge/issues/1)**: `lume` does not run inside `std/confine`, and a problem of the language is not worked around) that executes `check`, `test`, `prove`, `build` with the installed delivery (F1) | LumeScada is uploaded and its run gives the same pass/fail as running the commands by hand; a case that loops for ever is killed; a case that tries the network fails |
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
| Q4 | ~~Versions side by side~~ | Answered by a run, 2026-12-27: `lume channel add` keeps the installed delivery as a version, and an older public release runs from its own folder (1.0.0 to 1.3.0 are published). The deliveries between releases (2026.51.34, 35) are compared only if their folders were kept |
| Q5 | ~~May LumeForge use the other Lume projects and the source tree of Lume as corpus?~~ | Answered 2026-12-27: yes, all of them are the owner's |
| Q6 | Internal tool only, or sold to others? Prices? | Built as a real SaaS; first tenants are your projects |
| Q7 | Documents in English as in LumeScada and LumeOS, or Portuguese? | English; the gaps file in pt-BR |
| Q8 | ~~Which PostgreSQL~~ | Answered 2026-12-27: none. The database is Lume (ADR-011) |
| Q9 | Can a runner build Lume from a commit by itself? | Half answered by a run: the installed Lume builds the compiler from its source in 111 s. The other tools of a delivery, and whether the built compiler works, were not tried. Bisection stops at the delivery until they are |
| Q10 | Which model for the AI-writable score? | Looked at, 2026-12-27: Lume has no model of its own outside `research`; it speaks to one over `std/http` and `std/sse`. No key is set on the development machine; a local model server is installed there and was not running. Assumed: a local model with a pinned version, so that the score costs nothing and can be repeated. Decided in phase 13 |
| Q11 | ~~The judges in Lean~~ | Answered 2026-12-27: they are the owner's project, inside Lume (`formal/lean`), and they ran here with Lean 4.14.0 in a folder. A runner with Lean runs `--outside` on the corpus and on the library, where 25,501 functions are not judged yet |
