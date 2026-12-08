# Data Preprocessing: Titanic Dataset

Notebook: `preprocessing.ipynb` — data: `Titanic-Dataset.csv` (891 passengers, 12 columns).

## Steps
1. Load the data and inspect its shape and types.
2. Find missing values: Cabin (687, 77.10%), Age (177, 19.87%), Embarked (2, 0.22%).
3. Compare dropping rows: `dropna(how="any")` keeps only 183 rows; `dropna(how="all")` drops none.
4. Drop `Cabin` (too sparse to impute).
5. Impute `Age` with the median per Pclass/Sex group and `Embarked` with the mode.

The result is `df_clean`, with 891 rows, 11 columns and no missing values.

## Run
```
pip install -r ../../requirements.txt jupyter
jupyter notebook preprocessing.ipynb
```
