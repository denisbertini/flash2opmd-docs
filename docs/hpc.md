# HPC playbook

One rule above all: **build and run in the same environment you will read
the data in.** ADIOS2 files are safest read by a reader linked against the
same ADIOS2. On clusters that usually means one container for FLASH runs,
conversion and analysis.

## Container recipe (pp-flash style)

If you FLASH in the GSI-style `pp-flash` container (or any image with
parallel HDF5, MPI, ADIOS2 and openPMD-api ≥ 0.16), building
flash2opmd inside it is three commands:

```sh
git clone https://github.com/denisbertini/flash2opmd
cd flash2opmd
cmake -B build -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx
cmake --build build -j
```

If openPMD-api is not already in the image, add it with
`conda install -c conda-forge openpmd-api` or build it from source against
the image's ADIOS2 — never install a second ADIOS2 next to the existing
one.

??? warning "Check the ADIOS2 engine is what you think"
    `python3 -c "import openpmd_api; print(openpmd_api.available_engines())"`
    must show `adios2`. If your analysis stack uses a *stock* ADIOS2 while
    you converted with a *forked* one (e.g. a BigDataGreen/bbstage build),
    the files can open silently with wrong content. One environment, one
    ADIOS2, everywhere.

## A full submission (generic SLURM)

```bash
#!/bin/bash
#SBATCH --job-name=flash2opmd
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=8
#SBATCH --time=01:00:00
singularity exec /path/to/flash_dev.sif bash -c '
  cd /scratch/me/flash2opmd
  ./build/flash2opmd -i /work/RUN/RUN_hdf5_plt_cnt_0* \
                     -o /scratch/me/RUN_opmd &&
  ./build/flash2validate "/scratch/me/RUN_opmd/simData_%07T.bp" \
                         /work/RUN/RUN_hdf5_plt_cnt_0000'
```

Quote the `'%07T'` pattern — shells eat `%` in some configurations and
sbatch eats nothing you forgot to quote.

## Sizing

* Wall time: conversion is I/O-bound and fast (sub-second for 10 MB-class
  plotfiles; budget by total plotfile bytes at a few hundred MB/s per job
  as a starting estimate, then measure).
* Output size: AMR level grids pad holes, so expect roughly the leaf-data
  volume plus a level-dependent overhead (reference run: 6 MB → 18 MB).
  `--compress lz4:5` usually wins that game on smooth fields.
* Ranks: see [Parallelism & speed](parallelism.md).

## After the job

Archive: the `.bp` folder **plus** the gate output plus the exact command
line. See [Validation — how to trust a PASS](validation.md).
