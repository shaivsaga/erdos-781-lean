# Erdős 781. Two-colour descending waves

For each positive k, the least forcing length f(k) satisfies k² − k + 1 ≤ f(k) ≤ (k³ − 4k + 9)/3. The result includes k = 1 and k = 2.

## Results

- `Erdos781.erdos_781.variants.brown_erdos_freedman`

The target has the exact upstream type. The [upstream file](https://github.com/google-deepmind/formal-conjectures/blob/8d74a57aadafa82413b97f04af34c2b363427eef/FormalConjectures/ErdosProblems/781.lean) fixes the definitions in [Definitions.lean](Definitions.lean).
The [source record](audit/source.json) includes the original declaration and the exact target types.

## Proof

To extend a wave, translate it to the right and inspect a consecutive interval before its first point. A matching colour lets us prepend a point. Otherwise that interval is a wave of the other colour. The resulting length bound is (k³ + 5k)/6. For the lower bound, alternate pairs of monochromatic blocks of decreasing sizes. Two hits in an early block force every later gap to be too short to cross the intervening block. Removing the first pair of blocks then gives an induction.

The argument is in [Waves.lean](Waves.lean). [Challenge.lean](Challenge.lean)
and [Solution.lean](Solution.lean) expose the same statements in separate modules.
Both have complete proofs. Neither imports the other. The self-contained challenge
includes the supporting argument inline so it needs no local imports.

## Verification

The repository root matches Formal Conjectures on Lean and Mathlib v4.33.1.
The [Palomar project](palomar/) uses stable Lean and Mathlib v4.35.0 to meet
the registry's minimum version. Use project path `palomar`, configuration
`palomar/comparator.json` and metadata `palomar/formalization.yaml`.
Each challenge contains the full argument and imports only Mathlib.
The submission configurations contain only registry fields. The audit adds
con-ron and nanoda in a separate runtime configuration.

For the registry project, run `cd palomar`, then `lake exe cache get` and
`./verify.sh`. It uses the v4.35.0 bundled tools for the entire check.

To check the upstream project at the repository root, use a matching
[lean4export](https://github.com/leanprover/lean4export/tree/15f6055e299ad5b89345e533cc2192f4cc00f659)
built with Lean v4.33.1, Lean v4.35.0 for the Comparator command, and Bubblewrap.
Build the exporter with `lake build lean4export` after setting its toolchain to v4.33.1.
Set `LEAN4EXPORT` to the absolute path to that executable. The optional
`COMPARATOR_BIN` variable selects the v4.35.0 toolchain's bin directory.

```sh
lake exe cache get
./verify.sh
```

The script builds the two named targets, inspects their axioms and compares
the fully explicit statements and definition bodies with a [separate reference](audit/Reference.lean).
The comparison uses the upstream theorem and definitions. It exports both modules using the pinned compiler's environment.
The v4.35.0 Comparator reads those exports and invokes con-ron, nanoda and
the default Lean kernel. It never rebuilds this project with the newer compiler.
Logs and export hashes go to `.lake/verification` by default.

## Sources and licensing

- [Quasi-progressions and descending waves](https://www.erdosproblems.com/781), Journal of Combinatorial Theory, Series A (1990), 81–95.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/blob/8d74a57aadafa82413b97f04af34c2b363427eef/FormalConjectures/ErdosProblems/781.lean), for the Lean definitions and problem statement.

Markus Pattung. See [LICENSE](LICENSE) for the MIT license covering the new work
and [NOTICE](NOTICE) for the Apache 2.0 attribution of the upstream material.
