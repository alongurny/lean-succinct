# lean-succinct

Succinct proofs that Lean 4 theorems check. A prover runs Lean's kernel once,
writes down the derivation it found as tables of local rules, and proves in a
Flock circuit that those tables are a valid derivation of the theorem and of
everything it rests on (its *cone*). Anyone can then check the theorem from a
small file, without Lean, Mathlib or the proof terms.

The proofs are succinct, not hiding: the derivations and the cited lemmas are
public (decided 2026-11-13, "prove only, hide nothing"), so nothing here is
zero-knowledge. The repository was called lean-zk until 2026-12-04.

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
cd lean-succinct/cli
cargo build --release          # about 5 minutes; target/release/cas-lean
```

x86_64 Linux, a recent stable Rust (tested with 1.97). The prebuilt static
binary and its installer stay on the `dist` branch of cas (`cli/install.sh`,
`cli/build-dist.sh`).

## Usage

### Verify a proof

A proof is a bundle (`THEOREM.bundle`) and the verification keys it names
(`vk-<fingerprint>.vk`). Put them in one directory and run

```sh
cas-lean verify Shuffles.integer_absorption_implies_rational_absorption.bundle
```

`verify` looks for the keys next to the bundle; name them as further
arguments to take them from elsewhere. It needs neither Lean nor the
theorem's sources, and takes seconds. Ready-made bundles and keys are
attached to the [releases](../../releases) of this repository (they are kept
out of git, 64 MB and more).

`cas-lean keygen vk-….vk` remakes a key from this source and says whether it
is the same, so a key need not be trusted.

### Prove a theorem

`prove` needs Lean: install [elan](https://github.com/leanprover/elan), and
have the theorem in a Lake project that builds (`lake build`). The proofs so
far were made with Lean v4.34.1 and v4.35.0-rc4; any Lean 4 whose export
format the checker reads should do. A one-file project:

```sh
mkdir tiny && cd tiny
echo 'leanprover/lean4:v4.35.0-rc4' > lean-toolchain
printf 'import Lake\nopen Lake DSL\npackage tiny\nlean_lib Tiny\n' > lakefile.lean
echo 'theorem one_add_one : 1 + 1 = 2 := rfl' > Tiny.lean
lake build Tiny
cas-lean prove --project . --work work --out out Tiny one_add_one
```

`prove MODULE THEOREM` exports `MODULE` from the project, takes the
theorem's cone, and writes `out/THEOREM.bundle`, then verifies it.

- A cone of fewer than 1,000 declarations gets long evidence: the
  derivations themselves, checked natively. For 1 + 1 = 2 that takes 27 s
  to prove, makes a 2.9 MB bundle, and verifies in 0.3 s.
- A larger cone gets a succinct proof, made segment by segment, with the
  `vk-*.vk` files it uses: tens of minutes to hours and several GB of
  memory for thousands of declarations (Mathlib), each leaf and recursion
  node about 10 minutes on four cores. Intermediate files go to `--work`; a
  run that stops resumes from them.

- `--long` writes long evidence whatever the cone's size.
- `--succinct` writes a proof by the circuit whatever the cone's size. A
  small cone is then proved *flat*: its chunks fill one leaf or two, each
  proved and checked on its own with no recursion tower and no keys. For
  1 + 1 = 2 that takes 21 minutes on four cores (one leaf of 56 chunks),
  makes a 3.5 MB bundle, and verifies in about 40 s.
- `--assume A,B` leaves the named declarations assumed instead of proved.
- `--export FILE` uses an export made before instead of running Lean.

`cas-lean check [--natural DIR] PAPER.typ VOCABULARY` checks a Natural Lean
paper straight from its Typst source (it needs a `natural_lean` checkout).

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
