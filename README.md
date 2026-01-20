# Life-Insurance-FP-Data-Analysis

## Summary
Analysis of Financial Position (FP) for Life Insurance using OJK Statistik Asuransi (July 2025). Purpose: support internal supervision & showcase regulator-focused analytics.

## Data
- Source: `STATISTIK ASURANSI - Juli 2025.xlsx`, sheet `FP-Life Insurance`
- Cleaned: `data/clean/life_insurance_fp_clean.parquet`
- Validated: `data/validated/life_insurance_fp_validated.parquet`  *(used for EDA & insights — mandatory)*

## Notebooks
1. `02_data_loading.ipynb` — extraction + header normalization
2. `03_data_validation.ipynb` — schema checks, NaN, negatives, type coercion
3. `04_eda_life_insurance.ipynb` — EDA: totals, MoM, top accounts, volatility
4. `05_business_insight_ojk.ipynb` — insights, regulatory implications, recommendations

## How to run (local)
```bash
# create env
python -m venv venv
source venv/bin/activate    # or venv\\Scripts\\activate on Windows
pip install -r requirements.txt

# Run notebooks in order
jupyter notebook notebooks/02_data_loading.ipynb
# after cleaning -> save clean & validated parquet
jupyter notebook notebooks/03_data_validation.ipynb
jupyter notebook notebooks/04_eda_life_insurance.ipynb
jupyter notebook notebooks/05_business_insight_ojk.ipynb
