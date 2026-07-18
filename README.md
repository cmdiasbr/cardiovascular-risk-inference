# Cardiovascular Risk Factors: A Statistical Inference Study

A short, focused statistical analysis of the UCI Cleveland Heart Disease dataset — testing which clinical variables actually differ between patients with and without heart disease, how large those differences are, and whether they hold up once adjusted for other variables in a logistic regression.

No black-box modeling here on purpose. The point is the inference: hypothesis tests, confidence intervals, effect sizes, and an interpretable model with odds ratios — the kind of statistical grounding that should sit underneath any ML model before you trust its outputs.

## Key findings

- **Max heart rate achieved** during the exercise stress test shows the largest effect (Cohen's d ≈ 0.94) — patients with disease reach a max heart rate roughly 19 bpm lower on average (p < 0.001).
- **Resting blood pressure** is significantly higher in the disease group, but the effect is small (d ≈ 0.31, p ≈ 0.009) — real, but weak as a standalone signal.
- **Chest pain type** is strongly associated with diagnosis (χ² test, p < 0.001) — counterintuitively, *asymptomatic* patients have the highest disease rate (73%), consistent with silent ischemia being common and dangerous precisely because it doesn't prompt patients to seek care.
- In an adjusted logistic regression (age, sex, max heart rate, ST depression, chest pain type), sex, ST depression, chest pain type and max heart rate all remain significant predictors — age is only borderline significant once the others are accounted for.

Full walkthrough, plots and code: [`cardiovascular_risk_inference.ipynb`](cardiovascular_risk_inference.ipynb).

## Running it

```bash
git clone https://github.com/cmdiasbr/cardiovascular-risk-inference.git
cd cardiovascular-risk-inference
pip install -r requirements.txt
jupyter notebook cardiovascular_risk_inference.ipynb
```

## Data

[UCI Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease), Cleveland Clinic subset — 303 patients, 13 clinical attributes plus diagnosis. Included in `data/` for reproducibility. This is a small, single-center dataset from 1988: good for illustrating a statistical workflow, not for drawing clinical conclusions about a modern, general population.

## Stack

Python, pandas, SciPy (hypothesis testing), statsmodels (logistic regression), matplotlib/seaborn.

## Author

**Camila Alves Dias** — Machine Learning Engineer & AI R&D Specialist
[Portfolio](https://cmdiasbr.github.io) · [LinkedIn](https://www.linkedin.com/in/camilalvesdias/) · [GitHub](https://github.com/cmdiasbr)
