---
name: step3-ad-performance-calculation
description: Calculate Meta ad performance and ecommerce break-even metrics for DTC products. Use when the user asks for “第三步算广告绩效”, AOV, Break Even ROAS, CPA, CAC, ROAS, gross margin, net margin, ad budget viability, three core ad metrics, profit tables, or performance comparison tables before scaling Meta/Facebook ads. Keep this skill separate from market research, positioning, copywriting, and Advantage+ settings.
---

# Step 3 Ad Performance Calculation

Use this skill to turn product economics into clear Meta ad performance targets. This skill answers: **Can this product afford paid ads, what CPA is acceptable, what ROAS breaks even, and what numbers decide whether to scale or stop?**

Do not do market research, positioning, creative writing, or Advantage+ setup here.

## Required Inputs

Ask for missing values only when calculations cannot proceed. If values are missing but estimates are acceptable, mark them as assumptions.

- Product name.
- Selling price or price tiers.
- AOV, or bundle/cart assumptions.
- Product cost / landed cost.
- Shipping cost paid by brand.
- Payment fee.
- Platform/app/transaction fees.
- Return rate and return handling cost.
- Discount rate or coupon assumption.
- Target market and currency.
- Current or expected CPA / ROAS / conversion rate if available.

## Core Formulas

Use these formulas:

```text
Gross profit = AOV - COGS
Gross margin = Gross profit / AOV

Contribution before ads =
AOV - COGS - fulfillment cost - payment fee - return reserve - discount cost - platform fees

Break-even CPA = Contribution before ads
Break-even ROAS = AOV / Contribution before ads

Ad cost per order = AOV / ROAS
Net profit = Contribution before ads - Ad cost per order
Net margin = Net profit / AOV

Required ROAS for target net margin =
AOV / (Contribution before ads - AOV * target net margin)
```

For payment fee, if not provided, use assumption:

```text
Payment fee = AOV * 3% + $0.30
```

For return reserve:

```text
Return reserve = return rate * return handling cost
```

## Output Structure

Write a Markdown report in Chinese unless requested otherwise.

Use filename:

```text
{Brand_or_Product}_第三步_广告绩效测算.md
```

Include these sections:

1. Executive summary.
2. Input assumptions.
3. Unit economics.
4. AOV and bundle analysis.
5. Break-even ROAS and CPA.
6. Three core ad metrics.
7. Scenario table.
8. Decision rules.
9. What to improve before scaling.

## Three Core Ad Metrics

Always explain these three:

### 1. AOV

AOV determines how much ad cost the product can carry. If AOV is low, use bundles, quantity breaks, accessories, upsells, or free-shipping thresholds.

### 2. Break-even ROAS

Break-even ROAS tells the minimum ROAS required to avoid losing money after product cost, shipping, fees, returns, and discounts.

### 3. CPA

Break-even CPA tells the maximum cost per purchase. Compare actual CPA to break-even CPA and target CPA.

## Required Tables

### Input Table

| Item | Value | Notes |
|---|---:|---|

### Unit Economics Table

| Metric | Formula | Value |
|---|---|---:|

### Scenario Table

Use at least three scenarios:

| Scenario | ROAS | CPA | Net profit/order | Net margin | Decision |
|---|---:|---:|---:|---:|---|
| Upside | | | | | |
| Base | | | | | |
| Pressure | | | | | |

### Performance Comparison Table

| Actual metric | Target | Status | Action |
|---|---:|---|---|

## Decision Rules

Use clear rules:

- If actual CPA is below target CPA and purchase volume is stable: test scale.
- If CTR is good but CVR is weak: fix landing page or offer.
- If CPM is high and CTR is weak: fix creative angle.
- If ATC is strong but purchase is weak: fix price, shipping, trust, checkout, or offer.
- If ROAS is below break-even for 3-5 days with enough spend: pause or rebuild angle.

## Output Quality Bar

The result should let the user answer:

- What CPA can I afford?
- What ROAS breaks even?
- What ROAS gives profit?
- What AOV do I need?
- Which metric is killing performance?
- Should I scale, optimize, or pause?

