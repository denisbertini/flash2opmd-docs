# flash2opmd

**flash2opmd** converts [FLASH](https://flash.uchicago.edu) plotfiles
(`*_hdf5_plt_cnt_NNNN`) into the standard [openPMD](https://www.openpmd.org)
format (ADIOS2 BP5). After the conversion you can open your run with standard
tools: **openpmd-api (Python), openPMD-viewer, yt, ParaView**. No FLASH
installation, no custom reader code.

It is one MPI program. It reads FLASH's block-structured (AMR) plotfiles and
writes **one output file per plotfile**, with mesh refinement expressed the
same way WarpX and AMReX express it — so generic openPMD AMR tooling
understands the result.

!!! tip "Nothing is changed, nothing is hidden"
    Every number is written **exactly as FLASH stored it**. float32 stays
    float32. And the tool ships with a checker program that *proves* the
    output matches the input, instead of asking you to trust it. On a real
    LaserSlab octree run (8 refinement levels, 1 245 leaf blocks):
    **13 695 blocks / 3 962 255 cells compared bit-for-bit, zero
    differences.**

## Why convert?

| without conversion | after conversion |
| :--- | :--- |
| only FLASH tools (VisIt/FlashX) or custom readers can open the data | every openPMD tool can open it |
| refinement lives in flat block tables you must decode by hand | one ordinary grid per level, blocks in their right place |
| units exist only in the run setup | unit dimensions + `unitSI` are stored per record |
| "did something get lost?" — you cannot check | a checker program prints PASS or FAIL, per block |
| HDF5 random reads over MPI are awkward at scale | ADIOS2 reads exactly the chunk you ask for, in parallel |

## What you get

* **Model-agnostic.** The converter never interprets physics: it converts
  the grid and whatever variables your setup writes. Any FLASH 4.x run
  using the standard HDF5 output layout works — the LaserSlab validation
  certifies the machinery, not one setup. (See
  [FAQ](faq.md#i-run-a-different-physics-model-than-laserslab--will-it-work).)
* **Exact numbers.** The tool never rescales, rounds or reorders anything.
* **Correct geometry.** Grid spacing, offsets, axis labels and the
  cylindrical flag are stored, in meters, so tools draw fields at the right
  place. The 2D cylindrical wedge angle is kept as `flash_theta_wedge_rad`.
* **Clear units where they are known, honesty where they are not.** FLASH
  files contain no unit information at all, so flash2opmd stores confirmed
  conversions (CGS density and pressure) and marks everything else
  explicitly as "left dimensionless on purpose" — it never invents units.
  See [Data model & units](mapping.md).
* **Full provenance.** FLASH version, setup call, every runtime parameter
  (`rtp_*`), time/dt/nstep and FLASH's own per-variable min/max are inside
  the output. You can always reconstruct what the plotfile said.
* **No silent data loss.** Anything it cannot convert makes the program
  stop and say why. It will never quietly hand you a smaller answer.

??? warning "One trap to know: read patch by patch"
    A refined openPMD grid is assembled from many separate block chunks,
    and cells that FLASH never filled read back as **zero** — those are
    gaps in coverage, not vacuum. Always ask the record which chunks exist
    (`available_chunks()`) and read those. The [reading
    guide](reading-the-data.md) has a copy-paste snippet that does this
    correctly.

## One minute tour

```sh
# look inside one plotfile, change nothing
flash2opmd --info -i las_hdf5_plt_cnt_0100

# convert a whole series with 4 MPI ranks
mpirun -n 4 flash2opmd -i las_hdf5_plt_cnt_0100 las_hdf5_plt_cnt_0200 \
                      -o /path/to/series

# prove every number against the originals (same build, one command)
flash2validate /path/to/series/simData_%07T.bp las_hdf5_plt_cnt_0100
```

## Where to go next

* [Quickstart](quickstart.md) — build, convert, check: first series in
  about 30 minutes.
* [Reading the output](reading-the-data.md) — Python snippets that handle
  refinement correctly.
* [Validation](validation.md) — how "bit-exact" is actually proven, and how
  to run the proof on *your* data.

*flash2opmd is a sibling of
[sdf2opmd](https://denisbertini.github.io/sdf2opmd-docs/) (EPOCH SDF →
openPMD) and follows the same rule: nothing is called done until an
independent checker says it is exact.*
