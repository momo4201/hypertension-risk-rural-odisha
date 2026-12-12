# Hypertension Risk in Diabetic Patients: A Rural Community Study in Odisha

Analysis code for the abstract *"Community-based assessment of hypertension risk in diabetic patients: study among a rural community residing in Odisha"*.


## Objective
To study how fasting blood sugar (FBS) and sex are associated with hypertension (HTN) among adults in a rural village of Odisha.

## Methods
- **Data:** 393 records. FBS is available for 64 of them.
- **HTN definition:** systolic BP ≥ 140 mmHg or diastolic BP ≥ 90 mmHg.
- **Statistics:** Shapiro-Wilk, Spearman correlation, Mann-Whitney U, t-test and chi-square.


## Key results
| Finding | Result |
|---|---|
| HTN prevalence | 42.49% |
| HTN in females vs males | 49.7% vs 36.3% (χ² = 6.64, p = 0.010) |
| Mean FBS, HTN (n = 16) vs no HTN (n = 48) | 194.81 ± 57.68 vs 161.69 ± 55.64 mg/dL (Mann-Whitney p = 0.017) |



## Repository structure
```
├── notebooks/hypertension_analysis.ipynb   # full analysis with outputs
├── data/README.md                          # data description (data not included)
├── requirements.txt
└── LICENSE
```

## How to run
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/hypertension_analysis.ipynb
```
The notebook needs the dataset, which is not public.

## Data availability and privacy
The dataset contains patient health information, so it is not included in this repository. Requests for access can be made to the authors and depend on ethical and institutional approval.
