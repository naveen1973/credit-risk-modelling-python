# Credit Risk Modelling in Python

Building probability-of-default (PD) models on a consumer-loan portfolio — combining hands-on
Python data science with 20+ years of real-world credit-risk experience (Starling Bank, Columbia
Threadneedle, Fitch Ratings, EBRD).

Every step is framed not just as code, but against the governance context that matters in a bank:
**Basel IRB, IFRS 9, EBA guidelines, and the PD / LGD / EAD framework.**

---

## Why this project

Most credit-modelling tutorials stop at "the code runs." This portfolio deliberately goes further —
each cleaning decision, threshold, and treatment is **justified the way a model-development or
validation team would expect**, because data-quality choices directly affect a bank's capital and
provisioning. The aim is to demonstrate two things at once:

- **Python / data-science capability** — pandas, data cleaning, EDA, and (in later chapters)
  scikit-learn and XGBoost.
- **Domain judgement** — knowing *why* a treatment is defensible under regulatory model governance.

---

## The data

A consumer-loan dataset of **32,581 records × 12 features** — borrower attributes (age, income,
employment length, home ownership), loan attributes (amount, interest rate, grade, intent), and a
binary **`loan_status`** target (1 = default, 0 = non-default).

The portfolio default base rate is **~22%** — a realistic class imbalance for a credit book.

| Stage | File |
|-------|------|
| Raw input | [`data/cr_loan RAW DATA.csv`](data/cr_loan%20RAW%20DATA.csv) |
| Cleaned output (Chapter 1) | [`data/cr_loan_chapter1_clean.csv`](data/cr_loan_chapter1_clean.csv) |

---

## Chapter 1 — Exploring & Preparing Loan Data

📓 [`notebooks/01_data_exploration_and_prep.ipynb`](notebooks/01_data_exploration_and_prep.ipynb)

A full data-preparation pipeline, taking the raw file from 32,581 rows to a clean,
model-ready **31,679 rows × 12 columns with zero missing values**.

### What was done

- **Class-imbalance analysis** of the target, framed in Type I / Type II error terms (the asymmetric
  cost of approving a defaulter vs rejecting a good borrower).
- **Outlier treatment — `person_age`:** removed implausible ages (> 100).
- **Outlier treatment — `person_emp_length`:** rather than an arbitrary numeric cutoff, used a
  **cross-field consistency rule** — flagging records where implied start-of-work age
  (`age − employment_length`) was below 15. This isolated 2 genuine data errors (123 years'
  employment) while **preserving a valid 41-year record**. Broken values were *recoded to missing*
  (not dropped) to retain the rest of the loan record.
- **Missing-data handling — treated by materiality:**
  - `person_emp_length` (2.8% missing) → rows dropped.
  - `loan_int_rate` (9.6% missing) → **imputed at the median**, *not* dropped, because the
    missingness may be non-random — deleting it risks biasing the PD estimate.

### Selected findings

**Default rate rises monotonically with loan grade** — a textbook rank-ordering / discriminatory-power
check on the lender's internal grading:

| Grade | A | B | C | D | E | F | G |
|-------|---|---|---|---|---|---|---|
| Default rate | 10% | 16% | 20% | 59% | 64% | 70% | 98% |
| Loan volume | 10,370 | 10,183 | 6,319 | 3,555 | 952 | 236 | 64 |

**Home ownership is a strong stability signal** — and reveals a concentration risk:

| | OWN | MORTGAGE | RENT | OTHER |
|---|-----|----------|------|-------|
| Default rate | 7% | 12% | 31% | 31% |
| Volume | 2,410 | 13,090 | 16,072 | 107 |

Renters default at ~4.4× the rate of outright owners — and, being the **largest** segment, account
for roughly **73% of all defaults** in the book: the biggest exposure is also the highest-PD segment.

> Throughout, rates are always read alongside **volumes** — a 98% default rate on grade G is real but
> rests on only 64 loans, a small-cell caveat a risk manager would flag.

---

## Skills demonstrated

- **pandas** — filtering, `.loc` conditional assignment, `.fillna`, `.notnull`, cross-field rules
- **EDA** — `describe`, `crosstab` (with `normalize`), interactive **Bokeh** visualisation
- **Data-quality discipline** — measure-first, verify-after-every-transformation, defensible thresholds
- **Credit-risk framing** — PD, rank-ordering, concentration risk, IFRS 9 / Basel IRB data-quality
  expectations

---

## Repository structure

```
credit-risk-modelling-python/
├── README.md
├── requirements.txt
├── PROGRESS.md                 # running work log of chapter/exercise status & learnings
├── notebooks/
│   └── 01_data_exploration_and_prep.ipynb
└── data/
    ├── cr_loan RAW DATA.csv            # raw input
    └── cr_loan_chapter1_clean.csv      # cleaned output of Chapter 1
```

## Running it

```bash
python -m venv credit_risk_env
source credit_risk_env/bin/activate    # Windows: credit_risk_env\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01_data_exploration_and_prep.ipynb
```

---

## Roadmap

- [x] **Chapter 1** — Data exploration & preparation
- [ ] **Chapter 2** — Logistic regression for PD
- [ ] **Chapter 3** — Gradient-boosted trees (XGBoost) & model evaluation
- [ ] **Chapter 4** — Model selection, calibration & business application
- [ ] **Capstone** — an upload-loan-data → automated dashboard app (Python + Power BI)

---

## Author

**Naveen Ganpat** — 20+ years in credit risk and financial services (Starling Bank, Columbia
Threadneedle, Fitch Ratings, EBRD), building a Python data-science portfolio that pairs technical
delivery with regulatory domain expertise.
