# Tujenge SACCO — Loan Default Prediction (Python)

A machine-learning workflow that builds and rigorously evaluates a loan
default-prediction model for a fictional Kenyan SACCO — and demonstrates the
analytical judgment to recognise when a model should *not* be trusted.

> **Data note:** *Tujenge SACCO* is fictional and the dataset is fully synthetic,
> created for portfolio purposes. No real client data is used.

This is the second project in a series. The first,
[Tujenge SACCO SQL Analysis](https://github.com/MWACHI-SIMON/tujenge-sacco-sql-analysis),
explores the same data in SQL.

---

## Objective

Predict whether a loan will **default** (vs. be repaid) from borrower and loan
characteristics: age, income, credit score, loan amount, and loan type.

## Headline Finding

**The available features carry no usable predictive signal for default in this
dataset**, and the resolved-loan sample is very small (41 loans). The project
therefore demonstrates two things:

1. A complete, correct modeling pipeline — EDA, encoding, a stratified
   train/test split, logistic regression, and rigorous evaluation.
2. The judgment to **recognise and clearly report a non-result** rather than
   overfit a story onto noise — a core professional skill.

Most junior portfolios show only models that "worked." This one shows the
discipline to evaluate honestly and state limits plainly.

## Approach

| Stage | What happens |
|---|---|
| Data load | Pull loans joined to borrower attributes from MySQL via SQLAlchemy |
| EDA | Isolate resolved loans (Paid/Default); compare feature averages by outcome |
| Prepare | Define target (Default = 1), one-hot encode loan type, avoid data leakage |
| Model | Stratified 70/30 split; logistic regression (interpretable baseline) |
| Evaluate | Accuracy, confusion matrix, precision/recall — interpreted in business terms |

## Why the "no signal" conclusion is well-founded

Three independent lines of evidence agree:

1. **EDA** — Paid and Default groups have near-identical feature averages.
2. **Predicted probabilities** cluster around 0.5 (the model is never confident).
3. **Accuracy (~0.38)** falls below both a coin flip and a naive "always predict
   default" baseline.

## Business-aware evaluation

The analysis highlights that in lending, a **missed default** (a bad loan
approved) typically costs far more than a **false alarm** (a good loan declined),
so the confusion-matrix cell for missed defaults matters more than raw accuracy.

## Skills Demonstrated

- Pulling and joining SQL data into pandas
- Exploratory data analysis and feature/target preparation
- One-hot encoding; avoiding **data leakage**
- Train/test split with **stratification** and a fixed `random_state`
- Logistic regression with scikit-learn
- Evaluation with accuracy, **confusion matrix**, precision/recall — and
  **honest, business-aware interpretation**
- Secure credential handling (`.env`, not hard-coded)

## Files

| File | Purpose |
|---|---|
| `tujenge_default_prediction.ipynb` | The full analysis notebook (code + narrative) |
| `findings.md` | Plain-language summary of the result and its limits |
| `requirements.txt` | Python packages used |
| `.env.example` | Template for the database credential variable |

## Running it

1. Load the SACCO data into a MySQL database named `banking` (see the SQL project).
2. Create a `.env` file with `DB_PASSWORD=your_password` (see `.env.example`).
3. `pip install -r requirements.txt`
4. Run the notebook top to bottom.

## Next iteration

A planned follow-up regenerates the dataset with realistic signal (defaults
correlated with credit score, income, and amount) to show the same pipeline
producing a model that genuinely discriminates — demonstrating both sides:
recognising no signal, and modelling effectively when signal exists.
