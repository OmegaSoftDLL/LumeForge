# study/

Small Lume programs that were run to learn how Lume 1.3.0 (delivery 2026.52) behaves, before any part of LumeForge is written. They are not the product. What each one showed is in [`../memory/LUME_KNOWLEDGE.md`](../memory/LUME_KNOWLEDGE.md).

| File | What it asks |
|---|---|
| `p1.src` | `std/persist`: how long n rows take to write, open and read |
| `p2.src` | `std/persist`: several programs at once; a program killed while it writes |
| `e1.src` | `std/confine`: what a confined program can do; `std/pq`: a signed chain of hashes |
| `bad.src`, `loop.src`, `good.src` | The programs `e1` confines: one that tries the network and the disk, one that never ends, one that is fine |
| `tg.src`, `w1.src` | One program built native and for `wasm32-wasi`; the second runs the module with `std/wasmrun` |
| `s1.src` | The base of phase 1 in small: `std/httpd` with two workers, `std/session`, data in `std/persist`; one test, two teams |
| `e2.src` | Issue 1: `lume check` and `lume test` inside the box of `std/confine`, the installation given for reading only (answers OK from 2026.52.4 on, on Windows and Linux) |
| `l1.src`, `l2.src` | `lume prove`: a law that says "false" (issue 15) and a law about a function with a bool argument (issue 16) were not decided until 2026.52.4; since then `lume prove` proves them and `lume certify` does not check their proof terms (issue 26) |
| `c1.src` | `lume build --cert` of a program that uses `std/deflate`: two laws of the library are not proven (issue 17) |
| `r1.src` | `std/regex` with a pattern a person typed: one that is not a pattern stops the program, and a slow one has no limit (issue 19) |
| `b1.src` | Braces in a text: the same text cut by a `+` in another place writes one brace less (issue 22) |
| `h1.src` | `std/http` under its strictest policy still tries addresses inside the network (issue 24) |
| `up/` | A project with its own `lume.toml` whose `use lib/m` is found in the folder above it (issue 25) |
| `wrong2.src`, `wrong3.src` | A wrong call with and without a written type: the first is refused, the second passes `lume check` and stops when it runs |

`e1.src` as it is here is the Windows form; on Linux the limits were `{confine_limits(..) with read: [COPY], write: [COPY/build]}`, COPY being a private copy of the Lume installation.