# DVMC-APPNP

DVMC-APPNP predicts snoRNA–disease associations using dual-view matrix completion and RNA-side APPNP propagation.

The completion model learns RNA–disease compatibility from similarity and interaction-derived features. A separate APPNP branch propagates observed associations over the RNA similarity graph. A nonnegative propagation weight is estimated using inner validation pairs and held fixed during final model refitting.

## Getting started

Download `DVMC-APPNP.rar` from this repository and extract it. Open a terminal in the extracted directory containing `run_folds.py`.

### Installation

Use Python 3.8 or 3.9. Install PyTorch 1.13.1 for your CPU or CUDA environment, then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### Run

Run all three datasets:

```bash
python run_folds.py
```

Run dataset C only:

```bash
python run_folds.py --dataset C --output results/C
```

Run on the CPU:

```bash
python run_folds.py --device cpu --output results/cpu
```

CUDA is selected automatically when available. The default output directory is `results/main`. Use a new output directory for each run; existing directories are not overwritten.

## Project structure

```text
DVMC-APPNP/
├── datasets/
│   ├── P/
│   ├── B/
│   └── C/
├── protocol/
│   ├── manifest.json
│   ├── shared_splits_P.npz
│   ├── shared_splits_B.npz
│   └── shared_splits_C.npz
├── src/
│   ├── data.py
│   ├── model.py
│   ├── protocol.py
│   └── splits.py
├── requirements.txt
├── run_folds.py
└── README.md
```

## Datasets

| Dataset | RNA nodes | Diseases | Known associations | Source |
| --- | ---: | ---: | ---: | --- |
| P | 220 | 27 | 459 | Processed [PSnoD](https://doi.org/10.1093/bib/bbac240) benchmark used by [GCNMKLSDA](https://doi.org/10.1016/j.eswa.2025.130388) |
| B | 335 | 112 | 1010 | [GBDTSVM](https://doi.org/10.1016/j.compbiomed.2025.110219) release |
| C | 307 | 54 | 780 | [GCNMF-SDA](https://doi.org/10.1093/bib/bbaf453) release, with RNA similarity order corrected |

Each dataset contains three numeric matrices without headers or identifier columns:

- `relationship_matrix.csv`: RNA–disease association matrix.
- `snoRNA_sim.csv`: RNA similarity matrix.
- `disease_sim.csv`: disease similarity matrix.

Association rows correspond to RNA entries and columns to diseases. Ones denote recorded associations; zeros denote unlabelled pairs.

For dataset C, both axes of the Smith–Waterman RNA similarity matrix have been reordered to match the association row identifiers. Similarity values have not been recalculated.

Dataset B includes snoRNA host genes and other RNA types. Its headerless `snoRNA_name.csv` lists RNA names in matrix-row order. The headerless `disease_name.csv` contains zero-based matrix-column indices and disease names.

## Evaluation protocol

The release uses one fixed five-fold edge split with split seed 7. Each test fold contains equal numbers of held-out recorded associations and sampled unlabelled pairs.

Outer test pairs are excluded from supervised training and inner validation. Inner validation contains 10% of the outer-training positives and an equal number of unlabelled pairs, all excluded from inner training. Association-derived features are rebuilt from the associations visible at each fitting stage.

Keep the `protocol/` directory with the code. It contains the fixed sample sets and input-file hashes required by the runner. Before training, the program checks the data hashes and validates the saved splits. Preserve the numeric CSV contents, including formatting, to pass these checks.

## Outputs

Each selected dataset produces five folds:

- `fold_metrics.csv`: ROC AUC, average precision (AP), and propagation weight γ.
- `predictions/*.npz`: test pairs, labels, test scores, γ, and the full association score matrix.

AP is calculated using scikit-learn's `average_precision_score`, rather than trapezoidal PR-curve integration. Unlabelled test pairs receive label 0 for evaluation; they are not experimentally verified negatives.
