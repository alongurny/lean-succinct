# lean-zk

Succinct proofs that Lean 4 theorems check. A prover runs Lean's kernel once,
writes down the derivation it found as tables of local rules, and proves in a
Flock circuit that those tables are a valid derivation of the theorem and of
everything it rests on (its *cone*). Anyone can then check the theorem from a
small file, without Lean, Mathlib or the proof terms.

The proofs are succinct, not hiding: the derivations and the cited lemmas are
public (decided 2026-11-13, "prove only, hide nothing"). "zk" here names the
proving stack, not zero knowledge.

## What is where

| Part | Path | What it is |
| --- | --- | --- |
| `cas-lean` | [`cli/`](cli) | The command: `prove`, `verify`, `keygen`, `check` (a Natural Lean Typst paper) |
| Bundle format | [`spec/bundle.md`](spec/bundle.md) | One file with a theorem's statement and evidence: long, short (succinct) or assumed per unit |
| Lean circuit | [`flock/crates/flock-prover/src/lean_rows.rs`](flock) | The derivation rules as Flock tables and bus lookups |
| Recursion tower | `flock/crates/flock-prover/src/tower/lean_{leaf,tower,verify}.rs` | Segments of a cone folded into one root proof; the verifier and verification keys |
| Proof file format | `flock/docs/lean-bundle.md` | The succinct proof file (`cas-lean-bundle3`) and `vk-<fingerprint>.vk` keys |
| Pipeline steps | `flock/crates/flock-prover/examples/lean_{cone,tower}.rs` | Proving a cone, segment by segment |
| Derivation checker | `cas/lean/` | Lean export importer, the Rust port of Lean's kernel that writes derivations, and a native checker |
| Derivation rules | `cas/spec/lean/derivation.md` | The rules the circuit checks, and why a derivation is enough |
| Derivation dumps | `cas/lean/examples/lean_{closure,dump}.rs` | A theorem's cone and its rows, as the circuit reads them |

`cas` and `flock` are git submodules: [cas](cas) (the content-addressed
store, whose `lean/` crate is the checker) and [flock](flock) on branch
`cas` (a fork of Succinct's Flock prover with the Lean circuits). Clone with
`git clone --recurse-submodules`, or run `git submodule update --init` after
cloning.

## Build

```sh
git clone --recurse-submodules <this repository>
cd lean-zk/cli
cargo build --release          # about 5 minutes; target/release/cas-lean
```

x86_64 Linux. The prebuilt static binary and its installer stay on the
`dist` branch of cas (`cli/install.sh`, `cli/build-dist.sh`).

## Results so far

- Kernel coverage: the derivation checker covers the whole Lean kernel
  (inductive and nested blocks, quotients, eta, literals). On all of Lean's
  Init it agrees with Lean on 51,928 of 51,956 declarations (the rest exceed
  the row budget), and on L-is-BPL with Mathlib, 469,849 of 489,218
  declarations pass with no failure (464 over budget, 728 unsafe skipped).
- Whole cones in the circuit: "Z-idempotent linear orders are shuffles"
  (`Shuffles.integer_absorption_implies_rational_absorption`, 6,301
  declarations, 26.0M rows) proves in 18 minutes and verifies in 9 s on 4
  cores. The thesis lemma `shuffle_nType_idempotent` (7,143 declarations)
  proves in 20 minutes, verifies in 12.5 s.
- Proof files: a verification key is about 0.8 MB, a segment proof about
  0.5 MB. The bundles for the two cones above are kept outside git (64 MB and
  288 MB; they carry the long evidence too).

## History

`cli/` and `spec/bundle.md` were split out of cas (`lean-cli/`,
`spec/lean/bundle.md`) with their history; the Flock side keeps its history in
the flock submodule.
