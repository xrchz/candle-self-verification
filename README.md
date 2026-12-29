# Candle x64 self-verification

Replay the proof of `x64BootstrapProof$candle_top_level_soundness` in
Candle built from the same capture. The capture and merge completed at the
CakeML and HOL revisions of [job 3787](https://cakeml.org/regression.cgi/job/3787).
Full replay with the matching build remains unverified.

## Replay

Use Linux x86-64 with Bash, Git, jq, a C compiler, make, patch, Python 3,
zstd and GNU coreutils. Start in a full checkout of this repository, with
fresh [Candle](https://github.com/CakeML/candle) and
[CakeML](https://github.com/CakeML/cakeml) checkouts at the paths below.
Use paths without spaces or shell metacharacters for Candle.

Obtain `selected.pft.zst`, `cake.S` and `config_enc_str.txt` from the
**same traced build**. The certificate was shared separately. The ordinary
job 3787 download has different assembly and configuration, even at these
source pins. The theorem constrains the installed code, data and config.

The build follows Candle's upstream `build-instructions.sh`, staging the
capture files and pinned CakeML support files in place of its download.
Allow room for both the 5.3 GB archive and 24.5 GB unpacked proof. The example
heap and stack settings are in MiB. Full replay may require a larger heap.

```bash
guide=$PWD
candle=/absolute/path/to/candle
cakeml=/absolute/path/to/cakeml
capture=/absolute/path/to/capture
sums=${sums:-"$guide/SHA256SUMS"}
(
  set -euo pipefail
  cd "$capture"
  sha256sum --strict -c "$sums"
  git -C "$candle" checkout --detach "$(jq -er .candle "$guide/pins.json")"
  git -C "$cakeml" checkout --detach "$(jq -er .cakeml "$guide/pins.json")"
  zstd -d selected.pft.zst -o "$candle/candle/pft/merged.candle.pft.bin"
  git -C "$guide" show 374e26db8902423d7b66fe401bdd7056348ae7cf:x64/expected-target.pft \
    > "$candle/candle/pft/expected-target.pft"

  mkdir "$candle/candle/build"
  cd "$candle/candle/build"
  cp -L "$cakeml/compiler/bootstrap/compilation/x64/"{Makefile,basis_ffi.c,repl_boot.cml} .
  cp "$capture/"{cake.S,config_enc_str.txt} .
  patch basis_ffi.c ../basis_ffi.c.patch
  CFLAGS="-DDATA_BUFFER_SIZE=655360000 -DCODE_BUFFER_SIZE=524288000" make cake
  ./cake --types </dev/null >types.txt 2>&1
  python3 ../insulate.py types.txt insulate.ml
  python3 ../boot/prepend_parser.py ../boot/repl_glue.cml candle_boot.cml
  CML_HEAP_SIZE=100000 CML_STACK_SIZE=1024 "$candle/candle.sh"
)
```

In the Candle REPL, load the stock replayer and wait for `Success!` for
`merged.candle.pft.bin`. The second replay uses the independently generated
target statement from the earlier experiment. Require `Success!` for it
too. Require exactly three axioms, with statements matching `ETA_AX` and
`SELECT_AX` in Candle's `class.ml` and `INFINITY_AX` in `nums.ml`.

```ocaml
#use "candle/pft/replay.ml";;
replay "expected-target.pft";;
map string_of_thm (axioms ());;
```

Candle checks the proof steps, and the target comparison checks the saved
theorem's hypotheses and conclusion. The stock reader accepts axiom
declarations, so the axiom check is separate. The hashes identify the
capture files. The reader does not compare the running executable with the
theorem's machine-state preconditions.

## Merge a fresh capture

Use the [pinned revisions](pins.json). Configure HOL with the pinned Poly/ML
(`poly --script tools/smart-configure.sml` from the HOL checkout) and build
with `bin/build --trknl`. Export `HOL_TRACE_MODE=export` before building
HOL and the CakeML target `x64BootstrapProofTheory`. Keep the target's
dependency traces and theory data from HOL and CakeML, plus `cake.S` and
`config_enc_str.txt` from `x64BootstrapTheory` in
`compiler/bootstrap/compilation/x64`. A complete unpatched capture at these
pins has not been validated. The [recorded capture experiment](https://github.com/xrchz/candle-self-verification/tree/374e26db8902423d7b66fe401bdd7056348ae7cf/x64)
documents the build configuration changes used at the time.

From a fresh output directory, set `hol` to the absolute path of the built
HOL checkout. Build the CLI and run `emit` for each required theory trace.
Create `candle.order` with one uncompressed PFT path per line, relative
to that file. Put the logical preamble first, theories after their
dependencies, and the compute preamble after `cv` and before its first
use. Supply the dependency order yourself or reuse the ordered per-theory
inputs from a capture. The CLI does not generate this order.

```bash
"$hol/bin/Holmake" --poly_not_hol -C "$hol/src/postkernel/prooftrace" PFTCLI.uo
pft="$hol/src/postkernel/prooftrace/pft.sh"
"$pft" preamble --output preamble.pft
"$pft" emit --ruleset candle --trace /path/to/exampleTheory.tr.gz --output example.pft
"$pft" compute-preamble --output compute-preamble.pft
```

```bash
"$pft" merge --ruleset candle --order candle.order \
  --target 'x64BootstrapProof$candle_top_level_soundness' --save-defs --output selected.pft &&
  zstd selected.pft
```

`--save-defs` saves reachable definitions as named theorems alongside
the target. Put the matching `cake.S` and `config_enc_str.txt` beside the
archive. Run `sha256sum selected.pft.zst cake.S config_enc_str.txt > SHA256SUMS`
there and set `sums` to that manifest's absolute path for replay.
The archived `expected-target.pft` describes the recorded capture. For a
fresh capture, replace its replay with the following commands and compare
the printed hypotheses and conclusion with the intended sequent from that
capture's theory data.

```ocaml
print_all_thm := true;;
string_of_thm (load_th "x64BootstrapProof$candle_top_level_soundness");;
```

The earlier [fixture and replay regressions](https://github.com/xrchz/candle-self-verification/tree/0ef20dad16efd20f999c8840ba225636cad2154b)
remain available at their original revision.
