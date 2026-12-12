# VCMI 1.7.5 — Windows x64 build

This small repository downloads the upstream VCMI 1.7.5 source itself, applies the combined custom patch, builds Windows x64, and publishes the resulting package as a GitHub Actions artifact.

## Files to upload

- `.github/workflows/vcmi-1.7.5-windows.yml` — required GitHub Actions workflow.
- `vcmi-1.7.5-combined.patch` — combined hero experience-growth and creature-bank day-scaling patch.
- `README.md` — these instructions.

There is no `patches/` subfolder. The only required directory is `.github/workflows/`; GitHub requires this exact path to discover the workflow.

## Setup from a phone

1. Create a new empty GitHub repository.
2. Upload the three files while preserving the `.github/workflows/` path for the workflow file.
3. Commit the files to the repository's default branch.
4. Open **Actions** and check the run named **VCMI 1.7.5 - Windows x64 custom build**. You can also start it manually with **Run workflow**.

You do **not** need to upload, fork, or store VCMI source code in this repository. On each run, the workflow checks out the pinned upstream VCMI source revision and its submodules into the temporary GitHub-hosted runner, verifies the revision, applies the patch, and builds the project.

## Build output

After a successful run, download the Windows x64 package from **Actions → workflow run → Artifacts**. Debug symbols are uploaded separately when available.

## Patch contents

- Configurable hero experience-gap growth percentage in `config/gameConfig.json`, defaulting to 20%.
- Day-limited reward/guard variants for creature banks, including serialization and runtime handling.

A successful patch-application check does not guarantee a successful Windows compilation; the first GitHub Actions run is the definitive build test.
