# Insurance Charges — Data Analysis and Modeling

**Anna Nefedova** · HSE University · Coursework, 2026

An exploratory and predictive analysis of an insurance dataset, including customer characteristics, charge distributions, linear regression, and a toy binary classification experiment. The portfolio emphasizes data-quality checks, reproducible evaluation and honest interpretation of model limitations.

**[Visual report — all charts](RESULTS.md)** · [Exploratory notebook](analysis.ipynb) · [Modeling notebook](modeling.ipynb)

## Research questions

1. Which observed customer characteristics are associated with insurance charges?
2. How well does linear regression estimate charges on a held-out sample?
3. Does the educational smoking-status classifier improve on a simple majority-class rule, and how sensitive are results to duplicate records?

## Selected visual results

![Insurance charges by smoking status](figures/charges-by-smoking-status.png)

The average charge is about 3.8 times higher for smokers in the supplied sample. The difference is not adjusted for other factors and is not a causal effect.

![Actual and predicted insurance charges](figures/actual-vs-predicted-charges.png)

The baseline regression captures the broad structure of charges, with held-out R² of 0.7482. The classification task is less successful: raw accuracy of 49.40% is lower than the majority-class baseline of 78.85%, and ROC AUC is near 0.5. [See the full visual error analysis, including confusion matrices.](RESULTS.md#4-classification-and-error-analysis)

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

- [RESULTS.md](RESULTS.md) — full visual report and interpretation.
- [figures/](figures/) — standalone PNG figures.

- [analysis.ipynb](analysis.ipynb) — EDA and data-quality audit.
- [modeling.ipynb](modeling.ipynb) — regression, classification, confusion matrices, baseline comparison and sensitivity analysis.
- [data/insurance.csv](data/insurance.csv) — supplied coursework dataset.
- [requirements.txt](requirements.txt) — environment dependencies.

## View the project

Start with the images in this README or open the [visual report](RESULTS.md) to browse all figures. The notebook is the reproducible code-and-analysis artifact; GitHub normally renders it as a notebook. If the notebook opens as raw JSON or its preview fails, use the standalone visual report or open the notebook in Jupyter.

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
