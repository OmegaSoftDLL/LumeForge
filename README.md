# LumeForge

A multi-tenant SaaS, written entirely in [Lume](https://github.com/OmegaSoftDLL/Lume), whose product is **evidence about Lume itself**: it compiles, tests, proves and fuzzes a corpus of real Lume programs against every delivery of the language, and tells which delivery broke what, which gap is closed, and how fast and how typed the language is today.

> **Golden rule:** every line of LumeForge is Lume, the database included: the data is kept by a store written in Lume, and there is no database server. A restriction of Lume is never worked around: it is written in [`docs/04-LUME-GAPS.pt-BR.md`](docs/04-LUME-GAPS.pt-BR.md) with a small program that shows it, and the work goes on elsewhere.

**Status: phases 1, 9, 10, 12 and 14 of 16 done; phases 2, 3, 4, 5, 6, 7, 8, 11, 13, 15 and 16 in part** (cases and whole projects as archives, runs and the queue, the API a runner speaks to, comparisons and verdicts, gaps with their state per delivery, signed reports that `lumeforge verify` checks offline, "paste the error, get the gap"). Around the service: API tokens, the audit trail of a team, the command line `forge`, MCP for an agent over HTTP and over the standard input, a typed client that `lume new client` writes from the description the service gives, and the desktop client `forgedesk`. The runner `forgerunner` runs `lume check`, `test`, `prove`, `build` and `run` on the files of a case inside a box of `std/confine` (no network, no file but its own folder, a time limit), on Windows and Linux, and a member can ask the service for a failing case to be brought down to the lines that still fail the same way (a runner does it; `forgerunner --shrink` does it for one file at a terminal). What the tool wrote in each job can be read. Run for real: every source of LumeScada (506 files, `lume check`) gave the same pass or fail as the command by hand in 505 of them, and the one that differs reached the time limit of the runner. Tenants, sign-in, roles and projects, with the data in files and no database server; `lume verify` passes on every file. Run it: `lume build api/main.src -o lumeforge`, then `lumeforge --migrate` and `lumeforge`, with `FORGE_SESSION_KEYS` set to a key of `session_key()` (and `FORGE_PLAIN=true` for http on a test machine); the settings are at the top of `api/main.src`. A team may be told at an https address of its own when a run ends and when two runs are compared (`forge hook ADDRESS`; the messages are signed, and `lumeforge --send-hooks` sends them beside the server). The tests: `lume test api/app_ok.src`. Em português: [`README-PTBR.md`](README-PTBR.md).

## Why this SaaS

The LumeScada team wrote down what keeps Lume immature (its gaps file, items D1 to D5). Three of the five are not language features, they are missing *services*:

| What Lume lacks | What LumeForge sells |
|---|---|
| D4: "only we find the defects"; a delivery arrives without a regression result | Every delivery is run against the whole corpus (LumeScada, LumeClaw, LumeOS, LumeDesk, the repro program of every gap) and compared with the one before |
| D3/D4: gaps are tracked by hand in a Markdown file | A gap is a program plus a "done when" check; LumeForge re-runs it on every delivery and closes or reopens it by itself |
| D1/D5: no published count of `any`, no published speed, no continuous fuzzing | Numbers per delivery: `any` in public signatures, compile time, binary size, fuzz crashes, crypto test vectors |

It goes past what such services do for other languages: a failing program is shrunk to a few lines and tied to the commit that broke it; correct programs get errors put in to count what the compiler accepts in silence; the manual is run as a list of claims; and every verdict is signed and can be checked offline, without trusting the service. [`docs/01-PRODUCT.md`](docs/01-PRODUCT.md) has the eighteen features.

And because it is a real SaaS (tenants, login, billing, API, jobs, browser app, CLI, desktop, containers), building it exercises the parts of Lume the other projects do not: see [`docs/05-LUME-COVERAGE.md`](docs/05-LUME-COVERAGE.md).

## Documents

| File | What it is |
|---|---|
| [`ROADMAP.md`](ROADMAP.md) | The phases, each with its "done when", and the open questions for the owner |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | The programs, how they talk, how tenants and untrusted code are kept apart |
| [`docs/00-RESEARCH.md`](docs/00-RESEARCH.md) | What was looked at (web, GitHub, the installed Lume) and what was chosen |
| [`docs/01-PRODUCT.md`](docs/01-PRODUCT.md) | Who uses it, the features, the plans |
| [`docs/02-MODULES.md`](docs/02-MODULES.md) | Each module, its border, the Lume modules it uses |
| [`docs/03-DATA-MODEL.md`](docs/03-DATA-MODEL.md) | The tables |
| [`docs/04-LUME-GAPS.pt-BR.md`](docs/04-LUME-GAPS.pt-BR.md) | Restrictions of Lume found here, for the Lume developers |
| [`docs/05-LUME-COVERAGE.md`](docs/05-LUME-COVERAGE.md) | Which part of Lume each module exercises: the measure of "maximum capacity" |
| [`docs/06-SECURITY.md`](docs/06-SECURITY.md) | Threats and the rules that answer them |
| [`MEMORY.md`](MEMORY.md), [`memory/`](memory/) | Rules, decisions (ADRs), what was learned about Lume by running it, and state for whoever resumes the work |
| [`study/`](study/) | Small Lume programs run to learn the language before the product is written |
