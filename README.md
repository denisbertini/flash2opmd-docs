# flash2opmd documentation site

MkDocs-Material user documentation for **flash2opmd**, the FLASH HDF5
plotfile → openPMD (ADIOS2 BP5) converter:
<https://denisbertini.github.io/flash2opmd-docs/>

Same structure and publishing workflow as `sdf2opmd-docs`
(mkdocs-material + GitHub Pages via `.github/workflows/docs.yml`, strict
build in CI).

## Content sources (provenance)

| page | derived from |
|---|---|
| `docs/index, quickstart, mapping, cli, converting, faq` | [flash2opmd](https://github.com/denisbertini/flash2opmd) `README.md` + `MAPPING.md` (normative format map) |
| `docs/validation` | the LaserSlab octree gate run on `lasslab_hdf5_plt_cnt_0000` (11 variables, 13 695 blocks, 3 962 255 cells bit-exact) |
| `docs/hpc` | pp-flash container workflow (GSI `.sif`) |

Keep in sync: converter behavior changes (mapping, CLI, gate output
formats) must land in BOTH the repository docs and these pages;
`mkdocs build --strict` gates every push (dead links and broken nav fail
CI).

## Local preview

```sh
pip install 'mkdocs-material>=9.5'
mkdocs serve
```
