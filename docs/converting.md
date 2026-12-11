# Converting a run, step by step

The routine we use for every production run, in order. Nothing here is
optional except the compression choice.

## 0. Look at the data first

```sh
flash2opmd --info -i RUN_hdf5_plt_cnt_0000
```

Check the printed `ndim`, `geometry`, level histogram and variable list
against what your setup was supposed to produce. If `--info` shows
something surprising, stop and investigate the plotfile — conversion
cannot fix an input you misread.

!!! note "4-character names"
    Plotfiles truncate variable names (`lase`, `ye`, `sumy`); that is FLASH
    writing them, not the converter mangling them. Checkpoint files
    (`*_chk_*`) carry the long names if you need to cross-check.

## 1. Convert

```sh
# single rank is fine for small runs
flash2opmd -i RUN_hdf5_plt_cnt_* -o /scratch/me/RUN_opmd

# bigger octree runs: several ranks share each plotfile (leaves are split
# across ranks); one output file per plotfile regardless of rank count
mpirun -n 8 flash2opmd -i RUN_hdf5_plt_cnt_* -o /scratch/me/RUN_opmd
```

What to watch in the output:

* one `levels: 1:13 2:4 …` line per file — the refinement histogram, must
  match `--info`;
* any `note: 'x' listed in unknown names but has no dataset` lines — FLASH
  wrote a name without data (happens for some diagnostics); reported, not
  hidden;
* `-> iteration N written` per file, `done: N iteration(s)` at the end.

## 2. Check the shape

```sh
ls /scratch/me/RUN_opmd          # one .bp per plotfile, named by nstep
du -sh  /scratch/me/RUN_opmd     # expect >= the plotfiles (AMR grids pad a
                                 # little); compression can push below
```

Iteration numbers come from inside the files, so they may not start at the
filename counter — FLASH writes `nstep + 1` for every output after the
first. Trust `flash_nstep` / the iteration label, never the filename.

## 3. Test it (do not skip — and do not trust blindly)

```sh
flash2validate '/scratch/me/RUN_opmd/simData_%07T.bp' RUN_hdf5_plt_cnt_0000
```

Run it for **at least every distinct configuration in the series** (first
file, a mid-run refined file, the last). Ideally all files: it is one
pass over the data and typically faster than the conversion itself. Read
the printed numbers: `13695 blocks` on our reference file equals
1 245 leaves × 11 variables — make the same arithmetic on your own leaf
count and variable count before you believe the PASS.
Details: [Validation](validation.md).

## 4. Use the data

Start from [Reading the data](reading-the-data.md) — especially the
`available_chunks()` pattern. A quick physics sanity check worth doing at
this stage: FLASH's own global min/max (kept as `flash_minimum` /
`flash_maximum` on every record) should bracket your loaded values.

## 5. Keep it reproducible

The series is self-describing (version, setup call, all runtime
parameters), but note down: the converter version/commit, the container or
environment used, and the exact command line. ADIOS2 files want to be read
by a matching ADIOS2 — pin that environment together with the data.
