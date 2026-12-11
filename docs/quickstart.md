# Quickstart

This page takes you from source code to a checked, readable openPMD series.
You need Linux, MPI and HDF5. First small run: about 30 minutes, mostly
compiling.

## 1. Build

What you need: MPI (OpenMPI, MPICH or Intel MPI), **openPMD-api 0.16 or
newer built with ADIOS2** (MPI-enabled), an MPI-enabled HDF5 (serial HDF5
is enough for reading plotfiles), CMake 3.22+, and a C++20 compiler.

**FLASH itself is not needed** — not at build time, not at run time. The
converter reads plain HDF5 files.

```sh
git clone https://github.com/denisbertini/flash2opmd
cd flash2opmd

cmake -B build -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DCMAKE_PREFIX_PATH="/path/to/openpmd;/path/to/adios2"
cmake --build build -j
```

This produces two programs:

| program | purpose |
| :--- | :--- |
| `build/flash2opmd` | the converter |
| `build/flash2validate` | the checker: proves converted data equals the plotfile, bit for bit |

!!! tip "Build inside the container you will run and analyze in"
    openPMD/ADIOS2 files are best read by a reader built against the same
    ADIOS2. Build flash2opmd in the same container (or with the same
    openPMD install) you later read the data with. See the
    [HPC playbook](hpc.md) for a container recipe.

## 2. Look inside a plotfile first

```sh
./build/flash2opmd --info -i /path/to/lasslab_hdf5_plt_cnt_0000
```

prints, for example:

```
  FLASH FLASH 4.8 | ndim=2 | geometry=cylindrical | time=0 dt=1e-15 nstep=1
  blocks=1655 leaves=1245 cells/block=(16,16,1)
  levels: 1:13 2:4 3:4 4:24 5:48 6:64 7:320 8:768
  variables: dens depo tele tion trad ye sumy cham targ pres lase
```

Works identically for checkpoints (`*_hdf5_chk_*` — same format, full
state variables). Nothing is written. Use it to see the exact variable names — they are what
`-f` matches and what Python later shows you.

!!! note "Short names are real names"
    FLASH plotfiles truncate variable names to 4 characters (`lase`, `ye`,
    `sumy`). The output keeps those names unchanged. `--info` is the truth
    about what exists.

## 3. Convert

```sh
# one plotfile
./build/flash2opmd -i /path/to/lasslab_hdf5_plt_cnt_0000 -o /path/to/series

# a whole series, 4 ranks working on each plotfile
mpirun -n 4 ./build/flash2opmd \
    -i /path/to/lasslab_hdf5_plt_cnt_0000 /path/to/lasslab_hdf5_plt_cnt_0100 \
    -o /path/to/series
```

!!! warning "Always write -o"
    Without `-o` the output lands next to your input files. The converter
    never touches the plotfiles themselves — they are opened read-only,
    always.

Each plotfile becomes one file in the output folder, named after the
**`nstep` stored inside the file** (not the digits in the filename — FLASH
counts these differently).

## 4. Check it (do not skip)

```sh
./build/flash2validate /path/to/series/simData_%07T.bp \
                       /path/to/lasslab_hdf5_plt_cnt_0000
```

```
  aux_RayData: 91267 rows x 5 columns bit-exact
GATE PASSED: 11 variables, 13695 blocks, 3962255 cells bit-exact; 0 failure(s)
```

The checker re-derives the whole grid model from the plotfile — origin,
cell sizes, every block's place — independently from the converter's code,
and compares every leaf block byte for byte. Run it once per machine and
configuration; details in [Validation](validation.md).

## 5. Read the data

See [Reading the output](reading-the-data.md) for Python snippets that
handle refinement (and its holes) correctly.
