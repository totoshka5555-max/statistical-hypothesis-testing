# Statistical Hypothesis Testing

An educational notebook for descriptive and inferential statistics on anthropometric measurements, divided into three age groups. The focus is statistical methodology rather than predictive modeling.

## Methods

- Data preprocessing and conversion from inches/pounds to metric units.
- Descriptive statistics, sample comparisons and distribution visualization.
- Grubbs' outlier test, parameter estimates and confidence intervals.
- Pearson chi-square goodness-of-fit, one-sample t-test, and chi-square tests of homogeneity and independence.

## Data

The original notebook expects `heightweight.csv` with columns `sex`, `ageYear`, `heightIn` and `weightLb`. The input file was not included in the supplied project folder. Use a copy only if you know the original source and are permitted to share it. The dataset and individual-level cached outputs are intentionally not included.
## Getting started

Install Python 3 and Jupyter. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

On Windows, activate the environment using `.venv\Scripts\activate`.

Open `statistical_analysis.ipynb` after placing the permitted CSV in the repository root. The notebook structure was checked, but the analysis has not been rerun because the original dataset is missing. This is a coursework exercise, not medical or population-level evidence.
