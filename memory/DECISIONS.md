# Decisions

One entry per decision. A decision is changed by a new entry that names the one it replaces.

## ADR-001 — The product is a regression lab for Lume (2026-12-27)
**Decision:** LumeForge runs a corpus of Lume programs against every delivery and reports regressions, gap states and numbers.
**Why:** it answers D3, D4 and D5 of the LumeScada gaps file, has a corpus (about 800 files in three projects) and users from the first day, and needs a complete SaaS around it. A generic business SaaS would exercise the shell and teach the language nothing. See `docs/00-RESEARCH.md` section 4.

## ADR-002 — Lume only; PostgreSQL is the one thing outside (2026-12-27; the PostgreSQL part is replaced by ADR-011)
**Decision:** every program, test, tool and script is Lume. No module of the library that runs foreign code (`cpython`, `jvm`, `clr`, `napi`, `cabi`, `lchameleon`, `sqlite`, `duckdb`). The object store is reached by its protocol through `std/s3`.
**Why:** the owner's mandate: "no code is accepted if it is not Lume".

## ADR-003 — Start from `lume new saas` (2026-12-27; its tenant design is replaced by ADR-011)
**Decision:** phase 1 begins with the project the installed Lume writes, and keeps its tenant design (row level security through `std/pgtenant`, the start-up check).
**Why:** it is tested by Lume's own suite, and writing it again would be new code for no gain.

## ADR-004 — `stable` and `tested` only (2026-12-27)
**Decision:** nothing with maturity `research` is used. Each `tested` module is named as such where it is used.
**Why:** `lume build --profile release` refuses `research` with [E0221], and the manual says it is not for production.

## ADR-005 — A Lume restriction is never worked around (2026-12-27)
**Decision:** it goes to `docs/04-LUME-GAPS.pt-BR.md` with a small program, and also becomes a case inside LumeForge once phase 4 exists. Work goes on in another module.
**Why:** same rule as LumeScada (its ADR-019); finding these is the purpose of the project.

## ADR-006 — Customer code runs only in `runner`, confined (2026-12-27)
**Decision:** `api` never compiles or runs a case. Compiling counts as running. A runner that cannot confine refuses the job.
**Why:** `docs/06-SECURITY.md`.

## ADR-007 — Verdicts and gap states are computed, never typed (2026-12-27)
**Decision:** the rules are pure functions in `core` with contracts and laws, proven and certified. No route edits a verdict.
**Why:** the value of the product is that its evidence can be trusted; and it puts `prove` and `certify` on the main path of the product.

## ADR-008 — Documents in English, gaps file in pt-BR (2026-12-27, provisional)
**Decision:** as in LumeScada and LumeOS. Talk with the owner is in pt-BR.
**Why:** consistency with the sibling projects. Open question Q7.

## ADR-009 — The name is LumeForge (2026-12-27)
**Decision:** the product and the repository are `LumeForge`; the command is `lumeforge`. Replaces the working name LumeLab.
**Why:** it follows the family (LumeClaw, LumeOS, LumeDesk, LumeScada); a forge is where metal is tested and hardened, which is what the service does to the language, and the word also fits the later registry and playground. `LumeLab` was dropped because the Lume repository already speaks of "LumeLabs R&D".

## ADR-010 — A public repository, AGPL-3.0 (2026-12-27)
**Decision:** `OmegaSoftDLL/LumeForge`, public, on the owner's request. License AGPL-3.0-only, the one LumeDesk and LumeScada use.
**Why:** it is a network service: AGPL makes whoever runs a changed copy as a service publish the changes. Because the repository is public, no local path, name of a person or text of a private repository goes into it.
## ADR-011 — The database is Lume: forgedb on std/persist, no PostgreSQL (2026-12-27)
**Decision (the owner's):** nothing is outside Lume. The data is kept by `forgedb`, a module of LumeForge on `std/persist`, with `std/table` and `std/query` for queries. Replaces "PostgreSQL is the one thing outside" of ADR-002, and the tenant design of the template in ADR-003: tenants are kept apart by a folder each and a handle, not by row level security.
**Why:** Lume has its own storage now, and LumeOS is building a database in Lume; a SaaS that leans on PostgreSQL would leave that part of the language untested. LumeScada already exercises the PostgreSQL client.
**Cost, accepted:** one `api` machine (the files are local); no SQL; the queue, the sessions and the tenant check, which the library gives only over PostgreSQL, are written here; `runner` reaches the data through `api` only. `std/persist` is `tested` and unmeasured: phase 1 measures it before anything is built on it.
**Later:** when the database of LumeOS can be used by a program, `metrics` moves to it first.
## ADR-012 — Ten features beyond a regression lab; nothing is left out (2026-12-27)
**Decision (the owner's):** F9 to F18 of `docs/01-PRODUCT.md` are all in the plan: the cause of a break (shrinking, bisection), the soundness score by mutants, evidence that checks itself, the AI-writable score, true documents, one answer on every target, gaps by impact, answers to an error, tenant zero with a shadow, and forgedb as a package.
**Why:** a regression lab alone is what Rust already has. These use what only Lume has (proofs, certificates, post-quantum signatures, the claim of being AI-first, its many targets) and answer the debts Lume lists about itself.
**How:** each is a new kind of job on the same runner or a new reader of the same results. No new program, no new border.
**Not known yet:** whether a runner can build Lume from a commit (Q9); the cost of the model (Q10); how well a program can be changed without a parser of Lume as a library (`mutate` and `reduce` start on lines and tokens).

## ADR-013 — The registry reads the format of packages with the module of the tool (2026-12-28)
**Decision:** `pkgs` uses `std/lpkgreg` and `std/lpkg`, which the manual labels "part of the toolchain" and not `stable` or `tested`: an exception to ADR-004.
**Why:** what the service takes must be what `lume pkg install` takes; a second reader of the same format here would drift from it.
**Cost, accepted:** a delivery may change them without a word in its notes; the tests of `pkgs` and an installation by hand are run at each delivery.
