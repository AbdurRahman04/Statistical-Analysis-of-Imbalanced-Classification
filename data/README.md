# Data and result provenance

The [project report](../Statistical%20Analysis%20of%20Imbalanced%20Classification.pdf) reviews the experiments from [Dixon and Rahman (2023)](https://doi.org/10.3390/make5040095). The companion notebook and dashboard use the following files from their [archived source repository](https://github.com/JDixon-ECE/Document-Classification/tree/3789e91e2c5eb7790e81ca0972562c0807c157ab). Raw article sentences are downloaded from the source by the notebook.

| File in the original archive | Purpose |
| :--- | :--- |
| [COVID_Iterations.csv](https://github.com/JDixon-ECE/Document-Classification/blob/3789e91e2c5eb7790e81ca0972562c0807c157ab/classifier/COVID_Iterations.csv) | 15,000 MEDFULL result rows across 5 topics, 5 classifiers, 6 techniques, 5 train/test splits and 20 subsample sizes. |
| [COVID_Subset_Iterations.csv](https://github.com/JDixon-ECE/Document-Classification/blob/3789e91e2c5eb7790e81ca0972562c0807c157ab/classifier/COVID_Subset_Iterations.csv) | 600 archival Subset rows across development and test evaluations. Exactly 100 development baseline rows duplicate other rows. The dashboard and summaries use 500 distinct rows. |
| [COVID_Train_Set.csv](https://github.com/JDixon-ECE/Document-Classification/blob/3789e91e2c5eb7790e81ca0972562c0807c157ab/classifier/COVID_Train_Set.csv) | Original Subset training sentences and binary labels used to fit fresh models. |
| [COVID_Test_Set.csv](https://github.com/JDixon-ECE/Document-Classification/blob/3789e91e2c5eb7790e81ca0972562c0807c157ab/classifier/COVID_Test_Set.csv) | Original Subset test sentences and labels used for the fresh holdout evaluation. |

The dashboard uses the CSV column names for the reported metrics and presents means after applying the filters. MEDFULL subsamples increase from 5% to 100%. The Subset iteration numbers 1 through 10 correspond to 10% through 100%. The development split has no recorded SMOTE or NearMiss scores. When comparing techniques in the notebook, matching configurations share the same subsample size, classifier, topic and split as applicable.

Fresh runs in the notebook use a seeded TF–IDF pipeline. They remove exact normalized sentence overlap between train and test, remove inconsistent labels for identical sentences within a split, and fit preprocessing and resampling on training data only. The original sentence export has no document identifiers, so exact sentence filtering cannot check for overlap between related sentences from the same article. Fresh ROC AUC uses model probabilities. The notebook records the sample counts and settings for each independent rerun of the code.

Use the reference paper for scholarly citation and the [author archive](https://github.com/JDixon-ECE/Document-Classification/blob/3789e91e2c5eb7790e81ca0972562c0807c157ab/LICENSE) for its software license. The linked source corpora may have their own terms.
