# FAQ & limitations

## I run a different physics model than LaserSlab — will it work?

Very likely yes for the data, and flash2opmd is deliberately **physics
blind**: it never interprets variables. It reads the block tables and the
variable list (`unknown names`) and converts whatever is there — a
radiative-hydro run, an MHD run, a flame-network run with 200 isotope
fields is just "more variables" to the converter. The LaserSlab
validation guarantees *the machinery* (AMR geometry, offsets, ordering,
datatypes, provenance), not the variable names.

What actually decides compatibility is the **file layout**, not the
physics:

* **Works:** any FLASH 4.x file in the classic flat "format 9" layout
  (one root group: `bounding box`, `refine level`, `node type`,
  `unknown names`, per-variable datasets). That is what LaserSlab's
  `flash.par` produced; the same settings carry over to other setups.
* **Refuses loudly:** ASDF-layout files (`/grid` groups + WriteHints),
  3D cylindrical geometry, blocks not on a uniform per-level lattice.
* **Reports, does not hide:** variables without datasets, embedded
  particles, and any root dataset outside the handled model (e.g. the
  checkpoint guard-surface table `gsurr_blks` prints
  `NOTE: ... was NOT converted`). Run the converter once on your setup's
  first output and **read the NOTEs** — that is your compatibility
  report.
* **Units caveat:** physics-specific variables arrive dimensionless with
  a `units_note` until your convention is confirmed (see
  [units](mapping.md)).

## Do I need FLASH installed?

No. flash2opmd is a standalone HDF5 reader: MPI + HDF5 + openPMD-api with
ADIOS2 are the only dependencies, at build time and at run time. FLASH's
source was used to *document* the file format (see `MAPPING.md`), nothing
more.

## Which FLASH files can it convert?

Plotfiles in the classic FLASH "format 9" layout — the flat root-group
layout FLASH 4.x writes unless ASDF output is explicitly enabled:
`bounding box` / `refine level` / `node type` tables, `unknown names`,
per-variable datasets, `RayData`/`ProtonData`. **Verified on**: FLASH 4.8,
2D cylindrical octree (LaserSlab), float32, 8 AMR levels.

Designed for and on the same code path (send us one file to lock this
down): uniform grids, 2D/3D cartesian, float64 (`d`) plotfiles, series
spanning many steps.

## Which FLASH files will it refuse (loudly)?

* 3D cylindrical geometry (throws, on purpose — openPMD mapping to be
  confirmed, not guessed);
* files in the ASDF layout (`/grid` groups + WriteHints) — fails with a
  clear "not a FLASH plotfile?" message;
* blocks not aligned to a per-level uniform lattice;
* two input files with the same `nstep`.

Refusals are exits with a reason, never silent skips.

## Can I convert checkpoint files (`*_hdf5_chk_*`)?

Yes — checkpoints use the identical format-9 layout and carry the full
simulation state instead of just the diagnostics. Gate-verified on a real
LaserSlab checkpoint: **44 variables, 54 780 blocks, 14 023 680 cells
bit-exact, zero failures**. Two notes:

* directory scanning picks up both `hdf5_plt_cnt_` and `hdf5_chk_` files;
  if a folder mixes both for the same step, the converter stops on the
  duplicate `nstep` instead of guessing — pass the files you want;
* checkpoints of runs that track particles embed the particle datasets
  directly in the file. Until particle support lands, the converter
  prints an explicit `NOTE: ... particle datasets are NOT in the output`
  for those files. No silent omission.

## Where are my particles?

Tracer particles live in separate `RUN_hdf5_part_NNNN` files. Reading them
into openPMD particle species is planned and blocked on a real example
file (the mapping is designed; untested code does not ship). Ray/proton
*tables* (`RayData`, `ProtonData`) are already converted as `aux_*` mesh
records with full provenance.

## Why does a whole-grid load look wrong on my machine?

Two separate traps, both documented under
[Reading the data](reading-the-data.md):

1. Level grids have holes — unfilled cells read as zero. Use
   `available_chunks()`.
2. On some ADIOS2 builds (notably bbstage-fork engines), whole-dataset
   loads over many chunks misread — while per-chunk selection loads are
   bit-exact. Use selection loads. They are also what you want physically.

## Why are most fields dimensionless?

FLASH plotfiles carry no units, and the values are CGS by group convention.
flash2opmd attaches SI conversions only for what is certain (`dens`,
`pres`) and marks the rest `units_note: ... left dimensionless on purpose`
— units join the table only with an explicit, user-confirmed source. This
is a feature: wrong units discovered in analysis are worse than missing
ones printed at conversion time.

## Can I edit / re-run safely?

Plotfiles are always opened read-only; output goes only under `-o`;
existing output series are appended to (new iterations) or stopped with an
error on conflict. Nothing is ever overwritten silently.

## Roadmap (honest)

* tracer-particle `_part_` files → openPMD species (needs one example);
* ASDF layout input;
* 3D cylindrical mapping;
* multi-`_part_` and large-series benchmarks with published numbers;
* more confirmed entries in the units table (needs your run conventions).
