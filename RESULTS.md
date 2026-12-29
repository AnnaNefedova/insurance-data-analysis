# Insurance analysis — visual results

[← Project overview](README.md)

Visual report of the exploratory analysis, regression and educational classification experiment. The figures are exported from the executed project notebooks; no code needs to be run to view them.

## 1. Dataset profile

![Age and regional distributions](figures/customer-distributions.png)

Age and region provide context for the sample. There are 2,772 supplied rows and 1,435 exact repeats; the recorded sample composition may not represent a population.

## 2. Association between charges and smoking status

![Boxplot of insurance charges by smoking status](figures/charges-by-smoking-status.png)

The raw mean is 32,223 for smokers versus 8,418 for non-smokers in undocumented dataset units. The association persists after exact deduplication and is descriptive, not causal.

## 3. Predicting insurance charges

![Actual and predicted charges versus an ideal fit line](figures/actual-vs-predicted-charges.png)

The original held-out R² is 0.7482. Predictions track broad differences but depart from the ideal diagonal, especially for some large charges. MAE is 4,207.73 and RMSE is 6,182.23.

## 4. Classification and error analysis

![Original logistic regression confusion matrix](figures/confusion-matrix-original.png)

![Deduplicated logistic regression confusion matrix](figures/confusion-matrix-deduplicated.png)

On the raw test split the model identifies 96 of 176 smokers, with 341 false positives. Raw accuracy is 49.40% versus 78.85% for the majority-class rule; ROC AUC is 0.4958. The deduplicated model has ROC AUC 0.5453, still weak. These are separate test samples; neither model is suitable for real individual decisions.

## Interpretation and reproducibility

Full calculations: [EDA notebook](analysis.ipynb) and [modeling notebook](modeling.ipynb). The units and provenance of the data are unknown; the duplicate sensitivity analysis is not a controlled algorithm comparison.
