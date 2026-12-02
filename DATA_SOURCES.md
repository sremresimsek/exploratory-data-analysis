# Dataset Sources

The datasets are not stored in this repository. To run the notebooks, download each dataset and save it using the expected path below.

| Notebook | Dataset | Download | Local path |
| --- | --- | --- | --- |
| MPG | Auto MPG | [UCI Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg) · [CSV copy (Hugging Face)](https://huggingface.co/datasets/scikit-learn/auto-mpg/blob/main/auto-mpg.csv) | `mpg/mpg.csv` |
| Wine Quality | Wine Quality (WineQT) | [Wine Quality Dataset — Kaggle](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset) | `wine_quality/wine_quality.csv` |

## Notes

- **MPG:** The CSV copy has the same numeric `origin` coding as the notebook's original dataset, but its header uses `model year` and `car name`. Before saving it as `mpg/mpg.csv`, rename those columns to `model_year` and `name`, respectively. The Seaborn MPG CSV is not a drop-in replacement because it stores `origin` as country names.
- **Wine Quality:** Download `WineQT.csv` from Kaggle and rename it to `wine_quality.csv`. The dataset includes an `Id` column, as in the original notebook.
- These are identified dataset sources matching the local file structures; the original download revisions were not checksum-verified. Follow the download sites' licensing terms.
