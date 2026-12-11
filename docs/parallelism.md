# Parallelism & speed

## One world: many ranks, one file at a time

flash2opmd uses the same model as sdf2opmd's "one world" mode: **all ranks
work together on one plotfile at a time**, and the series moves file by
file. The unit of work is a leaf block — leaves are dealt round-robin to
ranks, so a 10 000-leaf octree on 32 ranks means each rank reads ~310
blocks from the HDF5 file and writes its own chunks into the openPMD file.

```
plotfile A ──► [rank0 rank1 rank2 rank3] ──► simData_A.bp
plotfile B ──► [rank0 rank1 rank2 rank3] ──► simData_B.bp   (after A)
```

No output is shared between ranks, so the result is independent of how
many ranks you use — the validator checks the same blocks no matter how
they were distributed.

## How many ranks?

The plotfile read is HDF5 hyperslab reads — cheap, random-access. The
write is ADIOS2 per-rank files merged on close. Practical guidance:

| run size | recommendation |
| :--- | :--- |
| < ~200 MB plotfile | single rank; startup costs dominate |
| 200 MB – a few GB | 4–16 ranks |
| bigger / many files | more ranks, or convert chunks of the series in separate jobs |

The memory footprint is one block per in-flight store plus the ADIOS2
aggregate buffer: hundreds of MB per rank even for big octrees, not the
size of the file.

## Compression

`--compress lz4:5` (or `blosclz`, `lz4hc`, `zlib`, `zstd`) attaches lossless
Blosc2 operators inside ADIOS2. It needs an ADIOS2 built with Blosc2; the
program prints exactly what it applied — believe the printout and the
resulting file size, not the flag. With shuffle on, smooth fields
(density, pressure) compress well; noisy radiation/beam variables less so.

## Measured record

| configuration | result |
| :--- | :--- |
| LaserSlab 2D cylindrical octree, 6 MB plotfile, 1245 leaves, 8 levels, 11 variables + 91 267×5 RayData | conversion < 1 s single rank; output 18 MB; gate PASS |

Larger-scale timings on production series are pending — send us numbers
and this table grows (it cites machine, rank count and cold cache like the
sdf2opmd tables do).
