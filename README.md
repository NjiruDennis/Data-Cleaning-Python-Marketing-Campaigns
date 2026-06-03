# Data Cleaning with Python - Marketing Campaign Dataset

## Table of Contents

* [Project Overview](#project-overview)
* [Data Source](#data-source)
* [Tools Used](#tools-used)
* [Data Cleaning/Preparation](#data-cleaningpreparation)
* [Data Cleaning Steps](#data-cleaning-steps)
* [Results/Findings](#resultsfindings)
* [Limitations](#limitations)

## Project Overview

This project demonstrates a comprehensive data cleaning pipeline applied to a messy marketing campaign dataset using Python. The goal is to transform raw, inconsistent, and error-prone data into a clean, analysis-ready dataset by systematically identifying and resolving data quality issues including duplicates, inconsistent formats, logical errors, outliers, and mixed data types.
Dataset sourced from Kaggle: [Global Superstore Dataset](https://www.kaggle.com/datasets/fatihilhan/global-superstore-dataset)

## Data Source

The primary dataset used for this project is a **marketing campaign dataset** containing **2,020 rows** and **12 columns**, covering campaign performance data across multiple digital marketing channels including Facebook, Instagram, TikTok, Google Ads, and Email. Fields include campaign ID, campaign name, start and end dates, channel, impressions, clicks, spend, conversions, and active status.

## Tools Used

* **Python** - Data Cleaning and Transformation [Download here](https://www.python.org/downloads/)
* **Pandas** - Data manipulation and analysis [Download here](https://pandas.pydata.org/)
* **NumPy** - Numerical operations and array handling [Download here](https://numpy.org/)
* **Jupyter Notebook** - Interactive development environment [Download here](https://jupyter.org/)

## Data Cleaning/Preparation

The raw dataset contained multiple data quality issues requiring systematic resolution:

* **Duplicate columns** - The dataset contained two versions of the Clicks column with different naming conventions
* **Inconsistent date formats** - Start dates appeared in mixed formats including YYYY-MM-DD HH:MM:SS, DD/MM/YYYY, and YYYY-MM-DD
* **Mixed boolean values** - The Active column contained inconsistent representations including Y, Yes, True, 1, No, False, and 0
* **Currency formatting** - The Spend column contained dollar signs and inconsistent numeric formatting
* **Missing values** - Null values present across multiple columns including Conversions
* **Logical integrity errors** - Records where clicks exceeded impressions, and records where end dates preceded start dates
* **Outliers** - Extreme spend values distorting the distribution
* **Whitespace in column names** - Leading and trailing spaces in column headers

## Data Cleaning Steps

### Step 1: Loading and Initial Inspection
Loaded the dataset and inspected shape, column names, data types, and initial data quality issues.

### Step 2: Column Name Standardisation
Stripped leading and trailing whitespace from all column names and converted to lowercase for consistency.

### Step 3: Removing Duplicate Columns
Identified and removed duplicate columns, retaining only the first occurrence of the Clicks column.

```python
df = df.loc[:, ~df.columns.duplicated()]
```

### Step 4: Date Format Standardisation
Converted all date columns to a consistent YYYY-MM-DD format using Pandas datetime parsing, handling multiple mixed input formats.

### Step 5: Standardising Boolean Values
Mapped all inconsistent representations of the Active column to a unified True/False boolean format.

```python
active_map = {'Y': True, 'Yes': True, 'True': True, '1': True, 1: True,
              'No': False, 'False': False, '0': False, 0: False}
df['active'] = df['active'].map(active_map)
```

### Step 6: Logical Integrity - Clicks vs Impressions
Identified and flagged records where clicks exceeded impressions, which is a logical impossibility.

```python
impossible_clicks_mask = df['clicks'] > df['impressions']
print(df.loc[impossible_clicks_mask, ['campaign_id', 'clicks', 'impressions']].head(3))
```

### Step 7: Logical Integrity - Time Travel Dates
Identified records where end date preceded start date and corrected them by setting end date to 30 days after start date.

```python
time_travel_mask = df['end_date'] < df['start_date']
df.loc[time_travel_mask, 'end_date'] = df.loc[time_travel_mask, 'start_date'] + pd.Timedelta(days=30)
```

### Step 8: Outlier Handling - Winsorizing
Applied IQR-based Winsorizing to cap extreme spend values at the upper fence (Q3 + 3 * IQR), preserving the records while limiting the distortion caused by outliers.

```python
Q1 = df['spend'].quantile(0.25)
Q3 = df['spend'].quantile(0.75)
IQR = Q3 - Q1
upper_limit = Q3 + (3 * IQR)
df.loc[df['spend'] > upper_limit, 'spend'] = upper_limit
```

### Step 9: Feature Extraction from Strings
Extracted the campaign season from the campaign name column using regex pattern matching, creating a new Season feature for downstream analysis.

```python
df['season'] = df['campaign_name'].str.extract(r'Q\d_([^_]+)')
```

## Results/Findings

After completing the full cleaning pipeline, the dataset was transformed as follows:

* **Duplicate columns** removed, reducing from 12 to 11 clean columns
* **All dates** standardised to a consistent YYYY-MM-DD format across 2,020 records
* **Active column** unified from 6 inconsistent representations to a clean True/False boolean
* **Spend column** cleaned of currency symbols and numeric formatting inconsistencies
* **Logical integrity errors** identified and corrected, including time travel date errors in 3 records
* **Outlier spend values** capped using Winsorizing, with extreme values such as $500,000 reduced to the statistically derived upper limit of $8,603.54
* **New Season feature** extracted from campaign names using regex, enabling campaign seasonality analysis
* **Final clean dataset**: 2,020 rows, 11 columns, analysis-ready

## Limitations

* Logical integrity fixes such as the 30-day end date correction are rule-based assumptions and may not reflect the true intended campaign duration in all cases.
* Winsorizing caps outliers rather than removing them, which is appropriate for preserving sample size but may still slightly influence aggregate spend metrics.
* The dataset does not include campaign performance outcomes such as revenue or ROI, limiting the scope of downstream analysis to operational metrics only.
* Missing values in the Conversions column were not imputed, meaning any conversion-based analysis will work on a reduced subset of records.
