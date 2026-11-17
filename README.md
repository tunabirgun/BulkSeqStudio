# BulkSeq Studio

[![Release](https://img.shields.io/github/v/release/tunabirgun/bulkseq-studio?label=release&color=0b7285)](https://github.com/tunabirgun/bulkseq-studio/releases) [![Tests](https://github.com/tunabirgun/bulkseq-studio/actions/workflows/tests.yml/badge.svg)](https://github.com/tunabirgun/bulkseq-studio/actions/workflows/tests.yml) [![Python](https://img.shields.io/badge/python-3.11%2B-3776ab)](https://www.python.org/) [![Snakemake](https://img.shields.io/badge/snakemake-9.23.1-039475)](https://snakemake.readthedocs.io/) [![License](https://img.shields.io/badge/license-MIT-6c757d)](LICENSE)

BulkSeq Studio is a desktop application for Windows and Linux that manages bulk RNA-seq and microarray analyses through a recorded Snakemake workflow, starting from FASTQ files, public accessions, raw count matrices, supported microarray inputs or imported differential-expression results.

[Download from official releases](https://github.com/tunabirgun/bulkseq-studio/releases/latest) · [Handbook](https://tunabirgun.github.io/bulkseq-studio/) · [Changelog](CHANGELOG.md)

![BulkSeq Studio project page with the four-stage navigator](docs/assets/images/four-stage-navigator.png)

## Install and run

Download an x86-64 package from the release page and follow the [installation guide](https://tunabirgun.github.io/bulkseq-studio/guide.html).

- **Windows:** local analysis runs in WSL2. The automatic WSL2 setup needs Windows 10 build 19041 or later, or Windows 11. The installer and portable packages are unsigned.
- **Linux:** the AppImage requires glibc 2.38 or newer.
- **macOS:** there is no supported installer or verified native analysis backend.
- **Source:** Python 3.11+ and PySide6 6.11.2+; see [CONTRIBUTING.md](CONTRIBUTING.md).

1. Run **Check Environment** and resolve the reported backend problems.
2. Create a project outside the application directory, then review the input route, sample sheet, reference, comparison direction and resources.
3. Save the settings, run **Validate current run inputs**, inspect the dry-run plan and select **Start Run**.
4. Read the recorded checks in the results report before interpreting tables or figures.

The [tutorial](https://tunabirgun.github.io/bulkseq-studio/tutorial.html) covers the interface. The [synthetic example reports](https://tunabirgun.github.io/bulkseq-studio/examples/standard/results/reports/results_report.html) show how a report reads and are not biological validation.

### Cluster runs

The `bulkseq` command runs the same workflow as the interface, locally or on Slurm. `bulkseq run --exec-profile slurm` submits each step as a job from the login node; `bulkseq slurm-script --submit` runs the study in one allocation, for centres that bill whole nodes or refuse small jobs, and the online steps finish on the login node afterwards. Slurm options are project settings under `execution`, set with `bulkseq config set` or on the Compute resources page.

```bash
bash scripts/setup_wsl_bioenv.sh bulkseq full
bulkseq config set -C PATH execution.slurm_partition PARTITION
bulkseq config set -C PATH execution.slurm_account ACCOUNT
bulkseq slurm-script -C PATH --submit
bulkseq run -C PATH --cores 2                    # after the job, on the login node
```

Both modes were verified on a single-node test cluster only. Sites that forbid conda installs can use the Apptainer image defined in `packaging/apptainer/bulkseq.def`, which is built and self-tested in CI only. See [Run on a Slurm cluster](https://tunabirgun.github.io/bulkseq-studio/cluster.html) and [Cluster settings and commands](https://tunabirgun.github.io/bulkseq-studio/cluster-reference.html).

## Interpretation and limits

- DESeq2, edgeR, limma-voom and microarray limma support different design formulas, and inputs, annotation coverage and backend availability determine which modules run. An accepted formula is not necessarily a suitable scientific model. See the [input](https://tunabirgun.github.io/bulkseq-studio/inputs.html), [engine](https://tunabirgun.github.io/bulkseq-studio/engines.html) and [interpretation](https://tunabirgun.github.io/bulkseq-studio/interpreting.html) guides.
- Cross-study analysis needs compatible study-level inputs, at least two eligible studies and at least two samples per arm in each. Its restricted per-study model cannot replace a joint model with the necessary covariates, and combined-p and pooled-effect outputs use different testing families. See the [cross-study guide](https://tunabirgun.github.io/bulkseq-studio/meta-analysis.html).
- Missing or failed results are unavailable, not zero findings. Keep the project configuration, checks, logs and outputs together, because links in an HTML report can depend on them. See [checks](https://tunabirgun.github.io/bulkseq-studio/checks.html) and [outputs](https://tunabirgun.github.io/bulkseq-studio/outputs.html).

## Versions and upgrades

Release status: this documentation describes version 0.37.0. Scientific changes are listed in the [version notices](https://tunabirgun.github.io/bulkseq-studio/faq.html#version-notices) and the [changelog](CHANGELOG.md). Outputs from before 0.35.0 (alternative engines, enrichment) and pooled-effect adjusted values from before 0.34.0 may need review and recomputation; see the [upgrade guide](https://tunabirgun.github.io/bulkseq-studio/upgrade.html). Upgrading does not revise historical results. Close the application before installing an update, keep the original project and rerun input validation.

## Citation and license

Cite the software with [CITATION.cff](CITATION.cff) and record the version actually used. Questions go to [Discussions](https://github.com/tunabirgun/bulkseq-studio/discussions) and bug reports to [Issues](https://github.com/tunabirgun/bulkseq-studio/issues). Released under the [MIT License](LICENSE).
