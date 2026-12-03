# Predicting Late E-commerce Deliveries

## Overview

This project investigates whether late e-commerce deliveries can be predicted early enough to support operational intervention.

Using the public Olist Brazilian e-commerce dataset, the analysis compares prediction at three points in the order fulfilment process:

1. **Stage 1: Order placement**
2. **Stage 2: Order approval**
3. **Stage 3: Carrier handover**

The central aim is not simply to maximise predictive performance, but to examine the trade-off between **how accurately a late delivery can be predicted and how early that warning can be generated**.

---

## Research Question

> **How does the ability to predict late delivery change as information becomes available through order fulfilment, and how early can a useful warning be generated?**

---

## Why Prediction Timing Matters

Information about an order becomes progressively available during fulfilment.

An earlier prediction provides more time to intervene but has less information available. A later prediction may be more accurate because additional information is known, but the opportunity to act is reduced.

The project therefore treats prediction timing as part of the modelling problem rather than evaluating a single model at one point in the process.

---

## Dataset

The project uses the public **Olist Brazilian e-commerce dataset**.

Data from multiple related sources is prepared and combined to create an order-level analytical dataset, including information relating to:

- orders
- order items
- products
- customers
- sellers
- payments
- geographical locations

The target is a binary classification indicating whether an order arrived after its estimated delivery date.

Customer, seller and product identifiers in the source data are anonymised.

---

## Data Preparation

The analysis includes:

- data-quality assessment
- datetime preparation
- definition of the valid modelling population
- target construction
- missing-value investigation
- order-level feature engineering
- product and order-item aggregation
- geographical feature engineering
- seller-to-customer distance calculation
- payment feature preparation
- predictor eligibility assessment
- data-leakage controls

Predictors are restricted according to when the underlying information would realistically have been available.

---

## Staged Prediction Design

The three modelling stages use the same development and evaluation populations while changing the information available to each model.

| Prediction Stage | Point in Fulfilment | Predictors |
|---|---|---:|
| Stage 1 | Order placement | 11 |
| Stage 2 | Order approval | 15 |
| Stage 3 | Carrier handover | 16 |

The modelling population contains:

- **77,867 training orders**
- **18,603 test orders**

This allows changes in performance to be interpreted as changes associated with information availability rather than changes in the underlying evaluation population.

---

## Modelling Approach

The modelling process includes:

1. majority-class baseline
2. logistic regression
3. Random Forest comparison
4. validation-led model and threshold decisions
5. evaluation on a held-out temporal test set

The workflow uses preprocessing pipelines for numerical and categorical features.

Because late deliveries form the minority class, evaluation does not rely on overall accuracy alone.

Measures include:

- precision
- recall
- F1 score
- balanced accuracy
- ROC-AUC
- average precision
- precision-recall curves
- confusion matrices

---

## Key Findings

### Prediction changes across fulfilment

**Stage 1** provides weaker but genuinely early warning.

**Stage 2** requires additional elapsed time without materially improving discrimination.

**Stage 3** provides the strongest prediction, but the order has already progressed to carrier handover.

The results therefore show that the operationally most useful prediction point cannot be selected from predictive performance alone.

---

## Decision Threshold

For the final Stage 3 logistic-regression evaluation, a validation-selected threshold of **0.55** produced:

| Outcome | Test Result |
|---|---:|
| Alerts generated | 1,241 |
| Late deliveries identified | 358 |
| False-positive alerts | 883 |
| Late deliveries missed | 661 |
| Precision | 0.288 |
| Recall | 0.351 |

The corresponding confusion matrix is:

```text
[[16701, 883],
 [  661, 358]]
