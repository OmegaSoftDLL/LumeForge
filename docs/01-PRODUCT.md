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
| F4 | Numbers per delivery | Compile time, binary size, test time, and the count of `any` in the public signatures of the library (from `lume exports`) | 6 |
| F5 | Fuzz campaigns | `lume fuzz` on a schedule; crashes deduplicated by signature; a crash closes when it stops reproducing | 7 |
| F6 | Conformance vectors | Wycheproof and ACVP vectors as cases against the crypto of the library | 7 |
| F7 | Playground | A page where a snippet runs, confined, with any installed delivery; one click turns it into a case or a gap | 5 |
| F8 | Behaviour diff | Public API of the library between two deliveries (`lume diff-semver`, `lume exports`), set beside `what-may-break.md`: what changed and was not told | 6 |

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
- No AI that "fixes" Lume. LumeForge gives evidence; people and their agents act on it.
