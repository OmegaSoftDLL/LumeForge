# MEMORY — LumeForge

> **Last updated:** 2026-12-27
> **Phase marker:** `PHASE_6_IN_PART` — phase 1 done; phases 2, 3, 4 and 6 written as far as no issue blocks: cases, archives, runs, the queue, the API a runner speaks to, results, comparisons and verdicts (`compare`), gaps with state per delivery and the pt-BR export and the import of a hand-kept table (`gaps`), pages for all of it, API tokens (`POST /api/tokens`), member removal with the role read at each request, the audit trail (`GET /api/audit`), signed reports and `lumeforge verify` (`evidence`, key file named by FORGE_SIGN_KEY, made by `lumeforge --sign-key FILE`). Waiting: the program `runner` (issue 1), laws set aside (issues 15 and 16), the certificate (issue 12). Delivery 2026.52.3 (c5fcb932) closed issue 12 (so the certificate of phase 6 is free), 8 and 14; 13 in part; 1, 15, 16 unchanged (the owner says the developer is still working on 1 and counts 15 as done: run `study/e1.src`, `l1.src`, `l2.src` again on each new delivery). The table is in `docs/04-LUME-GAPS.pt-BR.md`. Issues 17 to 22 were opened on 2026.52.3 (std/deflate laws and the certificate, MCP and the manual, std/regex without a limit, the safe try that cannot be found, prove without a reason, braces in a text); Issues 23 (no OpenAPI description from the routes) and 24 (std/http goes inside the network for an address somebody else wrote: the webhooks out wait for it) followed; Issue 25: `use a/b` is found in the folder above the project; 25 issues in all. **Delivery 2026.52.4 (6a89dc4c) closed what blocked us: issue 1 (`lume check` and `lume test` run inside `std/confine` with the installation in `read:`; `study/e2.src`), 15 and 16 in the prover only.** The three laws are still out of `core`: `lume certify` does not check their proof terms and `lume verify` refuses the file (issue 26). Still open: 2, 3, 13, 17 to 26. forgedb is a package: `lume pkg publish forgedb --store=build/pkgstore`, `lume pkg install examples/notes --store=build/pkgstore`, then `lume test notes.src` from `examples/notes` (an installed package is `use NAME`, never `use NAME/NAME`); `forgedb/ok/kill_ok.src` is the test that forks, kept out of the package. Sign-in: five wrong passwords in a row make an account wait 15 minutes (`core_signin_wait`, table `signin_fail` of the tenant); the answer is the same 401 whether it waits or not, and an address of nobody leaves no row. Before saying Lume lacks something: `lume help --all`, `lume explain`, `lume manual ref`, the whole installation, the sibling projects, and the other Lume sessions. Next, free of any issue: the import of gaps, the pages of cases, runs, comparisons and gaps, phase 6 (evidence chain, ML-DSA).

## 1. Mandate (owner, 2026-12-27)
1. Build a **complete SaaS in Lume, every part**, whose purpose is to **improve the Lume language**.
2. It must exercise Lume at its **maximum capacity** (`docs/05-LUME-COVERAGE.md` is the measure).
3. **No code is accepted if it is not Lume.**
4. Everything of Lume on the development machine may be used, including LumeClaw, LumeOS, LumeScada and LumeDesk.
5. **Plan and documents first**, then code. Do not start coding before the owner says so.
6. **Nothing is left out** (2026-12-27): all eighteen features of `docs/01-PRODUCT.md` are in the plan (ADR-012).

## 2. Rules
1. Talk to the owner in Portuguese (pt-BR). Documents in English, gaps file in pt-BR (ADR-008, provisional).
2. Lume only, the database too: `forgedb` on `std/persist`, no PostgreSQL (ADR-011, the owner's word of 2026-12-27).
3. The installed `lume` is the source of truth, not the model's memory: `lume manual ai for <word>`, `lume explain <name>`, `lume <command> --help` before writing.
4. `stable` and `tested` only, never `research` (ADR-004).
5. Never work around a Lume restriction: `docs/04-LUME-GAPS.pt-BR.md` (ADR-005).
6. State the real level: `shipped`, `model` or `planned`. Done means a test ran and would have failed otherwise.
7. Every Lume project is the owner's and may be read as corpus, the source tree of Lume included (his word, 2026-12-27). They are read, never changed from here.
8. No secrets and no mocks. LF line endings.
9. Git: its own repository, public, `OmegaSoftDLL/LumeForge` (ADR-010). Nothing private goes in: no local paths, no names of people, no text copied from private repositories.

- **Golden rule (owner, 2026-12-27): no pendency, debt or request goes to `docs/04-LUME-GAPS.pt-BR.md` without a GitHub issue** (this repository, label `lume-toolchain`); the number stands beside the item.
- **Golden rule (owner, 2026-12-27): a problem of the language is never worked around**, not even in Lume. What depends on it stops, with the issue number, and the work goes on elsewhere until the Lume developers solve it.

## 3. Facts
- Lume `1.3.0`, delivery `2026.52.1 (df4d069f)` since 2026-12-27 (the study ran on `2026.52`). What was run and learned: `memory/LUME_KNOWLEDGE.md`, programs in `study/`.
- `lume new saas DIR` writes the starting project of phase 1.
- Corpus at hand: LumeScada 490 `.src`, LumeClaw 187, LumeOS 124, LumeDesk (not counted yet), and the 51 gap programs of LumeScada.

## 4. How to resume
1. `lume --version`, and compare with section 3.
2. `ROADMAP.md` (Progress, phases, open questions Q3, Q6, Q7, Q10), then `memory/DECISIONS.md` and `memory/LUME_KNOWLEDGE.md`.
3. `gh issue list -R OmegaSoftDLL/LumeForge --label lume-toolchain`: issues 1 to 15 were opened on 2026-12-27 (12: a proven contract is runtime_checked when imported with std/table; 15: a law that says false is not decided, so one law of `core` is set aside with a comment). What an open issue blocks is not built and not worked around. Issues go to 28. On delivery 2026.52.5 (ea7f1f6c): 1, 13, 18 and 20 hold (not closed by us); 19 in part (`re_check`, `re_search_max`; the matcher still goes back); closed on GitHub: 8, 12, 14; every other one is open there, and of those still true here: 2, 3, 17, 21 to 28 (28: with `use std/tls` or `std/http` a name error is told at `lchameleon.src`; read the name, not the file). Waiting on them: the three laws out of `core` (26), the whole certificate (17), webhooks out (24).
4. State at the end of 2026-12-27: phase 1 done. To check it: `lume verify core/rules.src forgedb/forgedb.src forgedb/ok/kill_ok.src schema/schema.src store/store.src auth/auth.src pages/pages.src queue/queue.src corpus/tar.src corpus/corpus.src compare/compare.src gaps/gaps.src evidence/evidence.src cli/forge.src cli/main.src mcp/mcp.src answers/answers.src openapi/openapi.src client/lfapi.src desktop/desk.src desktop/main.src api/app.src api/main.src api/app_ok.src` (format first with `lume fmt FILE`, which writes in place). Names carry the prefix of their module (`core_`, `fdb_`, `schema_`, `st_`, `auth_`, `pg_`, `fa_`, `q_`, `corpus_`, `tar_`, `cmp_`, `gaps_`, `ev_`, `cli_`, `mcp_`, `ans_`, `oa_`, `desk_`; `client/lfapi.src` is written by `lumeforge --openapi > openapi.json` and `lume new client openapi.json client/lfapi.src`, never by hand); never `ct_`, which Lume reserves for constant-time functions [C0009]. In Lume `str(true)` is `"1"`.

## The runner (2026-12-27, delivery 2026.52.5)

- `runner/runner.src` (prefix `run_`) and `runner/main.src` (program `forgerunner`; settings `FORGE_URL`, `FORGE_RUNNER_KEY`, `FORGE_LUME`, `FORGE_LUME_HOME`; `--once`). `run_once(cfg)` takes one job and answers `{did, err, job, outcome}`.
- The box: `confine_box()`, files written under `box.dir`, `confine_run_in(box, lume, [command, entry], "", {confine_limits(ms) with read: [home]})`. `build` gets `-o out`. On Windows `write:` is refused (issue 27), so everything is written in the box on both systems.
- The service: `POST /runner/take` takes `delivery` (only jobs of runs of that delivery; `q_take_for` in `queue`), and `POST /runner/jobs/N/done` refuses an answer of another delivery (409).
- The test `ok_real_runner` in `api/app_ok.src` finds Lume by `FORGE_LUME` and `FORGE_LUME_HOME`, else `C:\Lume`, else `$HOME/.lume`.
- Taken from 2026.52.5: `mcp/mcp.src` is three tools on `std/mcp` (its own prefix is now `fmcp_`, since `mcp_` is the module of Lume; `fmcp_answer(h, body)`); a signature whose text begins with `re:` is a pattern, checked by `re_check` when added and searched with `re_search_max(.., 100000)`, a search that reaches the limit being no match (`answers`). `std/failure` is there for when a failure must be taken; the product calls `__lume_p_tbody` nowhere.
- Study programs added for the developer of Lume: `c2`, `r2`, `b2`, `p3`, `e5` (issues 17, 19, 22, 21, 27).
- An archive case names its entry: `corpus_add_archive_at(.., entry)` puts that file first in the tree; `PUT /api/projects/N/archive?command=..&expect=..&entry=PATH`; `forge push PROJECT FILE COMMAND EXPECT [ENTRY]`.
- The runner has a cache of files by hash (`cfg.cache`, `FORGE_RUNNER_CACHE`, a folder that exists); a kept file is used only when its SHA-256 is its name, and every file is checked against its hash before it goes into the box.
- A real run by hand (2026-12-28): start `lumeforge` with `FORGE_DATA`, `FORGE_SESSION_KEYS` (a value of `session_key()` of `std/session`), `FORGE_PORT`, `FORGE_PLAIN=true`; `--migrate`; `--runner-add NAME SYSTEM` prints the key; sign up and make a project and a token with forms (`/signup`, `/login`, `/app/projects`, `/api/tokens`); then `forge push`, `forge run`, `forgerunner`, `forge results`. LumeScada: 82 of 82 cases as by hand.
- Phase 5 in part: `reduce/reduce.src` (prefix `red_`): `red_shrink(lines, fails)` is pure and tested with a function playing Lume; `red_program(source, lume, home, command, code, text, ms)` asks the real `lume` in a box. `forgerunner --shrink FILE COMMAND CODE TEXT` (needs only `FORGE_LUME` and `FORGE_LUME_HOME`). Three mistakes of mine found by running it for real, each now held by a test: pieces only side by side, small sizes halved (3 never tried), a piece capped at half of what is left.
- The real run of LumeScada on Linux (2026-12-28): 93 of 93 cases as by hand, 361 s. The script that did it all (build, serve, push, run, compare) is not in the repository; its steps are the ones of the line above.
