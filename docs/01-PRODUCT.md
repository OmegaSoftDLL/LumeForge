# 01 — Product

## Who uses it

| Who | What they want |
|---|---|
| A team that builds in Lume (LumeScada, LumeClaw, LumeOS first) | To know, before installing a delivery, what it breaks in their code; to stop tracking gaps by hand |
| The Lume developers | One report per delivery: regressions, gaps closed, numbers. The suite D4 asks for |
| An AI agent that writes Lume | To ask "is gap 51 open in 2026.52?" through MCP instead of reading Markdown |

The first tenants are the owner's own projects. Selling to strangers comes after the language has outside users (see the Wasp note in `00-RESEARCH.md`); the billing module is built anyway, because it is part of what must be exercised.

## Words

- **Delivery:** one build of Lume, e.g. `2026.52 (2187f5d9)`.
- **Project:** a tree of Lume files of a tenant, with the commands that say it is healthy.
- **Case:** one small program with an expectation. The unit of the corpus.
- **Run:** a corpus executed with one delivery. **Comparison:** two runs side by side.
- **Gap:** a restriction of Lume, with its cases and its "done when".

## Features

| # | Feature | In short | Phase |
|---|---|---|:-:|
| F1 | Corpus | Upload a project (archive or git) or a case. An expectation is one of: `compiles`, `fails with CODE at file:line`, `prints TEXT`, `tests pass`, `proves`, `certifies` | 2 |
| F2 | Delivery comparison | Run the corpus with two deliveries. Each case gets one verdict: `regressed`, `fixed`, `same-pass`, `same-fail`, `flaky`, `broken-before`. A report that can go attached to the delivery | 3 |
| F3 | Gap tracker | A gap owns cases. Its state per delivery (`open`, `closed`, `reopened`) comes from the runs only. Exports the ready-to-send pt-BR message for the Lume developers | 4 |
| F4 | Numbers per delivery | Compile time, binary size, test time, and the count of `any` in the public signatures of the library (from `lume exports`) | 9 |
| F5 | Fuzz campaigns | `lume fuzz` on a schedule; crashes deduplicated by signature; a crash closes when it stops reproducing | 10 |
| F6 | Conformance vectors | Wycheproof and ACVP vectors as cases against the crypto of the library | 10 |
| F7 | Playground | A page where a snippet runs, confined, with any installed delivery; one click turns it into a case or a gap | 8 |
| F8 | Behaviour diff | Public API of the library between two deliveries (`lume diff-semver`, `lume exports`), set beside `what-may-break.md`: what changed and was not told | 9 |
| F9 | From "it broke" to the cause | A failing program is shrunk to the smallest that still fails, and the break is bisected to the delivery and, where commits can be built, to the commit of Lume. The report says "these 8 lines, since this commit" | 5 |
| F10 | Soundness score | Correct programs get one error put in (a wrong type, a value with two owners, a broken contract). The compiler must refuse each. The count it accepts in silence is the score of the delivery | 7 |
| F11 | Evidence that checks itself | Every verdict is a link of a chain of hashes whose head is signed with ML-DSA. Anyone checks a report offline, without trusting the service | 6 |
| F12 | AI-writable score | Lume calls itself AI-first; this measures it. Fixed tasks, a model that has only `lume manual ai`: how many compile and pass at the first try, how often the compiler's proposed fix is right | 13 |
| F13 | True documents | Every example of the manual, every `stable` / `tested` label and every line of `what-may-break` is run as a claim. The report lists the ones that are false in this delivery | 7 |
| F14 | One answer on every target | The same program native, in WebAssembly (`std/wasmrun`) and on the `lumb` machine: the answers are compared | 9 |
| F15 | Gaps by impact | Each gap shows how many projects and files it blocks; the list for the Lume developers is in that order, and tied to the rows of Lume's own request ledger | 4 |
| F16 | Answers to an error | Paste an error message, in the page or through MCP: which gap it is, the delivery that closes it, the smallest program that shows it | 8 |
| F17 | Tenant zero and the shadow | LumeForge's code is in its own corpus. An instance built with the new delivery answers beside production; a difference is a regression found before the delivery is installed | 14 |
| F18 | forgedb for everyone | The database of LumeForge as a package for other Lume projects | 15 |

The SaaS shell around them: tenants, members and roles, sign-in (password, TOTP, passkeys, OIDC, SAML), API tokens, plans and billing, audit log, mail, webhooks out.

## Plans

| Plan | Limits | For |
|---|---|---|
| Free | 1 project, 50 cases, 2 deliveries kept, public results | Trying it |
| Team | 10 projects, 5,000 cases, all deliveries, private results, SSO by OIDC | A project like LumeScada |
| Enterprise | No limits, SAML, own runners, signed reports | A company that ships Lume to customers |

Prices are open (Q6). The limits are counted with the tenant locked, as the template does.

## Not in the product

- No editing of code in the browser beyond the playground snippet.
- No hosting of the customers' programs: LumeForge runs them to judge them, and throws the result binaries away after the retention time.
- No AI that "fixes" Lume. LumeForge gives evidence; people and their agents act on it. The model of F12 is a subject of the measure, not a part of the product's judgement.
