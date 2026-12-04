# Roadmap

Everything between the GENERATED markers is rebuilt from `roadmap/nodes.yaml`; edit that file, not the regions. Text outside the markers is kept.

Nothing past `gate-build-decision` is built unless the owner opens that gate, which waits on gvisor-windows' DynamoRIO spike ([design](design.md#decision-gate)). The analysis track and the corpus are useful either way.

## Legend

<!-- BEGIN GENERATED: legend -->
```mermaid
flowchart TB
    %% legend
    subgraph lg_g0["Done: colour is the rating"]
        direction LR
        lg_s0["✔ very successful"]
        lg_s1["✔ successful, or fixed"]
        lg_s2["✔ mixed"]
        lg_s3["✔ bad (regression)"]
        lg_s4["✔ done, not rated"]
    end
    subgraph lg_g1["Closed"]
        direction LR
        lg_s5["✖ dead end"]
        lg_s6["↷ superseded"]
    end
    subgraph lg_g2["Open: colour is the state"]
        direction LR
        lg_s7["▶ in progress"]
        lg_s8["⏳ built, waiting"]
        lg_s9["○ next"]
        lg_s10["⛔ blocked"]
        lg_s11["⏸ parked"]
    end
    subgraph lg_shape["Shape: kind"]
        direction LR
        lg_k0["○ change"]
        lg_k1[/"○ spike"/]
        lg_k2{{"○ decision (open, not<br/>drawn)"}}
        lg_k3{{"✔ decision (decided)"}}
    end
    subgraph lg_edge["Arrow (in the trees every arrow points down, forward in time)"]
        direction LR
        lg_e0a["prerequisite"]
        lg_e0b["depends on it"]
        lg_e1a["old design"]
        lg_e1b["replaced by"]
        lg_e2a["rated node"]
        lg_e2b["qualified by a later finding"]
    end
    lg_g0 ~~~ lg_g1 ~~~ lg_g2 ~~~ lg_shape ~~~ lg_edge
    lg_e0a --> lg_e0b
    lg_e1a -.-> lg_e1b
    lg_e2a -.-> lg_e2b
    linkStyle 6 stroke:#e69500,stroke-width:3px,stroke-dasharray:2 3
    classDef vsucc fill:#2e9e4f,stroke:#1b6b34,color:#fff
    classDef succ fill:#bfe8c8,stroke:#2e9e4f,color:#111
    classDef mixed fill:#ffd37a,stroke:#c98a00,color:#111
    classDef bad fill:#f28b82,stroke:#b3261e,color:#111
    classDef dead fill:#e6e6e6,stroke:#777,stroke-dasharray:5 5,color:#555
    classDef inprog fill:#a8cdf5,stroke:#1f6fc5,color:#111
    classDef next fill:#fff,stroke:#333,color:#111
    classDef blocked fill:#fff,stroke:#b3261e,stroke-dasharray:2 2,color:#111
    classDef parked fill:#f3f3f3,stroke:#999,color:#555
    classDef unrated fill:#fff,stroke:#333,stroke-dasharray:1 3,color:#111
    classDef gate fill:#d9c2f0,stroke:#7b3fb5,color:#111
    classDef decided fill:#ece0f7,stroke:#7b3fb5,stroke-dasharray:2 2,color:#111
    classDef finding fill:#ffe0b2,stroke:#d84315,stroke-width:2px,color:#111
    classDef waiting fill:#e3f2fd,stroke:#1f6fc5,stroke-dasharray:5 5,color:#111
    class lg_s0 vsucc
    class lg_s1 succ
    class lg_s2 mixed
    class lg_s3 bad
    class lg_s4 unrated
    class lg_s5,lg_s6 dead
    class lg_s7 inprog
    class lg_s8 waiting
    class lg_s9,lg_k0,lg_k1,lg_e0a,lg_e0b,lg_e1a,lg_e1b,lg_e2a,lg_e2b next
    class lg_s10 blocked
    class lg_s11 parked
    class lg_k2 gate
    class lg_k3 decided
```

Owner calls are the purple shape. A decided owner call is drawn; an open one is not, and is listed under *Waiting on the owner*. The prefix on an overview box is its track. A prerequisite implied by a longer chain is not drawn; the node tables keep every edge.
<!-- END GENERATED: legend -->

## Ratings

<!-- BEGIN GENERATED: ratings -->
No node carries a rating yet.
<!-- END GENERATED: ratings -->

## Overview

<!-- BEGIN GENERATED: overview -->
```mermaid
flowchart TB
    subgraph bd_0["Now (in progress)"]
        gate_dr_spike[/"gate · ▶ DynamoRIO<br/>inside the gVisor<br/>sandbox"/]
    end
    subgraph bd_1["Next"]
        analysis_corpus["analysis · ○ Shared<br/>test corpus"]
    end
    subgraph bd_2["Later (blocked or parked)"]
        analysis_unwind_ranges["analysis · ⛔ Code and<br/>data from unwind<br/>tables"]
        dr_safe_layer["dr · ⛔ Safe wrapper<br/>over DynamoRIO"]
        core_plugin_api["core · ⛔ Pass<br/>interface and C ABI"]
        core_runtime["core · ⛔ Runtime with<br/>no passes"]
        pass_avx2_hosted["pass · ⛔ AVX2 code<br/>hosted unchanged"]
        pass_v3compat_switch["pass · ⛔ v3compat<br/>ships from the runtime"]
        pass_syscall_redirect["pass · ⛔ Syscall<br/>redirect pass"]
        ops_gvisor_translated["ops · ⛔ Translated<br/>mode in gvisor-windows"]
    end
    gate_dr_spike ~~~ analysis_corpus
    analysis_corpus ~~~ analysis_unwind_ranges
    analysis_corpus ~~~ dr_safe_layer
    analysis_unwind_ranges ~~~ core_plugin_api
    dr_safe_layer ~~~ core_plugin_api
    core_plugin_api ~~~ core_runtime
    core_runtime ~~~ pass_avx2_hosted
    pass_avx2_hosted ~~~ pass_v3compat_switch
    pass_avx2_hosted ~~~ pass_syscall_redirect
    pass_v3compat_switch ~~~ ops_gvisor_translated
    pass_syscall_redirect ~~~ ops_gvisor_translated
    analysis_corpus --> analysis_unwind_ranges
    dr_safe_layer --> core_plugin_api
    core_plugin_api --> core_runtime
    core_runtime --> pass_avx2_hosted
    pass_avx2_hosted --> pass_v3compat_switch
    core_runtime --> pass_syscall_redirect
    pass_syscall_redirect --> ops_gvisor_translated
    classDef vsucc fill:#2e9e4f,stroke:#1b6b34,color:#fff
    classDef succ fill:#bfe8c8,stroke:#2e9e4f,color:#111
    classDef mixed fill:#ffd37a,stroke:#c98a00,color:#111
    classDef bad fill:#f28b82,stroke:#b3261e,color:#111
    classDef dead fill:#e6e6e6,stroke:#777,stroke-dasharray:5 5,color:#555
    classDef inprog fill:#a8cdf5,stroke:#1f6fc5,color:#111
    classDef next fill:#fff,stroke:#333,color:#111
    classDef blocked fill:#fff,stroke:#b3261e,stroke-dasharray:2 2,color:#111
    classDef parked fill:#f3f3f3,stroke:#999,color:#555
    classDef unrated fill:#fff,stroke:#333,stroke-dasharray:1 3,color:#111
    classDef gate fill:#d9c2f0,stroke:#7b3fb5,color:#111
    classDef decided fill:#ece0f7,stroke:#7b3fb5,stroke-dasharray:2 2,color:#111
    classDef finding fill:#ffe0b2,stroke:#d84315,stroke-width:2px,color:#111
    classDef waiting fill:#e3f2fd,stroke:#1f6fc5,stroke-dasharray:5 5,color:#111
    class gate_dr_spike inprog
    class analysis_unwind_ranges,dr_safe_layer,core_plugin_api,core_runtime,pass_avx2_hosted,pass_v3compat_switch,pass_syscall_redirect,ops_gvisor_translated blocked
    class analysis_corpus next
```
<!-- END GENERATED: overview -->

## In plain words

<!-- BEGIN GENERATED: plain-words -->
| title | status | in plain words |
|---|---|---|
| DynamoRIO inside the gVisor sandbox | ▶ in progress | Runs DynamoRIO and v3compat-run as guest programs inside gvisor-windows, against a Linux control; first question is DynamoRIO's %gs TLS against the Windows TEB in the stub processes. |
| Owner reviews this design | ○ next | The owner answers the open questions in docs/design.md (pin ownership, where the avx2 pass lives, Go consumers, plugin loading, licence). |
| Build the runtime or not | ⛔ blocked | Build the runtime only if DynamoRIO runs in the sandbox, giving it a second consumer; otherwise extract only the standalone crates and leave v3compat as it is. |
| Shared x86 decoder wrapper | ○ next | One place that decodes x86-64 bytes with iced-x86 the way the code/data rule needs, for tools and tests (never for executed code inside DynamoRIO). |
| Code and data from unwind tables | ⛔ blocked | Finds which bytes of a file's executable sections no unwind entry covers and whether a site there looks like data, as gvisor-windows ADR 0042 does in Go. |
| Shared test corpus | ○ next | Small programs that break naive rewriters (data in code, OpenSSL tables in .text, JIT, unpackers, syscalls outside unwind info), with expected results, built in CI. |
| Go engine use of crates | ○ next | gvisor-windows' patcher is Go: call the Rust crate through a C ABI, or keep the rule in Go and share only the corpus. |
| Lazy per-page policy | ⛔ blocked | Decides once per page, when it is first mapped or run, how it is handled: trusted code, code with data, writable code, or refused. |
| Per-binary learned lists | ⛔ blocked | Facts a trusted run learned about a binary (data gaps, real code sites, refused forms), stored by build-id and read-only at run time. |
| Raw bindings to the fork | ⛔ blocked | Rust declarations generated from the pinned DynamoRIO headers, plus a small C file exposing its instruction-building macros as functions. |
| Safe wrapper over DynamoRIO | ⛔ blocked | Types that keep DynamoRIO's ownership rules (callback contexts, instruction lists, TLS slots, its heap) so a pass cannot misuse them. |
| Pass interface and C ABI | ⛔ blocked | The contract a pass implements, in Rust or C, and the composition rules the runtime checks when several passes are combined. |
| Runtime with no passes | ⛔ blocked | The runtime with exec policy and DynamoRIO defaults but no passes, proven as stable as DynamoRIO alone. |
| Shared static launcher | ⛔ blocked | v3compat's libc-free launcher, generalised so each product gets its own named launcher and environment variables. |
| Cache key covers the pass set | ⛔ blocked | The existing translation cache keeps working with several passes: the selection and learned lists are part of its key. |
| Where the AVX2 pass lives | ○ next | Move v3compat's emulation code, allowlist generator and evidence into this repo, or keep them in v3compat and use the runtime as a library. |
| AVX2 code hosted unchanged | ⛔ blocked | v3compat's C emulation runs as a pass of the runtime without changes, producing the same translated code. |
| v3compat ships from the runtime | ⛔ blocked | v3compat's release is built from this runtime, with the same launcher name, variables and results. |
| Port AVX2 pass parts to Rust | ⏸ parked | Optional: move exec policy, then instruction classification and the allowlist lookup, to Rust one piece at a time. |
| Syscall redirect pass | ⛔ blocked | Every app syscall leaves translated code and reaches the kernel (or, inside gVisor, the Sentry) through one route the engine can vet. |
| Segment pass for gVisor | ⛔ blocked | Rewrites the app's segment-relative memory operands if the spike shows the sandbox needs it; DynamoRIO's own segment use is a fork or engine matter. |
| Linux CI and link checks | ⛔ blocked | CI that builds against the pinned fork and rejects shipped code that uses libc, thread-locals or instructions above AVX1. |
| Product release tarball | ⛔ blocked | A tag builds one self-contained tarball per product, as v3compat's release does today. |
| Translated mode in gvisor-windows | ⛔ blocked | gvisor-windows runs a container's programs under this runtime's product inside the sandbox, as an opt-in mode. |
<!-- END GENERATED: plain-words -->

## Ready now

<!-- BEGIN GENERATED: ready-now -->
**local**

- `analysis-decoder`: Shared x86 decoder wrapper

**ci-linux**

- `analysis-corpus`: Shared test corpus
<!-- END GENERATED: ready-now -->

## Running

<!-- BEGIN GENERATED: running -->
**windows-ci**

- `gate-dr-spike`: DynamoRIO inside the gVisor sandbox
<!-- END GENERATED: running -->

## Built, waiting

<!-- BEGIN GENERATED: built-waiting -->
_None._
<!-- END GENERATED: built-waiting -->

## Waiting on the owner

<!-- BEGIN GENERATED: waiting-on-owner -->
- `gate-design-review`: Owner reviews this design
- `gate-build-decision`: Build the runtime or not
- `analysis-go-consumers`: Go engine use of crates
- `pass-avx2-home`: Where the AVX2 pass lives
<!-- END GENERATED: waiting-on-owner -->

## Timeline

<!-- BEGIN GENERATED: timeline -->
[The timeline](roadmap/timeline.md) shows every dated node as a bar from its start to its end.

Generated on 2026-12-04.
<!-- END GENERATED: timeline -->

## Done, by month

<!-- BEGIN GENERATED: done-by-month -->
_Nothing done yet._
<!-- END GENERATED: done-by-month -->

## Tracks

<!-- BEGIN GENERATED: tracks -->
Each track has its own page with its tree, node table and per-node details.

- [gate - gate](roadmap/tracks/gate.md): 3 nodes (1 in progress, 1 next, 1 blocked)
- [analysis - analysis](roadmap/tracks/analysis.md): 6 nodes (3 next, 3 blocked)
- [dr - DynamoRIO layer](roadmap/tracks/dr.md): 2 nodes (2 blocked)
- [core - runtime](roadmap/tracks/core.md): 4 nodes (4 blocked)
- [pass - passes](roadmap/tracks/pass.md): 6 nodes (1 next, 4 blocked, 1 parked)
- [ops - operations](roadmap/tracks/ops.md): 3 nodes (3 blocked)
<!-- END GENERATED: tracks -->
