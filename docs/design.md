# Design

**Status: design, nothing built.** Decisions here become ADRs when the build gate opens; the first is
[ADR 0001](adr/0001-rust-core-on-dynamorio.md) (Proposed). References to v3compat are to
[lhns/v3compat](https://github.com/lhns/v3compat) at `5bcbe6d`: its plan, ADRs 0001-0011, `docs/allowlist.md`,
`docs/translation-cache.md`, `src/` and `launcher/`.

## Goal

One runtime, many products. A product is the runtime, a set of passes compiled into it, and a launcher. Requirements, in
order (v3compat's, ADR 0001 there): correct first (a refusal beats a guess), complete (libraries, `dlopen`, static and musl,
JIT, `exec` chains), then fast. Passes are optional: a product that does not need one does not contain it.

Non-goals: a new translator; other architectures; Windows-native code (gvisor-windows runs Linux guests, so the runtime
runs as a Linux program there too); static attach or embedding in a running process.

## Decision gate

The runtime pays for itself only with a second consumer. v3compat alone works today as a C client with an audited
list and stress evidence; moving it buys safety for new code, not for what is already tested.

- **Build the runtime** (everything in the tree after `gate-build-decision`) only if gvisor-windows' `dr-spike`
  (node `platform-dynamorio-mode` there) shows that DynamoRIO runs inside the sandbox: its programs (static, dynamic,
  JIT, threads, signals) give the same results as the Linux control, with DR's TLS segment problem solved or solvable
  (below, "gvisor-windows").
- **Otherwise** extract only what stands alone: the unwind-table code/data crate (the rule of gvisor-windows ADR
  0042), the decoder wrapper it needs, and the shared corpus. v3compat stays as it is, on its own pin. Nothing in this
  document then applies beyond the [analysis crates](#analysis-crates) and [testing](#testing).

The owner makes the call (node `gate-build-decision`), on the spike's write-up.

## What this gives over plain DynamoRIO

DynamoRIO plus drmgr already composes several clients' events by priority. What it does not give, and this runtime
would:

- **A safe API** over DR's C client interface: callback contexts that cannot outlive the callback, instruction lists
  that own what is inserted, typed TLS slots, an allocator on DR's heap, and a build that rejects libc, TLS sections and
  instructions above AVX1 (see [safety rules](#safety-rules-inside-dr-callbacks)).
- **Composition rules between passes** beyond drmgr's ordering, for products that combine passes written for different
  products: which pass owns an instruction, which owns operand lowering, raw TLS slots handed out per pass, no register
  or flag live across another pass's code, a block-size budget, one syscall owner, refusal statuses per pass
  ([composition](#composition-rules)).
- **Shared policy**: pass selection per process tree, per-binary learned lists, code/data analysis from unwind tables,
  and the translation-cache key extended to the pass set and the learned lists.
- **One package**: the pinned fork, the launcher, exit statuses, link checks, a CI corpus and the stress sets, maintained
  once instead of per product.

## Architecture

```
            launcher (static, no libc)            host programs: OCI wrapper, gvisor engine
                 │ execs libdynamorio.so with DYNAMORIO_* env (ADR 0009 of v3compat)
                 ▼
   libdynamorio.so (lhns/dynamorio, pinned)  ── libdrmgr.so
                 │ loads the product client
                 ▼
   lib<product>.so  =  rrt-core (Rust)  +  Rust passes  +  C passes (+ avxemu helpers)
                         │
                         ├─ rrt-dr   (safe wrapper)  ── rrt-dr-sys (bindgen + C shim)
                         └─ rrt-pass (Pass trait, C ABI)
   analysis crates (no DR dependency, no_std + alloc): rrt-x86, rrt-unwind, rrt-page-policy, rrt-learned
```

### Crates

| crate | what | `no_std` |
|---|---|---|
| `rrt-dr-sys` | Raw bindings to `dr_api.h`, `drmgr.h` (and `drreg.h`, `drx.h` if adopted) of the pinned fork, from bindgen, plus a C shim (`shim.c`) exporting functions for what bindgen cannot emit: the `INSTR_CREATE_*` / `OPND_CREATE_*` macros and the `static inline` helpers. | yes |
| `rrt-dr` | The safe wrapper ([below](#the-safe-wrapper)). | yes, `alloc` |
| `rrt-pass` | The `Pass` trait, the C ABI (`include/rewrite_rt.h`) and the adapter between them. | yes, `alloc` |
| `rrt-core` | The runtime: `dr_client_main`, event registration, pass dispatch and composition, exec policy, module ranges, stats, exit statuses, cache-key inputs. | yes, `alloc` |
| `rrt-x86` | Decoder wrapper on iced-x86 for offline analysis and differential tests. | yes, `alloc` |
| `rrt-unwind` | `.eh_frame_hdr` / FDE ranges with gimli, and the code/data rule of gvisor-windows ADR 0042. | yes, `alloc` |
| `rrt-page-policy` | Per-page decisions from page facts ([below](#analysis-crates)). | yes, `alloc` |
| `rrt-learned` | Format, reader and writer of per-binary learned lists. | reader yes, writer `std` |
| `passes/*` | `avx2` (C, from v3compat), `syscall-redirect`, `segment` (Rust). | |
| `products/*` | One Rust `staticlib` per product: `rrt-core` plus the product's Rust passes, by Cargo feature. | |

The analysis crates do not depend on DR, so they build and test with plain `cargo test` and can be used by tools and,
through a C ABI, by other languages (open question 4).

**Two decoders, one authority.** Inside callbacks DR's decoder is the authority: the allowlist is keyed on DR opcodes
(v3compat ADR 0008), and the cache, translation and fault paths all decode with DR. iced-x86 is used offline
(analysis of files, learned-list writers, the code/data rule outside DR) and in differential tests against DR's
decoder. A pass never decides what an executed instruction is from iced-x86.

### The safe wrapper

`rrt-dr` maps DR's ownership rules onto types; it adds no policy.

- `Ctx<'cb>`: the drcontext of one callback, `!Send`, valid for the callback's lifetime. Everything allocated from it
  (`Instr`, `InstrList`, operands that own memory) borrows it, so it cannot leak into a global.
- `InstrList<'cb>` and `Instr<'cb>`: inserting an instruction moves it into the list; removing gives it back; an
  unlinked instruction is destroyed on drop. App instructions carry their translation; helpers set the translation
  target of expansions (`instrlist_set_translation_target`), which the signal path needs.
- `Opnd` is `Copy` (it is a plain value in DR). Constructors wrap the shim's macro functions.
- Events are registered through typed functions that generate the `extern "C"` trampolines; a trampoline never unwinds
  (panic = abort, below).
- `TlsField<T>` over `drmgr_register_tls_field`; `RawTls` over `dr_raw_tls_calloc`, for slots code in the cache reads.
- `DrMutex`, `DrRwLock` over DR's locks, with guards; atomics from `core::sync::atomic`.
- `DrAlloc`, the `#[global_allocator]`: `dr_global_alloc`/`dr_global_free`, which take the size, as `GlobalAlloc`
  gives it. DR's heap aligns to the pointer size (`HEAP_ALIGNMENT`, 8 on x86-64); larger alignments over-allocate and
  store the offset in front.
- `log!` over `dr_fprintf(STDERR, ...)` with `core::fmt`; options parsed from the client's `argv`.

What stays `unsafe` and outside the wrapper: emitting code that runs in the cache, which only tests can judge (golden
encodings, `semantic-hw`, the stress sets).

### The plugin interface

A pass is a value implementing `Pass`, or a C struct of function pointers. The C ABI is the single boundary: the Rust
trait is a typed wrapper that generates the same struct, so the runtime has one dispatch path.

```rust
pub trait Pass: Sync + Sized {
    const NAME: &'static str;            // "avx2"; also its option prefix
    fn declare() -> Decl;                // phase, claimed opcodes or operand kinds, raw TLS slots, refusal status
    fn init(cfg: &PassConfig, host: &Host) -> Result<Self, InitError>;
    fn block(&self, b: &mut Block<'_>) -> Emit { Emit::Default }   // app2app, in the pass's phase
    fn syscall(&self, s: &mut Syscall<'_>) -> SysAction { SysAction::Pass }
    fn signal(&self, s: &mut Signal<'_>) -> SigAction { SigAction::Deliver }
    fn module_load(&self, m: &Module<'_>) {}
    fn module_unload(&self, m: &Module<'_>) {}
    fn thread_init(&self, c: &Ctx<'_>) {}
    fn thread_exit(&self, c: &Ctx<'_>) {}
    fn fork_child(&self, c: &Ctx<'_>) {}
    fn exit(&self) {}
}
```

```c
/* include/rewrite_rt.h: what a C or C++ pass implements. size first, so the struct can grow. */
#define RRT_ABI_VERSION 1
typedef struct rrt_pass_v1 {
    uint32_t size, abi_version;
    const char *name, *version;
    rrt_decl_t decl;                         /* phase, claimed opcodes (bitmap over OP_LAST), operand kinds,
                                                raw TLS slots wanted, refusal status */
    void *(*init)(const rrt_host_t *host, const char *const *argv, int argc);   /* NULL: refuse to start */
    bool  (*claims)(void *self, void *dc, instr_t *in);       /* pure: refines the declared set */
    dr_emit_flags_t (*block)(void *self, void *dc, void *tag, instrlist_t *bb, rrt_block_t *blk,
                             bool for_trace, bool translating);
    int   (*syscall_filter)(void *self, void *dc, int sysnum);
    int   (*pre_syscall)(void *self, void *dc, int sysnum);   /* RRT_SYS_PASS | RRT_SYS_SKIP */
    void  (*post_syscall)(void *self, void *dc, int sysnum);
    dr_signal_action_t (*signal)(void *self, void *dc, dr_siginfo_t *info);
    void  (*module_load)(void *self, void *dc, const module_data_t *m, bool loaded);
    void  (*module_unload)(void *self, void *dc, const module_data_t *m);
    void  (*thread_init)(void *self, void *dc), (*thread_exit)(void *self, void *dc), (*fork_child)(void *self, void *dc);
    void  (*exit)(void *self);
} rrt_pass_v1;
/* rrt_host_t gives: this pass's raw TLS base offset and slot count, refuse(dc, bb, instr) with the pass's status,
 * stats counters, log, the block budget left, and the learned list of a module, if any. */
```

C passes use DR's C API directly; the struct only replaces `dr_client_main` and the event registrations. This is how
v3compat's code is hosted unchanged ([migration](#migration-of-v3compats-avx2-code)).

**Composition is static.** A product links its passes into one client library; there is no runtime plugin loading.
Loading `.so` passes would go through DR's private loader, widen the cache's build identity to files chosen at run time,
and add a trust question; it is listed as an open question, not designed.

**Host programs** (the OCI wrapper, the gvisor engine) do not link the runtime. Their interface is the launcher's:
`<product>-run [--] prog args...`, located by its own path, the environment variables below, and the exit statuses.
No in-process embedding: v3compat does not use static attach, and DR's static re-attach has a known AVX-512 defect
(v3compat plan, "Won't fix").

### Composition rules

drmgr orders events; these rules make passes from different products safe to combine. The runtime checks the
declarations at init and refuses to start (stderr message, status 87) on a conflict.

1. **Phases.** The runtime registers one app2app event and runs passes by phase: `audit` (sees every original
   instruction before anything is rewritten and may only refuse it), `lower` (operand rewrites, such as a segment
   operand turned into a plain address), then `expand` (replacing instructions), then `observe` (counters; inserts no
   app-visible change). Within a phase, passes run in the product's fixed order. `avx2`'s allowlist check is an audit:
   today `event_app2app` looks up every app instruction, native ones included, so the audit cannot shrink to the
   opcodes the pass expands.
2. **One owner per instruction.** An `expand` pass declares the DR opcodes it may claim. Two enabled passes may not
   declare the same opcode; `claims()` only narrows within the declaration. A `lower` pass declares operand kinds (for
   example `fs`/`gs` memory operands) and leaves opcodes alone. `syscall`, `int 0x80` and `sysenter` belong to the
   runtime's syscall path, never to an `expand` pass. `cpuid` belongs to the runtime: passes contribute feature bits
   to set or clear (`avx2` sets the v3 bits), and the runtime always hides FSGSBASE, which protects DR's own segment
   (v3compat ADR 0008) whatever passes a product has.
3. **Scratch state.** Raw TLS slots are allocated once by the runtime and handed out per pass in declaration order, so
   the TLS layout (part of the cache key) is a function of the pass set. An expansion saves and restores every
   register and flag it uses around the instruction it replaces, as v3compat's expansions do; nothing it allocates is
   live across another pass's instruction. drreg is used by all passes or by none (open question 6).
4. **Block budget.** DR's fragment limit is 64 KB (a 16-bit size); v3compat caps inline FMA sites per block for that
   reason (`FMA_SITES_PER_BB`). The runtime owns one budget per block; a pass asks for space and falls back (helper call)
   or ends the block early when refused.
5. **Syscalls.** The runtime's exec policy filters first; then passes in order. At most one pass may skip a given
   syscall (`RRT_SYS_SKIP`, with `dr_syscall_set_result`); syscalls DR must see (`clone*`, `execve*`, `mmap` family,
   `rt_sigaction`, `exit*` and the rest DR tracks) cannot be skipped.
6. **Determinism.** A pass's output is a function of the block's bytes, its options and the cache key, the same when
   `translating` is set; no immediate may point at process state that is not an app address or a named routine. This
   is the translation cache's rule (v3compat `docs/translation-cache.md`, "Correctness") and its verify mode checks it.
7. **Refusal statuses.** Each pass that refuses has its own exit status, in one table (below). A refusal never falls
   back to running the original instruction.

### Runtime responsibilities (moved out of v3compat's client)

These are not AVX2-specific and live in `rrt-core`:

- **Exec policy** (`execpolicy.c`, `exec_check.h`): refuse setuid, setgid, file-capability and unjudgeable execs with
  `EPERM`, 32-bit with `ENOEXEC`, follow `execveat`, resolve shebangs, show the app its own executable; uses the fork's
  `dr_syscall_set_exec_file`.
- **Module ranges and stored translations**: blocks outside module images store their translations at emit
  (`DR_EMIT_STORE_TRANSLATIONS`), as v3compat's client does.
- **Undecodable bytes**: the SIGILL rule (refuse bytes DR cannot decode; a decoded `ud2` is the program's own).
- **`cpuid`**, as in rule 2.
- **DR option defaults**, as v3compat's launcher passes them: `-code_api -no_enable_reset -disable_traces
  -no_ignore_syscalls` (v3compat ADRs 0010, 0011; traces off by the owner's decision of 2026-11-27), then the user's
  options; with the cache also `-pcache_dir`, `-pcache_mode`, `-stable_reach` and the verify and stats switches.
- **Stats and audit** switches, per pass.

Exit statuses:

| status | owner | meaning |
|---|---|---|
| 86 | `avx2` | a form off the audited list was executed (v3compat ADR 0001, 0008); also, today, a failed client init and undecodable bytes (below) |
| 87 | launcher, runtime | an exec that cannot run correctly, a pass conflict, or a bad configuration |
| 88 | runtime | translation cache verify mode found a difference |
| 89 | fork | a vfork child was killed holding a DR lock (v3compat plan, "Open items") |
| 90+ | further passes | one each, assigned in this table |

Today v3compat's client also exits 86 when `expand_init` or `exec_policy_init` fails and when the SIGILL rule refuses
undecodable bytes. Exec policy and the SIGILL rule move into the runtime, so the v3compat product keeps 86 for all three
(the product maps runtime refusals to its status); a product without `avx2` uses 87 for init failures and its own
status for undecodable bytes. Open question 11.

### Launcher and configuration

The launcher is v3compat's `launcher/v3compat-run.c` generalised: static, non-PIE, no libc (v3compat ADR 0009). It sets
`DYNAMORIO_EXE_PATH`, `DYNAMORIO_RUNUNDER` and `DYNAMORIO_OPTIONS` and execs `libdynamorio.so`; DR propagates the
options across `execve`, so children run with the same pass set. It stays C at first (it works and is small; a
`no_std` Rust port is optional).

Selection:

- **Build time:** which passes a product contains (Cargo features of the product crate, C pass objects in its link).
- **Process tree:** `RRT_PASSES=avx2,segment` (default: the product's list) becomes the client option `-passes ...`;
  pass options are `-<pass>-<opt>`. Product-specific variables (`V3COMPAT_STATS`, `V3COMPAT_AUDIT`, ...) keep working:
  the product's launcher maps them.
- **Per binary:** learned lists ([below](#analysis-crates)), looked up by build-id at module load. Choosing a different
  pass set per executable inside one tree is not supported in v1 (the cache key is per process; open question 7).
- `RRT_NATIVE=1` (and the product's own, `V3COMPAT_NATIVE=1`) runs the program without DR.

### Translation cache (startup)

Startup is DR's main cost (duckdb `select 42` 5.1 s cold on Ivy Bridge, 2.91 s warm with the cache). The runtime
reuses v3compat's translation cache as it is: the fork's `core/pcache.c`, ADR 0006's rules (read-only cache, trusted
writer such as a build-time training run, byte compare at install, fail closed, verify mode) and the per-image layout
of its 2026-11-17 amendment. No new cache is designed. What changes:

- The key already holds DR's and every private module's build-id, the TLS layout, every option including the client's,
  and CPUID/XCR0 (`compute_key` in `core/pcache.c`). Static composition makes the product library's build-id cover the
  passes and their versions, and `-passes` in the options covers the selection.
- Data that changes translation and is loaded at run time (learned lists) enters the key through the options: the
  launcher passes `-learned-digest <hash of the list set>`. No fork change.
- Each pass obeys composition rule 6; CI runs verify mode over the corpus for every product.

### DynamoRIO fork and pin

- Pin: `lhns/dynamorio` at `b4264d09` (#41) on the fix line `rebase-master-20261110`, the commit v3compat pins and the
  one its stress evidence is for. The line's head (`3acfae00`, #42-#49) is not yet gated.
- `pcache-phase2-rebase` is stale (0 commits ahead of the fix line, 51 behind): the cache was merged into the fix line
  (#16), so it needs no separate pin.
- Fixes flow as v3compat's ADR 0003 and its amendment say: a PR to the fork on the fix line, rebased onto upstream
  master as flat commits; nothing upstream. The pin moves only after lab, stress and DR-suite runs match the previous
  pin. Once v3compat ships from this runtime there is one pin, here; until then the two pins must be equal
  (open question 2: who owns the gate).
- Licences: DR core, drmgr, drreg and drx are BSD; drutil, drwrap and drsyscall are LGPL 2.1 and are never statically
  linked.

### avxemu

The `avx2` pass wraps lhns/avxemu's helpers; it does not rewrite them. avxemu stays pinned (`dbfac736c` today), built
by its own `cmake/helpers.cmake` into `libavxemu_helpers.a` (freestanding, AVX1 ceiling, contract in
`src/avxemu_helpers.h`), checked by its `test/check-helpers-lib.sh`, and its semantic suite (`test/spec`, recorded
references) runs under the product as `semantic-hw` does today. CC0.

## Safety rules inside DR callbacks

Code in a client runs inside the app's process on DR's stacks, with the app's libc possibly mid-call. The rules:

1. **`no_std` + `alloc`.** No `std` in anything linked into the client. Allocation goes to DR's heap through `DrAlloc`.
   Allocation failure aborts.
2. **`panic = abort`**, and the `#[panic_handler]` prints the message with `dr_fprintf` and calls
   `dr_abort()`. No unwinding tables are needed; no panic crosses the C ABI.
3. **No thread-locals.** `#[thread_local]` and anything using `%fs`-based TLS would read the app's thread pointer. Use
   `TlsField` (drmgr TLS fields) or `RawTls`. The link check rejects `.tdata`/`.tbss` and `__tls_get_addr`.
4. **No libc in callbacks.** The client links with `-nostdlib`, as v3compat's does; `memcpy`/`memset` resolve to
   DR's own routines (`core/arch/x86/memfuncs.asm`), as for v3compat's `-nostdlib` client today (that they resolve
   from libdynamorio's exports at the pin is inferred from v3compat linking, not read in the fork). The link check allows only undefined symbols exported by `libdynamorio.so` and the DR
   extensions in use. A C or C++ pass that needs libc must say so in its declaration and is then loaded through DR's
   private loader (its own libc copy); no pass in this design does, and v3compat's `-persist` failure
   (`undefined symbol __memcpy_chk`) shows why it is avoided.
5. **Stack.** DR's per-thread stack is 24 KB (`-stack_size`). No recursion on input-controlled depth, no large arrays
   on the stack; big buffers come from the heap or `TlsField`. CI reports the largest frames (open question 8).
6. **SIMD and lean paths.** Rust code runs only in DR events and in full clean calls (DR saves the app's SIMD state).
   Lean helper paths that skip the mcontext save, like v3compat's raw-TLS frame helpers and avxemu's helpers, stay C or
   assembly with an explicit register contract.
7. **CPU baseline.** Everything in a shipped ELF runs on AVX1 CPUs: Rust is built for plain `x86-64` with no AVX2,
   FMA, BMI or LZCNT target features, C with avxemu's flags. A CI scan of every shipped ELF rejects instructions above
   AVX1, like avxemu's `check-helpers-lib.sh`.
8. **Signal events** run with app state captured; they do not allocate or take blocking locks (v3compat's SIGILL check
   decodes into a stack `instr_t`, which is the pattern).
9. **Global state** is initialised once in `dr_client_main` before events are registered, and is read-only afterwards
   or behind DR locks or atomics.

## Threads, signals, fork and exec

Inherited from DR and the fork, not redone:

- **Threads.** Events run concurrently on any app thread; per-thread state lives in TLS fields; thread init/exit
  events are forwarded to passes.
- **Signals.** DR delivers app signals at safe points and translates cache PCs back to app PCs through the rebuilt
  block (`translating = true`) or stored translations, which is why rule 6 and translation targets matter. The fork's
  signal fixes up to #41 (delayed kills, restarts, thread start, pending signals) are in the pin; #42-#49 come with the next gated pin move.
- **fork and vfork.** DR handles the child; passes get `fork_child`. The fork's vfork fixes and the status-89 limit
  apply unchanged.
- **exec.** DR follows `execve` with the propagated options; the runtime's exec policy judges each exec on an opened
  descriptor (`dr_syscall_set_exec_file`), as v3compat's ADR 0009 amendments describe.
- **Every syscall leaves the cache** (`-no_ignore_syscalls`), so retired fragments are freed while threads wait.

## Build and release

- **Toolchain.** Rust stable, pinned in `rust-toolchain.toml`; target `x86_64-unknown-linux-gnu`. C11 and CMake 3.18+,
  as v3compat needs today.
- **Outer build: CMake**, because DR's supported client build is CMake (`configure_DynamoRIO_client`,
  `use_DynamoRIO_extension`). CMake fetches and builds the pinned fork (v3compat's `cmake/FetchDynamoRIO.cmake`
  pattern, cached), builds avxemu's archive, builds each product's Rust `staticlib` through Corrosion, and links it with
  the C passes into the product `.so`. One Rust `staticlib` per client library, so `core`/`alloc` appear once.
- **Bindings** are generated by bindgen from the pinned fork's headers and committed; a CI job regenerates them and fails
  on a difference, as v3compat does for its allowlist. Builds then need no libclang.
- **Release**: one tarball per product (`<product>-<version>-linux-x86_64.tar.gz` and `.sha256`), the layout of
  v3compat's: `bin/<product>-run`, `libexec/<product>/` with the client, `libdrmgr.so` and DR, licences. A tag builds
  it in CI. The release job checks that every ELF needs nothing outside the bundle, the link rules above and the AVX1
  scan.
- **CI on Linux** (GitHub runners): build, `cargo test` of the analysis crates, bindings freshness, link checks, the
  corpus under each product, verify mode of the cache, and the gates listed under migration. Stress sets and Ivy Bridge
  runs stay in v3compat's lab, triggered per pin or per release.

## Testing

### Shared corpus

`corpus/`: small programs and recipes, each with the expected result per product. Large third-party binaries are
fetched by digest, not vendored.

| case | from | checks |
|---|---|---|
| `jitdata` | gvisor-windows `test/guests/jitdata.c` | data next to code in anonymous executable memory, with and without `rx` |
| OpenSSL 3.3 libcrypto (Alpine 3.20) | gvisor-windows results 3n | P-256 table and ChaCha20 constants in `.text`; known answers and textcmp |
| `texttable` | gvisor-windows runsctest | random table in `.text` with `syscall` and `%fs` look-alikes |
| `clone3`, `muslcxx` | gvisor-windows runsctest | real syscalls outside FDEs; static musl without unwind tables |
| JIT: Java, javac, Node | v3compat labs | code generation, unmapping, `-no_ignore_syscalls` |
| packed static binary (UPX) | gvisor-windows `dr-spike` | unpacker writing and running code |
| `regstress`, signal tests, `seq_rwx`, `jitgrowth`, exec tests | v3compat `test/` | registers and flags under signals, self-modifying code, growth, exec rules |

The code/data cases have two oracles: the file's bytes as the process reads them (nothing a static patcher changes in a
table), and known answers.

### Per pass and per product

- **IR tests in DR standalone mode** (`dr_standalone_init`, as v3compat's allowlist tools do): bytes in, pass applied,
  encoded bytes compared with golden files.
- **Composition tests**: conflicting declarations refuse to start; a `lower` + `expand` pair on segment-prefixed AVX2
  forms.
- **avx2**: everything v3compat runs now (next section).
- **analysis**: unit tests and fuzzers (`cargo fuzz`) for the FDE parser and the data rule, with gvisor-windows' cases
  (all 506 real syscalls outside FDEs in ld-musl and Debian 12 libc are code; all 229 sites in libcrypto 3.3's gaps
  are data), and iced-x86 against DR's decoder over the allowlist's forms.

## Migration of v3compat's avx2 code

Only after the gate opens. Each step ends at a gate; a step that fails it stops the migration, and v3compat keeps
shipping its C client meanwhile.

The gate set, "v3compat gates" below: emitted blocks equal to v3compat's client's at the same fork pin over duckdb,
Node, javac and the corpus, after normalising what legitimately differs between the two builds (offsets of helpers in
the client library, raw TLS offsets). Both write cache entries in writer mode; `test/pcache_tool.py diff` today refuses
files whose keys differ and compares only two layouts of one build, so it needs a cross-build mode that ignores the key
and normalises those value records (tool work, part of the step). Then: `semantic-hw` and `semantic-hw-full`; `allowlist-check` and `test/sem/refused.txt` exact;
status 86 on a form off the list and the `V3COMPAT_AUDIT` listing; exec tests (87, `EPERM`, `ENOEXEC`); duckdb output
hashes; the stress set with counts no worse than v3compat's README at its pin (duckdb 0 of 240, signal stress 0 of
1,300, `regstress` 0 of 1,020, the short loop 0 of 4,500); cache verify mode clean.

1. **Runtime without passes.** `rrt-core` with an empty pass set, compared cell by cell with DR alone and v3compat's
   empty client (`lab/nullclient`) on the stress cells those run (`regstress` 0 of 1,020 on DR alone; the signal
   stress), not with the client's counts: `regstress ... fmajit sig` fails about 10% on DR alone and on the empty
   client (plan, `fork-fmajit-bare`) and is a client-only cell. Startup within noise of the empty client.
2. **Host the avx2 code unchanged.** `client.c`'s block loop, `expand.c`, `allow.c`, `allowlist.inc`, `str.h` and the
   avxemu archive become the C pass `avx2` behind `rrt_pass_v1`; `execpolicy.c`, the module ranges and the SIGILL rule
   move into `rrt-core` (C first, linked into the product). Gate: v3compat gates.
3. **Move the generator and evidence.** `test/allow/` (gen.py, regen.sh, policy.tsv), `docs/allowlist.md` and the
   semantic suite wiring move with the pass (open question 3: where the pass lives). Gate: `gen.py build` from the
   committed evidence reproduces `allowlist.inc` byte for byte, and `allowlist-check` passes. A full `regen.sh` needs
   an Ivy Bridge host and CI's AVX2 probe artifact; it is rerun only when DR or XED changes (ADR 0008).
4. **v3compat ships from the runtime.** v3compat's CMake pins rewrite-rt as it pins avxemu, and builds the `v3compat`
   product; the launcher keeps the name `v3compat-run` and every `V3COMPAT_*` variable. Gate: v3compat gates on AVX2
   runners and the Ivy Bridge A/B, then a release.
5. **Optional Rust ports**, one piece at a time, each with the v3compat gates: exec policy first (security relevant,
   small, well tested), then `classify` and the allowlist lookup. `expand.c` stays C unless a reason appears: it is
   1,779 lines of DR IR built from macros, tested by silicon references, and gains little from a port.

## gvisor-windows

Only if the spike works. The spike runs DR's Linux release and `v3compat-run` as guest programs inside the engine,
with a Linux control. Known blocker: DR's x86-64 TLS uses `%gs` (`arch_prctl(ARCH_SET_GS)` in
`core/unix/tls_linux_x86.c`), while in winstub's stub processes `%gs` stays the Windows TEB and only the `%fs` base
is applied (`test/spikes/dr/gsprobe.c`).

What a pass can and cannot do there:

- **Cannot:** change DR's own `%gs` use or the syscalls in DR's own code and generated code. Those are DR core: a fork
  change (DR's TLS on another segment or without a segment) or an engine change (winstub applying a `%gs` base, or
  trapping DR's sites). The spike has to say which.
- **`syscall-redirect` (Rust)**: app syscalls already end blocks and go through DR's dispatch; this pass makes the
  route explicit. Default `direct`: DR performs the syscall, which reaches the host kernel on Linux and the Sentry inside
  gVisor (DR is an ordinary guest there). Optional `gate`: for syscalls DR does not track, the pass performs the call
  through one gate the engine recognises and skips DR's, so no syscall instruction runs at an address the engine has
  not vetted. Whether `gate` is needed depends on how the engine handles DR's own sites.
- **`segment` (Rust, `lower` phase)**: rewrites app `%gs`-relative operands (and `%fs` if DR's TLS moves there) into
  plain addresses from a base the runtime keeps, if the spike's answer needs app-segment work in the client.
- **What the engine gains:** the app's code runs only from DR's cache, so app bytes are never patched and data in
  `.text` (ADR 0042's problem) cannot be corrupted; DR decodes only executed paths.
- **Consumption:** the engine runs `<product>-run` as a guest program, as the spike runs `v3compat-run`; the product
  tarball is placed in the guest's filesystem by the engine. No engine code links the runtime.

## Analysis crates

- **`rrt-unwind`**: reads `.eh_frame_hdr` and the FDEs of an ELF file and returns the bytes of executable sections no
  FDE covers, without gaps under 16 bytes and padding; implements the "looks like data" test (at least 2 non-compiled
  instructions within 128 bytes on each side, clipped to the gap and the mapped piece) and the off-switches of ADR 0042
  (Go binaries, unusual encodings, FDE coverage under half, no `PT_GNU_EH_FRAME`), each with a reason. Read cap and
  cache per file identity as there.
- **`rrt-x86`**: iced-x86 with the decoding settings both consumers need (64-bit, the instruction classes the data
  test uses), so the rule is defined once.
- **`rrt-page-policy`**: a decision per page, made lazily when the page is first mapped executable or first executed,
  from the page's facts (file-backed or anonymous, ever writable, FDE coverage, data ranges, learned-list entries) to a
  handling class: `trusted-code`, `code-with-data` (only executed paths may be touched), `writable-code` (JIT:
  translate, never cache), `refuse`. Each consumer maps classes to its mechanism: the runtime to cache eligibility and
  stored translations, winstub to patch, leave or fault.
- **`rrt-learned`**: per-binary lists keyed by build-id (fallback: header hash, as the cache does): facts learned by a
  trusted writer (training run, offline analysis), such as gaps proven data, sites proven code, refused forms seen.
  Read-only at run time, checksummed, fail closed, same trust model as the translation cache (ADR 0006 of v3compat):
  a list is only as trusted as the run that wrote it.

## Open questions for the owner

1. **The gate.** Is "DR runs in the sandbox" the right bar to build the runtime, and who reads the spike's result?
   If the spike fails, is extracting `rrt-unwind`, `rrt-x86` and the corpus still wanted?
2. **The fork pin.** One pin owned here once v3compat ships from the runtime; until then, who runs ADR 0003's gate when
   a fix is needed by one consumer only? Does gvisor-windows' translated mode need the same fix line, or may it pin a
   newer commit? With one pin, a move for the gVisor product drags `avx2`'s evidence along: ADR 0008 makes a DR bump
   rerun the allowlist regen (Ivy Bridge and AVX2 hardware), and CI fails until then.
3. **Where the avx2 pass lives.** In this repo (`passes/avx2`, with its generator and evidence) or in v3compat, which
   would then pin this runtime as a library? v3compat's ADRs, plan and labs stay in v3compat either way.
4. **Go consumers.** winstub and `pkg/sentry/mm/elfdata` are Go. Should the engine call `rrt-unwind` through a C ABI
   (cgo, a Rust toolchain in the engine's build), or should the rule stay duplicated in Go with only the corpus and
   expected results shared?
5. **Plugin loading.** Static composition only, or are third-party passes loaded at run time wanted (trust, cache key)?
6. **drreg.** v3compat's expansions manage registers themselves. Adopt drreg for new passes (all passes, then), or
   keep the save/restore rule?
7. **Per-executable pass sets** inside one process tree (a child exec'd with other passes): needed?
8. **Stack checks.** Is a CI report of frame sizes enough, or should builds fail above a limit (needs nightly
   `-Z emit-stack-sizes` or a binary scan)?
9. **Corrosion and Rust in the build.** Acceptable as new build dependencies of v3compat's release (Rust toolchain,
   Corrosion), or should the product `.so` be linked by a plain CMake custom command?
10. **Licence** of this repo (v3compat is Apache-2.0).
11. **Exit statuses** 87-89 shared across products: keep v3compat's numbers for every product? And is the mapping
    above right (v3compat keeps 86 for init failures and undecodable bytes; other products use 87 and their own)?
