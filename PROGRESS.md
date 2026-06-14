# Progress — Credit Risk Modelling in Python

Running summary of the DataCamp "Credit Risk Modelling in Python" course portfolio.
Last updated: 2026-06-13.

> **▶ Resume here (next session):** **Chapter 1 COMPLETE** — clean dataset (31,679 × 12, 0 nulls) saved to
> `data/cr_loan_chapter1_clean.csv`; notebook fully annotated; public GitHub repo live at
> https://github.com/naveen1973/credit-risk-modelling-python. **Next = Chapter 2: logistic regression for PD.**
> Also: start the Chapter 2 private Word doc (mirror the Ch.1 structure).

---

## Chapter 1 — Exploring and Preparing Loan Data
**Notebook:** `notebooks/01_data_exploration_and_prep.ipynb`
**Data:** `data/cr_loan RAW DATA.csv` (raw, 32,581 rows × 12 cols) → `data/cr_loan_chapter1_clean.csv` (31,679 × 12)
**Status:** ✅ Complete (notebook annotated; pushed to GitHub)

| # | Exercise | Status | Notes |
|---|----------|--------|-------|
| — | Setup & imports | ✅ Done | pandas, numpy, matplotlib, seaborn, bokeh |
| — | Load data + inspect (`head`, `shape`, `info`) | ✅ Done | 32,581 rows, 12 cols |
| — | Target balance (`loan_status` value_counts) | ✅ Done | Class imbalance ~78% non-default / 22% default |
| — | Interactive Bokeh scatter (loan_amnt vs age) | ✅ Done | Visual outlier spotting |
| 1 | Remove `person_age` outliers (age > 100) | ✅ Done | 5 rows dropped → 32,576 rows (cells 12–13) |
| 2 | `person_emp_length` outlier handling | ✅ Done | Cross-field rule `age − emp_length < 15`; 2 impossible rows (123,123) recoded to `NaN` via `.loc`; valid 41/age-78 kept. max → 41, nulls 895 → 897 |
| 3 | Missing data handling | ✅ Done | `person_emp_length` (2.8%) → dropped rows via `.notnull()` → 31,679 rows; `loan_int_rate` (9.6%) → imputed median via `.fillna()` (reassigned). All columns now 0 nulls. |
| 4 | (Optional) EDA: `pd.crosstab`, `.describe()` | ⬜ Optional | Rounds out lesson 1.1 for portfolio |
| 5 | Chapter 1 wrap-up + save cleaned dataset | ⬜ To do | Then compile Word-doc write-up |

### Key learnings (Chapter 1)
- Row counting: use `len(df)` or `df.shape[0]`, not `.count()` (which is per-column and skips NaNs).
- Filtering pattern: `df = df[df['col'] <= threshold]` to drop outliers.
- `len(mask)` counts ALL rows; to count matches use `len(df[mask])` or `mask.sum()`.
- `.loc[rows, col] = value` to overwrite cells safely (avoids chained-assignment / `SettingWithCopyWarning`).
  `.loc` = label/condition based; `.iloc` = integer-position based.
- Cross-field consistency checks (e.g. `age − emp_length ≥ 15`) beat arbitrary single-column cutoffs.

### Real World Connections (to compile into chapter write-up)
- _Outlier treatment (age):_ data quality / governance under Basel IRB & EBA model-risk
  expectations — implausible values must be scrubbed before PD modelling. _(expand in write-up)_
- _Employment-length outliers:_ (1) cross-field consistency rule vs arbitrary cutoff;
  (2) threshold sensitivity — 15→16 would wrongly blank ~738 valid borrowers; (3) recode-not-drop
  preserves the loan record (potential good credit retained); (4) legal-age check (min age 20 → ≥18,
  Consumer Credit Act). Tie to IFRS 9 / Basel IRB data-quality & EBA data-governance expectations.
- _Missing data:_ (1) differentiated treatment by materiality — drop emp_length (2.8%) vs impute
  loan_int_rate (9.6%); (2) "missing not at random" → why int_rate was imputed not dropped (IFRS 9 /
  Basel IRB representativeness); (3) median over mean for skewed financial variables; (4) verify-don't-
  assume — the `.fillna()` that looked done but wasn't, caught by re-checking nulls (model-validation
  discipline); (5) impute preserves sample (31,679 retained vs ~28,564 if dropped).

---

## Backlog / upcoming
- Remaining Chapter 1 exercises.
- Subsequent chapters as PDFs/screenshots are added to the folder.
- **GitHub repo:** scaffold structure, README, `.gitignore` (exclude `credit_risk_env/`), push.
- **Dashboard app:** upload-loan-data → auto-built dashboard, in Python and Power BI.
