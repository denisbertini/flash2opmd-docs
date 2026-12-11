# Data model & units

How a FLASH plotfile maps onto openPMD, and in which units everything is
written. This page is the reference; the converter's normative internal map
is `MAPPING.md` in the
[repository](https://github.com/denisbertini/flash2opmd).

## The mapping

One plotfile → one openPMD iteration. The iteration number is the **`nstep`
read from inside the file**, and the iteration carries FLASH's own `time`
and `dt` (both in seconds).

FLASH stores an octree as a flat list of blocks: each block has a refinement
level and a bounding box, and only *leaf* blocks carry field data.
flash2opmd builds, **for every level present in the file, one uniform grid**
and writes each leaf into its exact position on that level's grid. This is
the same convention WarpX and AMReX use.

| FLASH plotfile | openPMD output |
| :--- | :--- |
| variable `dens`, coarsest level | mesh record `dens` |
| variable `dens`, refinement level 2 | mesh record `dens_2` |
| variable `dens`, level $L$ | mesh record `dens_L` |
| one leaf block (e.g. 16×16 cells) | one stored chunk at the block's lattice position |
| cell size on level $L$ | `gridSpacing` of `dens_L`, in meters |
| domain corner | `gridGlobalOffset`, in meters (same on every level) |
| geometry `cylindrical`, 2D | `geometry = cylindrical`, axis labels `[r, z]` |
| wedge angle of the 2D slice | iteration attribute `flash_theta_wedge_rad` |
| ray table `RayData` | mesh record `aux_RayData` with components `c0…cN` |
| proton table `ProtonData` | mesh record `aux_ProtonData` with components `p0…pN` |

![AMR levels become level grids](assets/amr-layout.svg)

Cell data keeps FLASH's memory order and datatype: float32 plotfiles stay
float32, "d" plotfiles stay float64.

!!! warning "Level grids have holes — and that is correct"
    A level grid spans the bounding box of the leaves on that level. Cells
    not covered by any leaf were never computed by FLASH; they read back as
    zero. Zeros there are **not physical vacuum**. Query which chunks exist
    (see [Reading the data](reading-the-data.md)) to know what is filled.

## Units: written down, never invented

FLASH files contain **no unit metadata** — units live in the run setup, and
the physics conventions differ between groups. flash2opmd therefore never
guesses:

* **Grid coordinates** are converted from FLASH's cm to **meters**
  (`gridSpacing`, `gridGlobalOffset`). This is safe: FLASH length units are
  cm by construction.
* **Time** stays seconds (`timeUnitSI = 1.0`).
* **Field values are stored as FLASH wrote them** (CGS numbers, native
  float32) with openPMD `unitDimension` + `unitSI` attached where the CGS
  meaning is beyond doubt:

| variable | meaning | `unitSI` (multiply to get SI) |
| :--- | :--- | :--- |
| `dens` | mass density, g cm⁻³ | `1e-3` → kg m⁻³ |
| `pres` | pressure, dyne cm⁻² | `0.1` → Pa |
| everything else | not stated in the file | `1.0`, dimensionless, **on purpose** |

For every record without a confirmed unit the converter writes an attribute

```
units_note = "FLASH CGS convention; units for '<name>' not documented -
              left dimensionless on purpose"
```

If your group's convention is known for the remaining variables (energy
deposition, radiation temperature/energy density, electron fraction, …),
tell the maintainers and it joins the table above — a conversion ships
only with an explicit source.

!!! example "Getting physical numbers in Python"
    openPMD tools apply `unitSI` automatically (`openpmd_api` needs one
    explicit multiplication; `yt` does it for you). For density:
    `rho_SI = rho * dens.unitSI` with `dens.unitSI == 1e-3`.

## Provenance attributes

Everything the converter read from the file but did not otherwise use is
kept, so nothing is lost between FLASH and the analysis stage:

| attribute (iteration) | content |
| :--- | :--- |
| `flash_file` | plotfile name the data came from |
| `flash_version` | FLASH version string, e.g. `FLASH 4.8` |
| `flash_setup_call` | the setup name/time recorded by FLASH |
| `flash_geometry` | FLASH geometry string, e.g. `cartesian`, `cylindrical` |
| `flash_dimensionality` | 1, 2 or 3 |
| `flash_nstep` | FLASH's step number (also the iteration label) |
| `flash_theta_wedge_rad` | wedge angle for 2D cylindrical runs |
| `rtp_*` | **every runtime parameter** from the file (integers, reals, strings, booleans) — this is your `flash.par` |
| `scalar_*` | **every entry of the file's scalar tables** (real, integer, logical, string scalars) — including the ones FLASH keeps for its own bookkeeping (`dtnew`, `checkpointfilenumber`, …) |

| attribute (per mesh record) | content |
| :--- | :--- |
| `flash_level` | refinement level of this grid |
| `flash_variable` | original FLASH variable name |
| `flash_minimum`, `flash_maximum` | FLASH's own global extrema for the variable (kept as written) |
| `units_note` | present when units were left dimensionless |

## What is deliberately *not* there

* **Guard cells** — FLASH plotfiles do not store them, so there is nothing
  to convert.
* **Face-centered variables** — not present in FLASH plotfiles.
* **Particles** — tracer particles live in separate `*_part_*` files;
  support is planned, see [FAQ & limitations](faq.md).
