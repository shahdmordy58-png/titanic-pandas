# Titanic: cleaning, transforming and analysing passenger data

A pandas walkthrough of the Titanic dataset that ships with Seaborn: 891
passengers, 15 columns, plenty of missing values. The notebook cleans the table,
answers four questions about who survived, and saves the result as a CSV ready
for a model.

## What the notebook does

1. **Load** the dataset with `seaborn.load_dataset("titanic")`.
2. **Inspect** the shape, dtypes and missing-value counts.
3. **Drop six columns** that are mostly empty or duplicate other columns
   (`deck`, `alive`, `embark_town`, `class`, `who`, `adult_male`).
4. **Fill missing values**: `age` from the median of the passenger's own
   `pclass` and `sex` group, `embarked` from the mode.
5. **Remove 118 duplicate rows**.
6. **Re-type and encode**: `sex` to 0/1, `survived` and `embarked` to
   categorical.
7. **Rename** `pclass`, `sibsp` and `parch` to readable names.
8. **Analyse** survival overall, by sex, by fare and by ticket class.
9. **Save** the cleaned table to `data/titanic_clean.csv` and reload it to
   confirm the round trip.
10. **Final check**: no missing values, no duplicates, expected columns present.

## Results

| Question | Answer |
| --- | --- |
| Cleaned dataset | 773 rows, 9 columns (from 891 x 15) |
| Overall survival rate | 41.53% |
| Survival by sex | 73.88% of women, 21.99% of men |
| Average fare by class | 1st 86.00, 2nd 21.89, 3rd 13.73 |
| Survival by class | 1st 64.11%, 2nd 50.61%, 3rd 26.00% |

Sex is the strongest single signal in the data, and survival rises steadily with
ticket class.

## Running it

```
pip install pandas seaborn jupyter
jupyter notebook titanic_cleaning_analysis.ipynb
```

The notebook reads the dataset from Seaborn, so no data file is needed. Running
the save section creates `data/titanic_clean.csv`.
