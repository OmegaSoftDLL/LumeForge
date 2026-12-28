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
3. `gh issue list -R OmegaSoftDLL/LumeForge --label lume-toolchain`: issues 1 to 15 were opened on 2026-12-27 (12: a proven contract is runtime_checked when imported with std/table; 15: a law that says false is not decided, so one law of `core` is set aside with a comment). What an open issue blocks is not built and not worked around; today that is the confined runner of phase 2 (issue 1).
4. State at the end of 2026-12-27: phase 1 done. To check it: `lume verify core/rules.src forgedb/forgedb.src forgedb/ok/kill_ok.src schema/schema.src store/store.src auth/auth.src pages/pages.src queue/queue.src corpus/tar.src corpus/corpus.src compare/compare.src gaps/gaps.src evidence/evidence.src cli/forge.src cli/main.src mcp/mcp.src answers/answers.src openapi/openapi.src client/lfapi.src desktop/desk.src desktop/main.src api/app.src api/main.src api/app_ok.src` (format first with `lume fmt FILE`, which writes in place). Names carry the prefix of their module (`core_`, `fdb_`, `schema_`, `st_`, `auth_`, `pg_`, `fa_`, `q_`, `corpus_`, `tar_`, `cmp_`, `gaps_`, `ev_`, `cli_`, `mcp_`, `ans_`, `oa_`, `desk_`; `client/lfapi.src` is written by `lumeforge --openapi > openapi.json` and `lume new client openapi.json client/lfapi.src`, never by hand); never `ct_`, which Lume reserves for constant-time functions [C0009]. In Lume `str(true)` is `"1"`.
