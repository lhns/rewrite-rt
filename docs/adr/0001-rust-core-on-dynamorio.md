# 0001: A Rust runtime on our DynamoRIO fork, with a C ABI for passes

## Status
Proposed, 2026-12-04. Becomes Accepted only if the build gate opens (design, "Decision gate"): gvisor-windows'
`dr-spike` shows DynamoRIO runs inside its sandbox, and the owner decides to build.

## Context
v3compat is a C client on our DynamoRIO fork with an audited list, refusal with status 86 and stress evidence.
gvisor-windows may need a second client (a translated mode) with different passes, and both need the same analysis
of code and data in files (gvisor-windows ADR 0042). Two C clients would duplicate the launcher, exec policy, fork pin,
cache integration and test corpus. Client code runs inside the app's process without libc, on 24 KB stacks, where a
memory error corrupts the app silently.

## Decision
- **On DynamoRIO, not a new translator.** v3compat's ADR 0003 holds: signals, threads, `exec`, self-modifying code and
  the translation cache already work on the fork, with its fixes and stress evidence. Passes are DR clients in all but
  name.
- **Rust for the runtime and new passes**: `no_std` + `alloc` on DR's heap, `panic = abort`, DR TLS fields instead of
  thread-locals, no libc. Ownership rules of DR's IR become types; new code (composition, policy, file parsing of
  untrusted ELF input) gets memory safety where a bug is otherwise a silent wrong result.
- **A C ABI is the only pass boundary** (`rrt_pass_v1`, versioned by size and number). The Rust `Pass` trait generates
  it. Existing C, such as v3compat's expansions and avxemu's helpers, is hosted unchanged; nothing is rewritten to
  move. Passes are composed statically into one client library per product.
- **Host programs use the launcher contract** (argv, environment, exit statuses), not a linked API.

## Consequences
- A Rust toolchain, bindgen output and a C shim for DR's macros join the build; the outer build stays CMake, as DR's
  client build requires.
- Safety covers new code only. The emitted code and the hosted C stay unsafe and are judged by tests: silicon
  references, the stress sets, cache verify mode.
- The pin and the fork's fixes are shared by every product; a fix one product needs moves the pin for all, under
  v3compat ADR 0003's gate.
- Static composition means a new pass needs a new product build, and keeps the cache key and trust simple.
- If the gate does not open, this record is withdrawn and only the standalone analysis crates are extracted.
