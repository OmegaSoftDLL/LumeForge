# 06 — Security

LumeForge compiles and runs programs written by strangers. That is the main threat, and it shapes the architecture.

| Threat | Answer |
|---|---|
| A case attacks the machine that runs it (reads files, opens connections, never ends, fills the disk) | Only `runner` runs cases, inside `std/confine`: no network, a scratch folder, limits of time (`os_run_capture_timeout`), memory and output size. Runners are separate machines without the data and without secrets of `api`; a runner's token is good for one job |
| A case attacks at compile time (`comptime`, macros) | Compiling is treated exactly as running: same confinement |
| One tenant reads another's rows | A folder of tables per tenant; tenant data is reached only through a handle that `auth` makes from a session; no path or tenant number comes from a request. A test with two tenants tries every route with the other's numbers |
| The data files are read or changed from outside the program | They belong to the user of `api`, on a volume only it mounts; every record carries a hash, so damage is found. A person with the disk can still read them: encryption at rest is the volume's |
| One tenant reads another's logs or archives | Object names start with the tenant; `blob` takes the tenant from the session, never from the request |
| A stolen session or token | Sessions signed with rotating keys; tokens stored as hashes, with scopes and expiry; TOTP (its key is in the data files, as readable as they are) and passkeys later; every sensitive action in `audit_event` |
| Forged webhook (Stripe, GitHub) | Signature checked by `std/webhook` before the body is read as JSON |
| Text typed by a person shown as page code | `std/html` and `std/web` treat it as text; a content security policy from `html_csp` |
| A secret in a log | `std/redact` on every log line; compiler output of a case is stored as the tenant's data, not logged |
| A verdict changed to hide a regression, also by who runs the service | No route writes verdicts; the rule is proven; every verdict is in a chain of hashes with a signed head, checked offline by `lumeforge verify` |
| A mutant or a program a model wrote does harm | They are cases like any other: only `runner` runs them, confined |
| The key of the model leaks | It is a secret of `api`; the runner never sees it; calls to the model leave from `api` |
| A delivery of Lume that is not the real one | A runner checks `MANIFEST.sha256` of the delivery before using it |
| Too many runs from one tenant | Limits per plan, counted with the tenant locked; a queue per tenant so that one cannot starve the others |

## Rules

1. No secret and no mock in the code or in these files.
2. Settings come from the environment or a vault through `std/config`; a missing one stops the program at start with its name.
3. TLS everywhere outside one machine; the hybrid post-quantum key exchange of Lume's TLS where both sides have it.
4. `lume audit unsafe` over LumeForge must answer that there is none.
5. A `confine` that cannot be set up (a system without the support) makes the runner refuse the job. It never runs unconfined.

Open: how strong `std/confine` is on each system has to be measured before a stranger's code is accepted (phase 2 "done when"). Until then only the owner's tenants may add cases.
