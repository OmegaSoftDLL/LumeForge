# Architecture

Level of everything here: **planned**. Nothing is built.

```
 browser (web, wasm32-web-dom)   lumeforge CLI   desktop (uikit)   AI agent (MCP)
            \                        |              |               /
             +------------------ HTTPS / WebSocket ----------------+
                                     |
                               +-----------+      +------------------------------+
                               |    api    |----->| forgedb: tables in files,    |
                               +-----------+      | written in Lume (std/persist)|
                                 ^       |        +------------------------------+
        jobs out, results in     |       +------> artifacts (logs, archives) on disk or S3
        (HTTPS, a token per run) |
                               +-----------+
                               |  runner   |  no database, no secret of api
                               +-----------+
                                 |
                       confined child: `lume check|test|prove|build|fuzz` of the chosen delivery
```

Nothing is outside Lume: there is no database server (ADR-011).

## The programs

| Program | Runs where | Job |
|---|---|---|
| `api` | Linux server (x86-64 or ARM64) | HTTP API, pages, WebSocket, sign-in, billing webhooks, and the only program that opens the data. Never runs customer code |
| `runner` | Its own machine or VM; Linux and Windows | Asks `api` for a job, runs the Lume tools on corpus items, sends the result back |
| `web` | The browser | The application: dashboards, comparison, playground |
| `lumeforge` | The developer's machine | Command line: push a project, start a run, read a report |
| `desk` | Windows, later macOS | Desktop client |
| `mcp` | Beside `api` | The same reads, as MCP tools |

One rule from LumeScada is kept: **modules are separate, with clear borders, and never mixed.** `docs/02-MODULES.md` has each one.

## The data: forgedb

The data is kept by a module of LumeForge, `forgedb`, on top of `std/persist` (maturity `tested`): tables that live in a file, with typed columns and a key, changes that happen whole or not at all, a lock between programs, a hash on every record, `persist_compact` and `persist_repair`. Queries over rows use `std/table` and `std/query` in memory.

What `forgedb` adds: the folder layout, versions of the schema with their way back, indexes kept in memory, backup and restore, and the tenant handle (below). `docs/03-DATA-MODEL.md` has the tables.

Its limits are known and accepted for now (ADR-011): the tables of one `api` are on one machine, so there is **one `api` machine**; there is no SQL; a table is read whole into memory, so the large ones are split by run. LumeOS is building a database of samples in Lume (`timedb`, in its kernel today); when it can be used by a program, `metrics` is its first user here.

## Three borders that must hold

1. **Tenant from tenant.** Each tenant has its own folder of tables. A function that reads or writes tenant data takes a *tenant handle*, which only `auth` makes, from a session or a token; no function takes a tenant number or a path from a request. A tenant that is deleted is a folder that is deleted.
2. **`api` from customer code.** A case is a program written by a stranger, and compiling it runs `comptime` blocks and macros. Only `runner` touches it, inside `std/confine`, with a time limit (`os_run_capture_timeout`), no network, and a scratch folder that is deleted. `runner` has no access to the data at all: it speaks HTTPS to `api` with a token that is good for one job.
3. **Verdict from opinion.** The rule that turns two results into `regressed` or `fixed` is a pure function in `core`, with contracts and laws, proven and certified (`lume build --cert`, checked with `lume verify-binary`). Nobody sets a verdict or a gap state by hand.

## How a comparison runs

1. A new delivery is registered (by hand at first; from a webhook later).
2. `api` writes one job per (case, delivery, target) in the queue table.
3. A `runner` that has that delivery installed (`lume channel`, `.lume-version` in the scratch folder) asks for a job, runs the command, and sends back status, the `--json` diagnostics, the time, and the output compressed with `zstd`. A job not answered in its time goes back to the queue.
4. A case that fails is run twice more: results that differ make it `flaky`.
5. When every job of the run is done, `core` computes the verdicts against the run of the delivery before, the gap states follow, and the report is written. Tenants get mail and a webhook.

## What grows on this base

Every feature after phase 4 is a new kind of job on the same runner, and a new reader of the same results: shrinking and bisection (`reduce`, `bisect`), mutants (`mutate`), claims of the documents (`claims`), several targets (`targets`), tasks for a model (`aiscore`). `evidence` chains and signs what `compare` writes. `shadow` is a second `api` built with the next delivery. None of them needs a new program or a new border.

## Deployment

One container image per program, made by `lume package docker` (no Docker needed to build), and a volume for the data. `/health`, `/ready`, metrics for Prometheus, traces by OTLP. Where it runs is open (Q3).
