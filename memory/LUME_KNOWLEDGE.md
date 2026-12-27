# Lume knowledge — LumeForge

> **Toolchain:** `lume 1.3.0 (edition 2026)`, on Windows and on Linux (WSL), the same delivery on both. The study ran on delivery `2026.52 (2187f5d9)`; `2026.52.1 (df4d069f)` was installed while it ran (nothing known breaks, says its `what-may-break`), and `study/s1.src` ran on it. Compare `lume --version` with this line at each session.
> **Level of this file:** "ran" means a program of `study/` ran here on 2026-12-27 and printed what is written. "manual" means the installed manual says so and nobody here ran it. Nothing else is claimed.
> **Before writing Lume:** `lume manual ai for <word>`, `lume manual ai <module>`, `lume explain <name>`, `lume <command> --help`, and the head of the module's source in the installation (`compiler/stage1/<module>.src`), which is where the use of a module is explained. Read `docs/what-may-break.md` of the installation at each session.

The other Lume projects keep their own lists of traps (LumeScada: 94 items; LumeOS: 25). They were read. What follows is what LumeForge itself ran, and the items of theirs that shape this project.

## 1. What was run for LumeForge (study/, 2026-12-27)

### The data: `std/persist` (ran, Windows) — `study/p1.src`, `study/p2.src`

| Measure | Result |
|---|---|
| One change that writes 1,000 / 10,000 / 100,000 rows of 3 columns | 28 ms / 212 ms / 2,286 ms |
| Opening the file again | 25 ms / 136 ms / 1,057 ms |
| One more row in a table of 100,000 | 1 ms |
| Reading one row by its key | about 25 µs |
| All rows in key order | 2 ms / 46 ms / 675 ms |
| File size | about 45 bytes a row |
| 4 programs, 300 "read the counter, write it plus one" each, at once | counter = 1200, exact; 37 s in all, about 31 ms a change |
| A program killed while it writes one row at a time, 5 times | every acknowledged row was there after; the file opened each time |

What it means for the design: a change is safe and exact between programs, and **slow when made one row at a time** (about 30 changes a second under contention on Windows). `forgedb` must write many rows in one change (the results of a job, not one result), and a table must stay under about 100,000 rows to open in a second: the large ones are split by run, as `docs/03-DATA-MODEL.md` already says. A table is a value: every function answers the table after the change.

### Running a stranger's program: `std/confine` (ran, Windows and Linux) — `study/e1.src`, `study/bad.src`, `study/loop.src`

| What the confined program tried | Windows | Linux (kernel 6.18) |
|---|---|---|
| Open a network connection | refused | refused |
| Write a file outside its box | refused | refused |
| Read a file of the Lume installation | refused | read only when the caller grants the folder |
| See the caller's environment | empty | its own HOME, the box |
| Never end, limit 3 s | killed at 3.1 s | killed at 3.0 s |

**`lume` itself inside the box:** `lume check` and `lume run` fail with "native bundling cannot copy source" on both systems, because the compiler writes its cache inside its own installation (`build/cache`, `build/driver-cache`) and a confined program may not write there. On Linux it works when the job gets **a copy of the delivery of its own** (241 MB) with `read` on the copy and `write` on its `build` folder: `lume check` took 0.9 s and `lume run` printed its answer. On Windows `read` and `write` grants are refused by `std/confine`, so this way is closed there.

Consequence: **the runner is Linux first** (the owner left the choice of system to us, 2026-12-27). A copy of the delivery per job, never shared between tenants, also keeps one tenant from poisoning the cache another reads. Windows waits for a way to give the compiler its installation inside the box (gap note 3).

### Signed evidence: `std/pq`, `std/hash` (ran, Windows) — `study/e1.src`

`pq_kat()` passes 26 of 26. ML-DSA-65: making a key 3 ms, signing 6 ms, verifying 1 ms; public key 1,952 bytes, signature 3,309 bytes. A chain of 10,000 SHA-256 hashes: 58 ms. A changed chain and another context text are both refused. Signing every report costs nothing that matters.

### One answer on several targets (ran, Windows) — `study/tg.src`, `study/w1.src`

`lume build --target wasm32-wasi` wrote a module of 99 KB, and `wasi_run` of `std/wasmrun` ran it inside a Lume program: the same two lines as the native program. `wasm_load` takes a buffer (`buf_from_str(fs_read_file(..))`). The `lumb` target refuses `match` ([T0900]): it holds a small part of the language, so it compares only simple programs. `lume run --target` takes `wasm32-web-dom` only.

### Versions side by side (ran, Linux, in a private copy of the installation)

`lume channel add 2026.52` keeps the installation as a version (860 files, 204 MB) and `lume +2026.52 <command>` runs it; a file `.lume-version` picks one. `lume channel add 1.2.0 --from=DIR` refuses the public release 1.2.0, because its `what-may-break.md` has no section for it. An older release runs from its own folder: `lume 1.2.0` ran the same program and gave the same answer, and refused a program that uses `std/confine`, which it does not have. The public releases are 1.0.0, 1.1.0, 1.2.0 and 1.3.0. So two versions can be compared today.

### Building the compiler from its source (ran, Windows)

The installation carries the source of the compiler (`compiler/stage1/lumec.src`, 8.4 MB). `lume build` of it took 111 s and wrote a program of the same size as the installed `lumec.exe` (13,151,232 bytes) and another hash. Nobody here ran the program it wrote, and a delivery has about 60 tools more: building a whole delivery from a commit was not tried.

### The base of phase 1: server, session and data without a database server (ran, Linux and Windows) — `study/s1.src`

`std/httpd` with two worker processes, `std/session` (the session sealed in a cookie) and a table of `std/persist` opened by each request. Two teams sign up, a third try at a taken name is 409, a request without a cookie and one with a changed cookie are 401, 25 and 7 requests raise each team's own counter through both workers, and each team reads only its own number. One test, `lume test s1.src`, passes on both systems; the server runs in a process made by `os_fork`, as the test of the `lume new saas` template does. On Windows the test left its folder of data behind, empty: `fs_remove` took the files and not the folder; the cause was not looked for.

### The judges from outside, in Lean (ran, Linux)

They are part of Lume (`formal/lean` of the installation, 153 files) and Lume never downloads Lean. With Lean 4.14.0 unpacked in a folder and `LUME_LEAN` naming it, `lume certify --outside` answered `"ran":true`, both judges `agrees`: `LumeCert` 2 of 2 confirmed, `LumeSource` 2 contracts and laws proven. The first run took 8 min 28 s, because it builds the judges (`build/outside/`); a second run took 5 min 17 s (a new delivery was installed between the two, so the judges may have been built again: the time of a run with the judges ready is not known). Without Lean the answer is `"not run (no Lean)"`, and the exit status is still 0: a reader must look at `outside.ran`. The file `formal/results_1.3.0_2026.51.35.tsv` lists 52,095 functions of the library: 22,098 proven, 1,104 proven for numbers, 2,699 not proven, 693 out of time, 25,501 not judged yet.

### What the tools tell a program about a program (ran, Windows)

- `lume check --json` answers `diagnostics` (code, message, file, line, column, `fix`), `symbols`, and **`ast`: the program as one S-expression**. `reduce` and `mutate` can work on the tree, not on lines.
- With a name error and a type error in one file, only the name error is reported: the checker stops at the first phase that fails.
- `lume query defs|callers|calls|outline`, `lume doc --json` (items with signatures and contracts), `lume expand` (the program after its macros), `lume exports`, `lume help --json` all answer.
- The same wrong program is `T2001` for `lume check` and `[T0001]` for `lume build`.
- `fn half(x) = x / 2` with `half("ten")` passes `lume check` and stops when it runs ("arithmetic needs integers"). With `x: int` it is refused. A mutant of this kind is what F10 counts.

## 2. From the other projects: what shapes LumeForge

- A program has one thread; tasks take turns. Other processors are processes (`std/lane`, `std/par`, the workers of `std/httpd`), each with its own copy of the top-level state. `forgedb` behind several workers is several programs over the same files: the measure above applies.
- `std/httpd`: `setup: fn(k) => value` runs once in each worker; `httpd_json_in("name:str other:int?", fn(q, v) => ..)`; a list of routes is not an application (`httpd_app(routes, Nil)`).
- Names: never name a function, a field or a local like a method or a library function (`get`, `set`, `listen`, `at`, `cell`); constructors of all modules share one space; two visible modules may not both have a `pub fn` of one name. Give names of our own (`forge_..`).
- A name that begins with `secret` is a secret value for the compiler ([C0009]). Reserved: `in`, `own`, `with`, `then`, `select`, `scope`, `old`.
- A literal with a point is a decimal; `+` never converts; a list grows with `push`; `{k: 1}` is a record with a field `k`.
- In a text `{x}` puts a value; `\{` is a brace; `}}` writes one `}`.
- At most about 10 `?` in one function; a `push` in many loops of one function makes the build slow. `lume build --timings` says where.
- `lume fmt` changes the file in place. `lume verify` runs each file of a folder.
- A `pub fn` needs its effects written when a caller declares its own; a top-level `cell` gives `{global}` to everything above it: pass the cell.
- `print` is a statement: `fn f(x) = print ".."` does not parse; give the function a block (ran here).

## 3. Not run yet

`std/httpd`, `std/session`, `std/web` in a browser, `std/smtp`, `std/webhook`, `std/s3`, `lume fuzz`, `lume diff-semver`, `lume mcp`, `lume package docker`, the model for F12. Each is run in the phase that needs it, and written here.
