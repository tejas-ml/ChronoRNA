# ChronoRNA

**Start here:** Download [ChronoRNA_Reviewed_Code.zip](./ChronoRNA_Reviewed_Code.zip), extract it, and open the extracted folder before running the commands below. The archive contains the complete checked source tree, tests, and instructions.

**Preprint:** [ResearchGate](https://www.researchgate.net/publication/418729289_When_do_external_RNA_kinetics_improve_compartment-level_forecasting_A_retrospective_benchmark_of_pulse-chase_and_fractionation_data).

ChronoRNA forecasts population-average labeled RNA abundance in the nuclear
and cytoplasmic compartments from early pulse–chase measurements. It does
not track individual cells or molecules, infer transport causally, or forecast
spatial coordinates. The original dynamics model and a guarded ridge model
with optional external kinetic covariates are included.

## Install

Tested with Python 3.10 on Linux. Create an isolated environment and install
the pinned dependencies. Choose the matching PyTorch build for your system;
the study used CPU PyTorch.

```sh
python3.10 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install --index-url https://download.pytorch.org/whl/cpu 'torch==2.6.0+cpu'
```

## Run without real data

```sh
export PYTHONPATH=src OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
python -m unittest discover -s tests -v
python scripts/demo.py
python src/tempo_forecast_v2.py --smoke-test
```

The demo and tests use synthetic fixture values to check the software, not to
establish biological accuracy. No public data or model checkpoint is needed.

## Reproduce the audited labeled-panel benchmarks

Download the author-provided inputs yourself, using [the data guide](docs/DATA.md),
then verify them before fitting. All paths below are relative to this root.

```sh
export PYTHONPATH=src OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
python scripts/check_inputs.py --assay hela
python docs/audit_hela_panel.py --out results/hela_labeled_panel_audit_v1
mkdir -p runs/hela
python docs/export_hela_labeled_checkpoint.py --replay results/hela_labeled_panel_audit_v1/v6 --out runs/hela/checkpoint.json
python src/chronorna_v6_export.py --checkpoint runs/hela/checkpoint.json --inputs runs/hela/hela_example_early_inputs.csv --output runs/hela/forecast.csv
```

Optional tissue replays use a different, two-hour TEMPOmap pulse:

```sh
python scripts/check_inputs.py --assay skin
python src/export_tempo_tissues.py
python docs/audit_skin_panel.py --out results/skin_labeled_panel_audit_v2
python src/tempo_tissue_benchmark.py cardiac
```

Use new output directories for reruns; archive readers should not silently
overwrite prior outputs. This source release intentionally contains no measured
inputs, measured early-only rows, gene-level results, trained weights, internal
server paths, manuscript or supplementary workbook files.

## Reproduce the two fractionation checks and five-row comparison

Follow [the fractionation guide](docs/FRACTIONATION.md) to rebuild the chrTT-seq
and SRP inputs, the original comparator predictions, and their v6 evaluations.
Cardiac v6 is a separately refitted model; after rebuilding the tissue inputs:

```sh
python -c 'from pathlib import Path; import chronorna_v6_prior as v; v.compare("cardiac", Path("results/chronorna_v6_external_prior_replay/cardiac"), v.external_features()[0])'
python scripts/rebuild_comparisons.py --out results/main_comparisons --plot
```

The summary and optional SVG regenerate the five fixed model/baseline rows
without selecting winners on test outputs or pooling assay scales. The raw
inputs and historical predictions are not embedded in this repository.

## Scope and measured findings

The HeLa labeled-panel replay forecasts 6 h from 0/1 h inputs, using 2/4 h
measurements for fit and selection. Hash-separated gene roles distinguish
fitting, development and scoring. On 179 evaluated genes, the guarded model
gave 0.04445 scaled MAE versus 0.04797 for development-tuned local ridge; 165
genes had external covariates. The final HeLa endpoint was previously inspected;
this is retrospective evidence, not independent validation. K562 TimeLapse-seq
measurements supply covariates only. They are from a different labeling protocol
and are not a validation cohort for the model they inform.

Do not pool different protocols or treat genes as independent experimental
runs. The broader benchmark did not establish general superiority: stronger
comparators won on cardiac TEMPOmap, the adjusted skin sensitivity analysis,
chrTT-seq and the SRP series. The stand-alone release supports reproduction of
the core labeled-panel TEMPOmap analyses and the two fractionation checks.
Separate scEU-seq, SLAM-seq and other exploratory pilots are not shipped. Publication-specific journal reports and
manuscript files are out of scope.

No license file is included. Public access to the code does not grant a reuse
license. Upstream data and third-party dependencies remain subject to their own
terms. No author scripts, publisher template, or dataset files are redistributed.
