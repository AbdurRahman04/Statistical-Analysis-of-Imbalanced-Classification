# Statistical Analysis of Imbalanced Classification

A project on how training size and resampling affect the classification of biomedical research text. Explore the MEDFULL and Subset experiments, read the project report and its reference study, or run a fresh text classification experiment in Colab.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Statistical-Analysis-of-Imbalanced-Classification/blob/main/Imbalanced_Classification.ipynb)

**[Open the interactive results explorer](https://abdurrahman04.github.io/Statistical-Analysis-of-Imbalanced-Classification/)**

[![Animated replay of archived classification results](docs/classification-preview.gif)](https://abdurrahman04.github.io/Statistical-Analysis-of-Imbalanced-Classification/)

| Resource | What you can do |
| :--- | :--- |
| [Project report](Statistical%20Analysis%20of%20Imbalanced%20Classification.pdf) | Read the June 2024 project report, including the study design and statistical comparisons. |
| [Reference paper](https://doi.org/10.3390/make5040095) | Read the 2023 journal article by Jose Dixon and Md. Mahmudur Rahman. |
| [Original code, data and results](https://github.com/JDixon-ECE/Document-Classification/tree/3789e91e2c5eb7790e81ca0972562c0807c157ab) | Access the authors’ archived scripts, sentence datasets and experiment scores. |
| [Reproduction notebook](Imbalanced_Classification.ipynb) | Analyze the archived scores and run new models on the archived Subset train and test data. |
| [Data and methodology notes](data/README.md) | Check the inputs, archived score definitions, duplicate handling and fresh evaluation protocol. |

## Explore the results

Choose **MEDFULL** or **Subset**, then select a classifier, evaluation split and metric. Use **Play** or the slider to review the archived scores as the subsample grows. Select a sampling method beside the chart to see its difference from the baseline without resampling, in percentage points. MEDFULL also supports topic and training split filters.

The explorer contains 15,000 MEDFULL scores and 500 unique Subset scores. The recorded techniques are no resampling, NearMiss, random oversampling, random undersampling, SMOTE and Tomek links. The metrics are precision, recall, archived AUC and accuracy.

## Run the notebook

Open Colab and choose **Runtime → Run all**. The notebook reads the source files from the authors’ public archive. The default experiment evaluates three models and three sampling choices at two training fractions. Set `full_grid = True` to run all five classifiers and six sampling choices at three fractions. Fresh scores are exported to `fresh_subset_results.csv`.

The HTML explorer also runs locally when you download the repository and open `docs/index.html` in a current browser.
