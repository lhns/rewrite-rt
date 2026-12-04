# rewrite-rt

A modular binary-rewriting runtime for Linux x86-64, written in Rust on our
[DynamoRIO fork](https://github.com/lhns/dynamorio). A product is the runtime plus a set of passes:

- **v3compat** = runtime + `avx2` (x86-64-v3 instructions on CPUs without AVX2; today
  [lhns/v3compat](https://github.com/lhns/v3compat), a C client).
- **gvisor-windows translated mode** = runtime + `syscall-redirect` (+ possibly `segment`), only if DynamoRIO turns
  out to run inside the gVisor-on-Windows sandbox at all.

Shared analysis crates (x86 decoding, unwind-table code/data ranges, a per-page policy, per-binary learned lists) and
a shared test corpus serve both, and are useful without the runtime.

## Status

**Design only. Nothing is built, and nothing should be until the gate below opens.**

The runtime is worth building only with a second consumer. If gvisor-windows' `dr-spike` shows that DynamoRIO cannot
run in its sandbox, this repo stays small: the standalone analysis crates and the corpus are extracted, and v3compat
stays as it is. See [design: decision gate](docs/design.md#decision-gate).

- [Design](docs/design.md): architecture, safety rules, build, testing, migration, open questions.
- [Decisions](docs/adr/README.md).
- [Roadmap](docs/roadmap.md): the tech tree; `tech-tree.yaml` and `docs/roadmap/nodes.yaml` are its source.

The Cargo workspace is a skeleton showing the crate layout; it holds no code and has not been built.
