# Groundwork

Feature Engineering and Data Preprocessing capstone.

## Start here

1. Extract this ZIP archive.
2. Open `Feature_Engineering_Analysis.ipynb` in Jupyter or Google Colab.
3. Choose **Restart Kernel and Run All Cells**, or **Runtime > Run all** in Colab.

The complete source dataset is embedded and checksum-verified inside the notebook.
No separate data upload or personal folder path is required. The first cell installs
only missing packages; internet access is needed only if dependencies are absent.
Outputs are regenerated in `groundwork_results/` relative to the working directory.

The delivered notebook already contains executed outputs. If an untrusted notebook
blocks interactive output, trust it only after reviewing its code, then run it, or
open `groundwork_results/Groundwork_Interactive.html` directly in a browser. The
HTML dashboard includes its chart library and works without internet access.
Static charts and tables in the notebook provide an additional reading path.

## Contents

- `Feature_Engineering_Analysis.ipynb`: self-contained, executed analysis.
- `groundwork_results/processed_feature_engineering_dataset.csv`: 99,950 rows and
  15 numeric columns. Age, Salary and Bonus use StandardScaler.
- `groundwork_results/Feature_Engineering_Summary.pdf`: one-page findings and methods.
- `groundwork_results/Groundwork_Interactive.html`: offline interactive comparisons.
- `groundwork_results/preprocessing_audit.json`: source checksum, imputed source rows,
  IQR fences and removed rows, scalers, category mappings and numerical checks.
- `VALIDATION.json`: delivered execution and browser-check evidence.

Source row numbers in the audit are 1-based data rows, excluding the CSV header.
Source data were supplied with the assignment. A separate raw CSV is unnecessary
because the exact bytes are embedded in the notebook.

## Interpretation

The brief describes Department as ordinal and requests label encoding. LabelEncoder
is applied exactly as requested; its IDs do not establish an undocumented rank.
This distinction is highlighted at the start of notebook Section 05.
City uses all five one-hot columns;
Education omits Bachelor as the reference level. Only Age, Salary and Bonus are
scaled. Ratings and the binary flag retain their source coding. The assignment
has no target or predictive evaluation. Domain inconsistencies are documented,
not silently repaired. Future modeling requires training-only preprocessing and
may require different encodings or scaling.
