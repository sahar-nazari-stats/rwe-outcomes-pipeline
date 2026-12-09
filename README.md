# 30-Day Heart Failure Readmission: A Real-World Evidence Pipeline on Medicare Claims

**Status:** 🚧 In progress (December 2026). Data preparation is complete; cohort, outcome and models are next.

An end-to-end real-world evidence (RWE) workflow in Python, built on CMS's public synthetic Medicare claims. It goes from raw claims to a defined cohort, an outcome, predictive and survival models, validation, and a dashboard.

> **Important:** DE-SynPUF is *synthetic* data. CMS states it has very limited inferential value, so every number in this repository demonstrates the **method**, not clinical findings.

---

## Business question

**Among Medicare patients hospitalized for heart failure, who is readmitted to hospital within 30 days of discharge, and how soon?**

30-day readmission after heart failure is one of the outcomes CMS uses to assess and financially penalize hospitals. Hospitals and payers use risk models like this one to target follow-up care at high-risk patients.

## Data

[CMS 2008–2010 Data Entrepreneurs' Synthetic Public Use File (DE-SynPUF)](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-claims-synthetic-public-use-files/cms-2008-2010-data-entrepreneurs-synthetic-public-use-file-de-synpuf), **Sample 1**:

| File | Unit | Used for |
|---|---|---|
| Beneficiary Summary 2008 (2009, 2010 to follow) | One row per beneficiary per year | Demographics, age, death date, chronic conditions |
| Inpatient Claims 2008–2010 | One row per claim (segment) | Hospital stays, diagnoses, dates |

The raw files are public but not stored in this repository. See [`data/README.md`](data/README.md) for download instructions.

## Method (planned pipeline)

1. **Data preparation:** load, check and clean claims; one row per hospital stay ✅
2. **Cohort and outcome:** heart failure index stays; 30-day all-cause readmission ⏳
3. **Exploratory analysis:** readmission rate, patient characteristics (Table 1)
4. **Models:** logistic regression (30-day readmission); Cox model for time to readmission, with death as a competing risk
5. **Validation:** train/test split, AUC, calibration
6. **Dashboard:** interactive summary (Plotly)

## Progress so far

Notebook: [`notebooks/01_data_preparation.ipynb`](notebooks/01_data_preparation.ipynb)

**Beneficiary file (2008)**
- 116,352 beneficiaries, 32 variables. Age calculated at 2008-12-31 (mean 72.2, median 72.7; 16.4% under 65).
- Age-group shares match the CMS user manual's birth-year table to within ~0.1 percentage points, which confirms the date handling.

**Inpatient claims (2008–2010)**
- 66,773 claim rows for 37,780 patients, read with all codes as text to keep ICD-9 leading zeros and V codes.
- No discharge-before-admission errors. Admission and discharge dates are complete.
- Cleaned to **66,705 hospital stays** (one row per claim) by keeping the first claim segment.
- **Heart failure stays:** 3,393 stays among 3,159 patients, defined by primary diagnosis using the CMS heart failure measure code list (ICD-9 428.x, 402.x1, 404.x1, 404.x3).
- Days from each discharge to the patient's next admission calculated: 6,421 stays (all causes) are followed by an admission within 1–30 days.

## Data-quality findings

These shape the analysis and are documented in the notebook:

- **Birth dates are coarsened to the month.** All 116,352 fall on day 1, so age is accurate to about ±1 month.
- **Ages above ~90 are unreliable.** Counts barely fall between ages 90–95 and 95–100, unlike real populations (CMS suppressed and coarsened extreme values). Models will use age groups or cap age at 90.
- **Second claim segments carry inconsistent dates.** 68 claims had a second row (segment) whose admission date contradicted the claim's own length of stay, a synthetic-data artifact. Only segment 1 is kept.
- **Overlapping stays.** 1,807 stays overlap the patient's next stay and 290 are followed by a same-day admission (likely transfers). These will be merged into continuous hospital *episodes*, with readmission counted from the final discharge, consistent with CMS readmission measures.
- **End of follow-up.** Data ends 2010-12-31, so index stays will be limited to discharges on or before 2010-12-01 (full 30-day follow-up). The Cox model will censor at 2010-12-31.

## Next steps

- [ ] Merge overlapping and same-day stays into episodes
- [ ] Define heart failure index stays (discharged alive, by 2010-12-01) and the 30-day readmission outcome; handle deaths within 30 days
- [ ] Add predictors (age, sex, race, chronic conditions, prior admissions, length of stay) from the 2008–2010 beneficiary files
- [ ] Exploratory analysis and Table 1
- [ ] Logistic regression and Cox model (competing risk of death)
- [ ] Validation (AUC, calibration) and dashboard

## Repository structure

```
rwe-outcomes-pipeline/
├── notebooks/
│   └── 01_data_preparation.ipynb   # loading, checks, cleaning, HF stays, gaps
├── data/
│   └── README.md                   # how to download the CMS files (not stored here)
├── requirements.txt
└── README.md
```

## How to run

1. Download DE-SynPUF Sample 1 as described in [`data/README.md`](data/README.md) and extract it into `data/raw/`.
2. Create a virtual environment and install the requirements:
   ```
   python -m venv venv
   venv\Scripts\activate          # Windows (macOS/Linux: source venv/bin/activate)
   pip install -r requirements.txt
   ```
3. Start JupyterLab (`jupyter lab`), open `notebooks/01_data_preparation.ipynb`, and run all cells.

## Tools

Python 3.13 · pandas · NumPy · scikit-learn · lifelines · matplotlib · JupyterLab

## Author

**Sahar Nazari, PhD**, biostatistician (survival analysis, longitudinal and mixed models, health administrative data)
