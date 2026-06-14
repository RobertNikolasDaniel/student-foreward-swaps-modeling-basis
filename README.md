# Student Forward Rate, Forward Swap, and Basis Modeling Engine

## Overview

This project is an educational fixed-income modeling tool that transforms a zero-coupon yield curve into discount factors, forward rates, forward swap rates, and forward-swap basis relationships.

The objective is not to replicate institutional pricing systems, but to provide a transparent framework for understanding how fixed-income curves are transformed into tradable rates and relative value metrics.

The model emphasizes intuitive mechanics, formula transparency, and visualization rather than market conventions, calendars, day-count adjustments, or production-grade infrastructure.

---

# Educational Purpose

This project demonstrates:

* Zero Curve Construction
* Discount Factor Modeling
* Forward Rate Extraction
* Forward Swap Rate Construction
* Forward-Swap Basis Analysis
* Curve Transformation Mechanics

The goal is to show how a single set of zero rates can be transformed into multiple fixed-income structures using simple mathematical relationships.

---

# Model Workflow

```text
Zero Rates

↓

Discount Factors

↓

Forward Rates

↓

Forward Swap Rates

↓

Forward-Swap Basis

↓

Visualization
```

---

# Inputs

The model requires annual continuously compounded zero rates.

Example:

| Year | Zero Rate |
| ---- | --------- |
| 1    | 4.00%     |
| 2    | 4.15%     |
| 3    | 4.25%     |
| 4    | 4.35%     |
| 5    | 4.45%     |
| 6    | 4.55%     |
| 7    | 4.65%     |
| 8    | 4.75%     |
| 9    | 4.85%     |
| 10   | 4.90%     |

---

# Discount Factor Engine

Each zero rate is converted into a discount factor using continuous compounding.

## Formula

DF = e^(-zt)

Where:

* DF = Discount Factor
* z = Zero Rate
* t = Time in Years

## Interpretation

A discount factor represents the present value of one future dollar discounted at the corresponding zero rate.

Example:

```text
1 Dollar received in 10 years

↓

Discounted by the 10Y zero rate

↓

Present Value Today
```

---

# Forward Rate Engine

The model converts discount factors into annualized forward rates.

## Formula

f = LN(DFnear / DFfar) / (Far Year - Near Year)

Where:

* DFnear = Near Discount Factor
* DFfar = Far Discount Factor

## Example

1Y → 10Y Forward Rate

```text
LN(DF1 / DF10) / 9
```

## Interpretation

The forward rate represents the implied annualized rate between two future dates implied by the discount curve.

---

# Forward Swap Engine

The model converts discount factors into forward swap rates.

## Formula

Swap Rate =

(DFnear - DFfar)

/

(Sum of Coupon-Date Discount Factors)

## Example

1Y → 5Y Forward Swap

```text
(DF1 - DF5)

/

(DF2 + DF3 + DF4 + DF5)
```

## Interpretation

The forward swap rate represents the fixed coupon that equates the present value of a future fixed-leg cash flow stream with a future floating-leg cash flow stream.

---

# Forward-Swap Basis Engine

The model compares forward rates and forward swap rates.

## Formula

Basis = Forward Swap Rate - Forward Rate

## Interpretation

The basis measures the difference between:

```text
Single Future Funding Rate

vs

Multi-Period Coupon Stream
```

This relationship can provide insight into:

* Curve Shape
* Coupon Averaging Effects
* Forward Curve Structure
* Relative Value Relationships

---

# Outputs

The model produces:

## Zero Curve

Visual representation of the input zero rates.

## Discount Curve

Visual representation of discounted future dollars.

## Forward Curve

Implied annualized forward rates extracted from the discount curve.

## Forward Swap Curve

Implied forward swap rates derived from future coupon streams.

## Forward-Swap Basis Curve

Difference between forward rates and forward swap rates across maturities.

---

# VBA Functionality

The workbook includes VBA-based chart scaling.

Purpose:

* Automatically adjusts chart axis bounds
* Removes unnecessary whitespace
* Improves chart readability
* Supports dynamic user inputs

This allows visualizations to remain clean regardless of the shape of the input curve.

---

# Design Philosophy

This project was intentionally designed as an educational modeling tool rather than a production trading system.

The emphasis is on:

* Simplicity
* Transparency
* Formula Visibility
* Mechanical Understanding

rather than:

* Day Count Conventions
* Payment Calendars
* Market Settlement Rules
* Institutional Infrastructure

The objective is to help students understand how zero curves are transformed into forward curves, swap curves, and relative value relationships through straightforward mathematical operations.
