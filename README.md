# Exploratory Data Analysis (EDA)

**Python · pandas · NumPy · Matplotlib · Seaborn**

Two **guided exploratory data analysis exercises** exploring data distributions, missing values, outliers and relationships between variables.

## Studies

### 🚗 MPG — Vehicle fuel efficiency

[Open notebook](mpg/mpg_analysis.ipynb)

Uses descriptive statistics, data-quality checks, grouped summaries and visualizations to explore the relationship between vehicle characteristics and fuel economy.

### 🍷 Wine Quality

[Open notebook](wine_quality/wine_quality_analysis.ipynb)

Uses summaries, frequency distributions, group comparisons, correlation analysis, box plots and heatmaps to inspect wine measurements and quality.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Run locally

```bash
python -m venv .venv
# Activate the environment, then:
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open each notebook from its own directory and run cells in order, with the corresponding local CSV file.

## Scope and reproducibility

- These are **guided learning exercises**, not independent research projects or production models.
- Correlations are exploratory and do not imply causation.
- The original notebooks currently lack explanatory Markdown sections; the code and visualizations illustrate the analysis. This is a future documentation improvement.
- Dataset source versions and redistribution permissions have not been individually verified; see [DATA_SOURCES.md](DATA_SOURCES.md).
- Dependency versions are not pinned, so exact reproduction across environments is not guaranteed.
