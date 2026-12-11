# Reading the data

The converted series opens with the standard
[openpmd-api](https://openpmd-api.readthedocs.io) Python package (or C++,
Fortran, …). One rule matters for AMR data — read patches, not blind
rectangles.

## The one rule: grids have holes, ask where the data is

A level record like `dens_3` is a rectangle that covers all refined blocks
on level 3, but only the leaf-block footprints contain computed values.
Everything else reads back as **zero**. Zeros in a hole are not vacuum —
they were never computed.

Every record tells you exactly which chunks (one per FLASH leaf block)
exist. This helper turns one record into a filled 2D array plus a mask:

```python
import numpy as np
import openpmd_api as io

def read_level(series, iteration, record):
    """Return (values, filled) for one level grid. filled==True where FLASH
    actually computed cells. Values are raw FLASH numbers (float32)."""
    rc = series.iterations[iteration].meshes[record][io.Record_Component.SCALAR]
    values = np.zeros(rc.shape, dtype=np.float32)
    filled = np.zeros(rc.shape, dtype=bool)
    for off, ext in rc.available_chunks():          # one entry per leaf block
        blk = rc.load_chunk(off, ext)               # selection read: exact
        series.flush()
        idx = tuple(slice(o, o + e) for o, e in zip(off, ext))
        values[idx] = blk
        filled[idx] = True
    return values, filled

series = io.Series("simData_%07T.bp", io.Mode.read)
rho, ok = read_level(series, 1, "dens")             # coarsest level
rho2, ok2 = read_level(series, 1, "dens_2")         # one finer level
```

Then, for instance, plot only filled cells:

```python
import matplotlib.pyplot as plt
rho = series.iterations[1].meshes["dens"]
cell_m = np.array(rho.grid_spacing)          # meters
off_m  = np.array(rho.grid_global_offset)    # meters
plt.pcolormesh(off_m[0] + cell_m[0]*np.arange(rho.shape[0]+0),
               off_m[1] + cell_m[1]*(np.arange(rho.shape[1]) + 0.5),
               np.where(ok, rho_val, np.nan).T)
```

## What units do I apply?

* Coordinates: **already meters** — `grid_spacing`, `grid_global_offset`
  are SI. `unit_dimension` of a mesh tells you it is a length axis.
* Fields: multiply the raw float32 by `unitSI` of the record. `dens.unitSI
  == 1e-3` (g/cm³ → kg/m³), `pres.unitSI == 0.1` (dyne/cm² → Pa). Records
  with `unit_dimension` all-zero are **explicitly dimensionless** (units
  not stated in the FLASH file; see [units](mapping.md)).
* Time: `series.iterations[t].time` is seconds, `dt` likewise.

## Which records exist?

```python
it = series.iterations[1]
print(sorted(it.meshes))     # dens, dens_2..dens_8, depo, lase, ..., aux_RayData
```

Names are FLASH's 4-character plotfile names plus the level suffix.
`--info` on the original plotfile prints the same list.

## Ray tables

`aux_RayData` stores FLASH's ray diagnostic table: component `c0…cN` is
column 0…N of the `RayData` dataset, one row per ray, in FLASH's internal
column order (the record carries a `flash_note` attribute saying so).
Load it like any 1D record — it is a single chunk, no holes:

```python
rays = it.meshes["aux_RayData"]["c0"]
n = rays.shape[0]
cols = [np.array(it.meshes["aux_RayData"][f"c{i}"].load_chunk())
        for i in range(len(it.meshes["aux_RayData"]))]
series.flush()
```

## Reader compatibility (important, one paragraph)

ADIOS2 files are read best by a reader built against the same ADIOS2 that
wrote them. If you converted inside a container, analyze inside the same
container (or any environment with a matching openPMD/ADIOS2). Also: for
grids assembled from many chunks, **selection reads (the pattern above) are
exact on every build**, while whole-grid loads have been observed to
misbehave on some ADIOS2 builds — even when the file itself is perfect.
The snippet above is the safe pattern on all of them.

??? tip "yt and openPMD-viewer"
    AMR series in the multi-grid (suffixed-record) layout are consumed by
    tools that understand that convention (the WarpX/AMReX way). For quick
    looks the per-level snippet above is the most direct route; yt support
    for suffixed level grids depends on the yt version — try
    `yt.load("simData_*.bp")` and fall back to per-level reads if it only
    sees the coarsest level.
