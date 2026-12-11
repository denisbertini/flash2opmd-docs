# Command line

```
flash2opmd -i FILE... [-o OUT] [-n PATTERN] [-f a,b,c] [--compress lz4[:5]] [more]
```

`flash2opmd` is an MPI program: start it with `mpirun`/`srun` for parallel
conversion. `--info` needs a single rank.

## What to read

| option | meaning |
| :--- | :--- |
| `-i, --input FILE...` | plotfiles to convert; repeat the flag or list several files. A directory is scanned for FLASH plotfiles. |
| `-f, --fields a,b,c` | convert only these variables (FLASH names as shown by `--info`, e.g. `dens,pres`). Default: all. |
| `--info` | print a summary (version, dimensions, geometry, levels, variables) and exit without writing. |

Order is preserved; each input plotfile becomes one iteration. Iterations
are keyed by the `nstep` **stored inside each file**, and two files
claiming the same `nstep` stop the run — no silent overwriting.

## Where the output goes

| option | meaning |
| :--- | :--- |
| `-o, --outdir DIR` | output folder (created if missing). Default: next to the inputs — **always set it explicitly**. |
| `-n, --name PATTERN` | per-iteration file pattern. Default `simData_%07T.bp`; `%T` is replaced by the iteration (`nstep`). |

## Running and checking

| option / program | meaning |
| :--- | :--- |
| `--compress NAME[:LEVEL]` | lossless Blosc compression inside ADIOS2. `NAME` one of `blosclz`, `lz4`, `lz4hc`, `zlib`, `zstd`; `LEVEL` 0–9 (default 5). Requires an ADIOS2 built with Blosc2 support — the program prints what it applied; check the line and the output size. |
| `--quiet` | less output. |
| `flash2validate SERIES PLOTFILE` | the checker. Series is the file pattern (`'simData_%07T.bp'` — quote it!), plotfile the original. Prints PASS/FAIL with counts; exit code 0 only on a full pass. |

<div class="opt-names">

## Typical invocations

</div>

```sh
# inspect
flash2opmd --info -i las_hdf5_plt_cnt_0100

# minimal series (just density and pressure)
mpirun -n 4 flash2opmd -i las_hdf5_plt_cnt_0* \
    -f dens,pres -o /scratch/me/las_series

# full series, compressed
mpirun -n 16 flash2opmd -i las_hdf5_plt_cnt_0* \
    -o /scratch/me/las_series --compress lz4:5
```

## Exit code

`0` everything converted; anything else = a stated problem (unreadable
file, unsupported geometry, duplicate `nstep`, …). The converter never
partially "succeeds by skipping": an input it cannot handle is an error,
not a warning.
