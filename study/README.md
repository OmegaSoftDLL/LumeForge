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
| `c2.src` | Issue 17 again: a program that only asks for a page with `std/http` has its certificate refused for the two laws of `std/deflate` |
| `r2.src` | Issue 19 again: six patterns with no backreference whose search doubles with each letter, and seven texts that are not patterns |
| `b2.src` | Issue 22 again: nineteen texts with braces, whole and cut by a `+`, and what each writes |
| `p3.src` | Issue 21: seven true laws of seven shapes; the three that are not proven get the same line, with no reason |
| `e5.src` | Issue 27: a folder given to a confined program in `write:`; granted on Linux, and on Windows from 2026.52.6 on |
| `e6.src` | Issue 31: how long a folder given in `write:` stays writable: for the run on Linux, for the box on Windows |
| `n1.src` | Issue 28: a name error in a file that uses `std/tls` is reported at a file of the installation |
| `t1.src` | Issue 30: a text given to a parameter written `int` answers T0604 on 2026.52.6 where it answered T2001 |
| `h2.src` | The policy `"https+public"` of `std/http` (2026.52.6, issue 24 answered): sixteen addresses that lead inside, none connected |
| `o1.src`, `o2.src`, `o3.src` | Issue 32: one function that fills a list with `push` in a loop; 8 lines take 12 s in one pass of `lume check`, 16 under an `if` are never answered (`lume check study/o2.src` is killed after 120 s), and the same lines by comprehension take milliseconds |
| `d1.src` | Issue 33: what `httpd_openapi` says of a service that answers a list, reads a form, answers 201 and has a page; given to `lume new client` the list becomes `int`, the POST has no payload and the page gets a function |
| `typed/` (`lume.toml`, `y1.src`, `d1.json`, `y2_client.src`) | Issue 34: a small project with `[check] typed = "public"`; `lume check` refuses the client `lume new client` wrote (`y2_client.src`) and every function of `y1.src` that takes a request, a table or a JSON value, but for the one typed with a record of our own |
| `u1.src` | Issue 35: a type name that no one declared (`Persn` for `Person`); `lume check` says OK, the function typed with it takes any record and its `str` result prints 7 |
| `m1.src`, `m2.src` | Issue 36: a type error told at the wrong place: at `persist.src:188` of the installation for a mistake in `m1.src`, and at the declaration of the type for a record with a member missing in `m2.src` |
| `m3.src` | Issue 36, third case: a wrong argument in a statement of the file is told at the line where the function is declared, and a second wrong call is not told |
| `x1.src` | Issue 39: a parameter called `secret` makes `lume check` refuse a function (C0009); the same value in a record or a `let` passes |
| `x2.src` | Issue 37: a text returned by `str_trim` is taken by a parameter written `int`; the program runs |
| `x3.src` | Issue 38: `count`, `ord_at` and `slice` accept an `int`; the program stops when it runs |
| `y1.src` | Issue 40: the wrong program of `lume explain T0001` gives T0604 |
| `y2.src` | Issue 41: `std/gc_proof`, listed as tested, cannot be used |
| `y3.src` | Issue 42: the first `lume check` of a program that uses `std/embed_c` takes minutes |
| `f1.src` | Issue 43: `lume fuzz` finds a condition written as nested `if`s and not the same one as a chain of `and` |
| `l3.src` | Issue 44: a law about `a or b` is proven and its term is not checked |
| `w3.src` | Issue 48: no random bytes on `wasm32-wasi` |
| `v2.src` | Issue 53: a promise false for every text is left undecided by `lume prove` |
| `z1.src` | Issue 54: what the browser gives for a new passkey is not what `std/webauthn` takes |
| `z2.src` | Issue 55: a page of `std/web` stops in `lume test --target=wasm32-web-dom`, which runs in Node |
| `z3.src` | Issue 56: a `cell[int]` where `int` is asked, and `int` where `cell[int]` is asked, pass `lume check`; the program stops when it runs |
| `cases.txt` | The gaps given to LumeForge itself: issue, program, command, what is expected once the gap is answered, code and text of the failure |
| `w4.src` | Issue 52: the client `lume new client` writes, used in a page |
| `b3.src` | Issue 50: a box that is not closed leaves its row in the access list of the folder (Windows) |
| `g2.src` | Issue 47: the status of a confined program is its code times 256 |
| `w2.src` | Issue 46: SHA-512 is refused on the WebAssembly targets, where SHA-256 builds |
| `g1.src` | Issue 45: `gunzip_str_max` stops the program where its help says it answers `ok 0` |
| `k1.src` | Issue 29: a `std/persist` table changed by a confined program in its own box; done on Linux, refused at the lock file on Windows |
| `h1.src` | `std/http` under its strictest policy still tries addresses inside the network (issue 24) |
| `up/` | A project with its own `lume.toml` whose `use lib/m` is found in the folder above it (issue 25) |
| `wrong2.src`, `wrong3.src` | A wrong call with and without a written type: the first is refused, the second passes `lume check` and stops when it runs |

`e1.src` as it is here is the Windows form; on Linux the limits were `{confine_limits(..) with read: [COPY], write: [COPY/build]}`, COPY being a private copy of the Lume installation.