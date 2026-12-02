# Exploratory Data Analysis

**Python · pandas · NumPy · Matplotlib · Seaborn**

This repository contains two exploratory data analysis notebooks I worked on while learning to examine datasets with Python. I used descriptive statistics and visualizations to inspect distributions, missing values, outliers and relationships between features.

## Projects

### 🚗 MPG — Vehicle fuel efficiency

[View notebook](mpg/mpg_analysis.ipynb)

I explored how vehicle characteristics such as weight, horsepower and model year relate to fuel economy. The notebook includes summaries, grouped statistics, plots and correlation analysis.

### 🍷 Wine Quality

[View notebook](wine_quality/wine_quality_analysis.ipynb)

I examined physicochemical measurements and quality scores, comparing distributions and correlations with pandas, Matplotlib and Seaborn.

## Running the notebooks

```bash
python -m venv .venv
# Activate the environment
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Both notebooks read a CSV file from their own directory. See [DATA_SOURCES.md](DATA_SOURCES.md) for dataset download links and expected filenames.

These analyses were part of my guided data science practice.
