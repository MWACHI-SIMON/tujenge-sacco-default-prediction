# Findings — Tujenge SACCO Default Prediction

A plain-language summary. (Figures are from the synthetic dataset; the
*reasoning* is the point.)

## The question

Can we predict whether a loan defaults from borrower and loan characteristics
(age, income, credit score, amount, loan type)?

## The short answer

**No — not with this data.** The features show no usable relationship to default,
and only 41 loans had a known outcome to learn from. That is a legitimate
analytical result, honestly reported.

## How we know — three lines of evidence

**1. The outcome groups look the same.**
Average feature values for defaulted vs. repaid loans are nearly identical, and
where they differ they point the "wrong" way (defaulters had a slightly higher
average credit score). If the features drove the outcome, the groups would look
different. They don't.

**2. The model is never confident.**
Predicted default probabilities all cluster around 0.5 — the model effectively
shrugs at every loan, because the features give it nothing to separate on.

**3. Accuracy is below trivial baselines.**
Test accuracy was ~0.38 — worse than a coin flip (0.50) and worse than always
guessing "default" (~0.54). A model that loses to trivial baselines has found no
signal.

## A business point worth making

In lending, not all errors cost the same. A **missed default** (approving a loan
that goes bad) usually costs far more than a **false alarm** (declining a loan
that would have been fine). So when evaluating a credit model, the number of
missed defaults matters more than overall accuracy. This model missed more than
half the real defaults — disqualifying for real use.

## Why report a non-result at all?

Because manufacturing a "finding" from data that contains none is one of the
most damaging things an analyst can do. Recognising the absence of signal, and
saying so clearly, is a core professional skill — and the real value of this
project.

## What would make a trustworthy model

- A much larger sample (thousands of resolved loans, not 41).
- Features genuinely related to default behaviour.
- Validation beyond one small split (e.g. cross-validation).

## Caveats in one line

Small synthetic sample (41 resolved loans) + features unrelated to outcome →
demonstrate the workflow and the judgment, not a deployable model.
