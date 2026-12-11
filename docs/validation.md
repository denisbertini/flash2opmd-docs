# Validation

"Did the conversion keep my physics?" is answered at three levels. All
test programs are in the repository. Each one prints a verdict — and this
page also teaches the more important skill: **checking that the test
looked at your data.**

## Level 1 — the gate on your own files

```sh
flash2validate 'series/simData_%07T.bp' RUN_hdf5_plt_cnt_0000
```

```
  aux_RayData: 91267 rows x 5 columns bit-exact
GATE PASSED: 11 variables, 13695 blocks, 3962255 cells bit-exact; 0 failure(s)
```

The checker is deliberately **not** a second use of the converter's code.
It opens the plotfile itself, re-derives the entire grid model from the raw
FLASH tables (origin over all blocks, per-level cell size from the first
leaf, lattice offset of every leaf by rounding, per-level extents), then:

* compares **every leaf block of every variable byte for byte** (rtol = 0)
  against the corresponding openPMD chunk read with an explicit selection;
* checks per-record metadata against independent recomputation: extents,
  `gridSpacing` and `gridGlobalOffset` in meters, FLASH min/max provenance;
* checks `aux_RayData`/`aux_ProtonData` columns against the source tables;
* checks iteration `time`/`dt` and refuses to pass anything it could not
  read — a missing record is a FAIL, never a skip.

Any mismatch prints `FAIL: <record>: block <b> differs at level <L>` with
a nonzero exit code.

## Level 2 — do the arithmetic yourself

Before believing a PASS, make the block count match your file:

```
blocks == (number of leaves) x (number of variables converted)
```

On the reference LaserSlab file: 1 245 leaves × 11 variables = 13 695 ✓,
and `--info` shows exactly those 11 variables and 1 245 leaves. If the
gate's numbers and your arithmetic disagree, the gate did not look at what
you think it looked at — say so and open an issue.

## Level 3 — physics from both sides

The final human check, cheap and strong:

* FLASH's own `minimum`/`maximum` for each variable are kept on every
  record (`flash_minimum`, `flash_maximum`) — the gate already verifies
  they equal the extrema recomputed from the leaves;
* load one level with the [reading guide](reading-the-data.md) pattern and
  confirm `min/max(filled) == (flash_minimum, flash_maximum)`;
* compare one derived quantity you know by heart (on-axis peak density,
  box size, domain length in meters) between a FLASH reader (e.g. FLASH's
  own Python tool) and openPMD.

## How to trust a PASS (read this twice)

1. Run the gate **with the flash2validate binary you just built**, in the
   environment you analyze in — ADIOS2 readers must match writers (see the
   interop note in the [reading guide](reading-the-data.md)).
2. Run it on a file you have not cherry-picked: first, last, and the most
   refined snapshot of the series.
3. Look at the counts, not just the word PASSED (Level 2 above).
4. Keep the gate output with the data. A PASS you cannot reproduce in six
   months is folklore.

## Measured record

| data | check | result |
| :--- | :--- | :--- |
| LaserSlab 2D cylindrical octree (FLASH 4.8), 1 655 blocks / 1 245 leaves / levels 1–8 | full gate, single rank | **PASS** — 11 variables, 13 695 blocks, 3 962 255 cells bit-exact; RayData 91 267 × 5 bit-exact; 0 failures |

During development the gate caught (and its first versions documented):
NUL-padded 4-character names, `{value, block}` min/max attributes, a
domain-origin mistake around refined edges, and dangling write buffers —
all before any output was ever trusted. That is what the gate is for.
