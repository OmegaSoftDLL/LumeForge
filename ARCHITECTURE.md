# Architecture

Level of everything here: **planned**. Nothing is built.

```
 browser (web, wasm32-web-dom)   lumeforge CLI   desktop (uikit)   AI agent (MCP)
            \                        |              |               /
             +------------------ HTTPS / WebSocket ----------------+
                                     |
                               +-----------+        +-------------+
                               |    api    |------->| PostgreSQL  |  the only thing outside Lume
                               +-----------+        +-------------+
                                 |  jobs (std/jobs, in PostgreSQL)   ^
                                 v                                   |
                               +-----------+   results, logs         |
                               |  runner   |-------------------------+
                               +-----------+----> artifacts (S3-compatible store)
                                 |
                       confined child: `lume check|test|prove|build|fuzz` of the chosen delivery
```

## The programs

| Program | Runs where | Job |
|---|---|---|
| `api` | Linux server (x86-64 or ARM64) | HTTP API, pages, WebSocket, sign-in, billing webhooks. Never runs customer code |
| `runner` | Its own machine or VM; Linux and Windows | Takes jobs, runs the Lume tools on corpus items, writes verdicts |
| `web` | The browser | The application: dashboards, comparison, playground |
| `lumeforge` | The developer's machine | Command line: push a project, start a run, read a report |
| `desk` | Windows, later macOS | Desktop client |
| `mcp` | Beside `api` | The same reads, as MCP tools |

One rule from LumeScada is kept (its ADR-016): **modules are separate, with clear borders, and never mixed.** `docs/02-MODULES.md` has each one.

## Three borders that must hold

1. **Tenant from tenant.** PostgreSQL row level security through `std/pgtenant`; the server refuses to start when `pgtenant_check` finds a way around it. This is the template's design, unchanged.
2. **`api` from customer code.** A case is a program written by a stranger, and compiling it runs `comptime` blocks and macros. Only `runner` touches it, inside `std/confine`, with a time limit (`os_run_capture_timeout`), no network, and a scratch folder that is deleted. `runner` holds no secret of `api`: it has a database role that can only take jobs and write results.
3. **Verdict from opinion.** The rule that turns two results into `regressed` or `fixed` is a pure function in `core`, with contracts and laws, proven and certified (`lume build --cert`, checked with `lume verify-binary`). Nobody sets a verdict or a gap state by hand.

## How a comparison runs

1. A new delivery is registered (by hand at first; from a webhook later).
2. `api` writes one job per (case, delivery, target) with `jobs_put`.
3. A `runner` that has that delivery installed (`lume channel`, `.lume-version` in the scratch folder) takes the job, runs the command, and stores status, the `--json` diagnostics, the time, and the output compressed with `zstd`.
4. A case that fails is run twice more: results that differ make it `flaky`.
5. When every job of the run is done, `core` computes the verdicts against the run of the delivery before, the gap states follow, and the report is written. Tenants get mail and a webhook.

## Deployment

One container image per program, made by `lume package docker` (no Docker needed to build). `/health`, `/ready`, metrics for Prometheus, traces by OTLP. Where it runs is open (Q3).
