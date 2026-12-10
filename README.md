# Netflix Movies and TV Shows — Data Cleaning Project

## 1. Project Overview

This project focuses on cleaning and preparing the Netflix Movies and TV Shows dataset using Python and Pandas.

The objective is to improve data quality by identifying missing values, correcting data types, standardizing duration information, checking duplicates, and exporting a cleaned dataset for further analysis.

## 2. Dataset Information

- **Dataset:** Netflix Movies and TV Shows
- **Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original Records:** 8,807 rows
- **Original Columns:** 12

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 4. Data Cleaning Process

The project includes the following steps:

1. Load the original dataset.
2. Inspect dataset structure using `head()`, `info()`, and `describe()`.
3. Identify missing values in each column.
4. Handle missing values in `director`, `cast`, `country`, and `rating` using `"Unknown"`.
5. Convert `date_added` into datetime format.
6. Extract numerical duration and duration units into separate columns.
7. Check duplicate rows and duplicate `show_id` values.
8. Validate data consistency.
9. Export the cleaned dataset into CSV format.

## 5. Missing Values Handling

| Column | Treatment |
|---|---|
| director | Filled with Unknown |
| cast | Filled with Unknown |
| country | Filled with Unknown |
| rating | Filled with Unknown |
| date_added | Preserved as missing |
| duration | Preserved as missing |

Missing values in `date_added` and `duration` were retained because the original information was unavailable.

## 6. Duration Transformation

The original `duration` column contains two different types of information:

- Movies: duration in minutes.
- TV Shows: duration in seasons.

Two additional columns were created:

- `duration_value`: numerical duration.
- `duration_unit`: duration unit (`min` or `Seasons`).

The original `duration` column was retained.

## 7. Project Structure

```text
Netflix-Data-Cleaning/
├── data/
│   ├── netflix_titles.csv
│   └── netflix_cleaned.csv
├── notebooks/
│   └── netflix_data_cleaning.ipynb
├── README.md
└── requirements.txt
```

## 8. Output

The cleaned dataset is saved as:

`data/netflix_cleaned.csv`

The Jupyter Notebook containing the cleaning process is saved as:

`notebooks/netflix_data_cleaning.ipynb`

## 9. Conclusion

This project demonstrates a practical data cleaning workflow using Python and Pandas. The resulting dataset is more structured and ready for exploratory data analysis (EDA) and further analytical tasks.

## 10. Project link
https://roadmap.sh/projects/cleaning-netflix-dataset