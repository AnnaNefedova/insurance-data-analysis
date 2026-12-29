# Insurance Charges — Data Analysis and Modeling

**Anna Nefedova** · HSE University · Coursework, 2026

An exploratory and predictive analysis of an insurance dataset, including customer characteristics, charge distributions, linear regression, and a toy binary classification experiment. The portfolio emphasizes data-quality checks, reproducible evaluation and honest interpretation of model limitations.

## Data and key findings

- 2,772 records and 7 variables; no missing values.
- 1,435 repeated rows (1,337 distinct rows): analyzed the sensitivity of results to exact deduplication.
- Mean charges for smokers: 32,223 versus 8,418 for non-smokers (dataset units). The association remains after deduplication.
- Compared original integer encoding with one-hot encoding and training-only preprocessing.

### Linear regression — insurance charge prediction

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Original coursework baseline | 4,207.73 | 6,182.23 | 0.7482 |
| Deduplicated, one-hot pipeline | 4,221.53 | 6,274.39 | 0.7225 |

The second row uses a different train/test sample and is a sensitivity analysis, not a controlled improvement comparison.

### Logistic regression — educational smoking-status classification

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original logistic regression | 0.4940 | 0.2197 | 0.5455 | 0.3132 | 0.4958 |
| Deduplicated logistic pipeline | 0.5373 | 0.2320 | 0.5488 | 0.3261 | 0.5453 |

The classifier has limited discriminatory power; the majority-class baseline and confusion matrices are included in the notebook. The classification experiment is educational only and is not suitable for underwriting, eligibility, pricing, or deciding whether a person is truthful.

## Repository structure

- [analysis.ipynb](analysis.ipynb) — EDA and data-quality audit.
- [modeling.ipynb](modeling.ipynb) — regression, classification, confusion matrices, baseline comparison and sensitivity analysis.
- [data/insurance.csv](data/insurance.csv) — supplied coursework dataset.
- [requirements.txt](requirements.txt) — environment dependencies.

## Run locally

```bash
pip install -r requirements.txt
jupyter lab
```

Open the notebooks from the repository root and run all cells. Included aggregate outputs and plots were regenerated using the supplied CSV.

## Limitations

The original source, units and sampling mechanism remain undocumented. The dataset is included with the submitter's permission. Exact duplicates are identified, but their origin cannot be established. Group comparisons are unadjusted and do not establish causality. Models require substantially more validation before any real-world use.

**Tools:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn.

The original coursework used AI assistance to clarify programming techniques. The English portfolio presentation, methodological corrections, and additional data-quality sensitivity checks were prepared with AI assistance.
