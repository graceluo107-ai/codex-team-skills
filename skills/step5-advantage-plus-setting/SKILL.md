---
name: step5-advantage-plus-setting
description: Create fifth-step Meta Advantage+ settings guidance for DTC ecommerce ads. Use when the user asks for “第五步 Advantage+ 设置”, Advantage+ campaign setup, Meta 2026 recommended settings, Advantage+ Shopping, Advantage+ Audience, Advantage+ Creative, budget setup, placements, attribution, retargeting, catalog, Pixel/CAPI, or 3-step operation for Meta ad account settings. Keep this skill separate from market research, positioning, performance calculation, and copywriting.
---

# Step 5 Advantage+ Setting

Use this skill to translate product strategy, ad economics, and creative assets into Meta Advantage+ setup guidance.

Do not create market research, positioning, or copywriting unless needed as a brief input check.

## Important Currency

Meta settings change over time. For current UI names, policy details, or new Advantage+ features, verify with official Meta Business Help pages when the user asks for current or 2026-specific setup.

## Core Principle

Advantage+ can amplify signals, but the brand must provide correct signals:

- Clear conversion event.
- Clean Pixel/CAPI data.
- Strong creative variations.
- Matching landing page.
- Accurate product catalog.
- Viable CPA/ROAS targets.

## Inputs

Collect:

- Product/brand.
- Website or sales channel.
- Target market.
- Pixel/CAPI status.
- Catalog status.
- Budget range.
- AOV / CPA / break-even ROAS from step 3.
- Creative assets from step 4.
- New customer vs retargeting goal.
- Current campaign structure if any.

## Output File

Write a Markdown file:

```text
{Brand_or_Product}_第五步_Advantage+设置.md
```

## Workflow

### 1. Setup Readiness Check

Audit:

- Pixel installed.
- CAPI installed.
- Purchase, Initiate Checkout, Add to Cart, View Content events.
- Catalog ready.
- Landing page matches ad promise.
- Creative quantity sufficient.
- Offer and economics viable.

Use a table:

| Item | Status | Action |
|---|---|---|

### 2. Campaign Type Decision

Recommend campaign structure:

- Manual Sales campaign for controlled message/creative testing.
- Advantage+ Shopping Campaign for algorithmic purchase exploration.
- Retargeting campaign when warm audience is large enough.

Explain when not to use Traffic or Engagement as primary campaign goals.

### 3. Advantage+ Audience

Recommend:

- Broad target country.
- Advantage+ Audience enabled when appropriate.
- Audience suggestions as signals, not hard limits.
- Avoid over-narrow targeting unless data proves it.

Provide suggested audience signals relevant to the product.

### 4. Advantage+ Placements

Recommend Advantage+ Placements when assets are prepared for:

- 9:16 Reels/Stories.
- 1:1 square.
- 4:5 feed.

Warn if creative is not properly cropped or text-safe.

### 5. Advantage+ Creative

Categorize:

| Setting | Recommendation | Reason |
|---|---|---|

Include:

- Standard enhancements.
- Text combinations.
- Music.
- Cropping.
- Background/image generation if available.

Be careful with automatic changes that may distort product claims, crop key visuals, or create unsupported text.

### 6. Budget and Scaling

Use step 3 metrics to create budget rules.

Include:

- Small budget structure.
- Medium budget structure.
- Larger budget structure.
- 20%-30% scale rule.
- When to pause.
- When to refresh creative.

### 7. Attribution and Events

Recommend attribution windows and event priority based on product buying cycle.

Default ecommerce guidance:

- Optimize for Purchase when data allows.
- Watch ATC/IC during cold start but do not optimize forever to weak events.
- Use 7-day click / 1-day view when appropriate, unless strategy suggests otherwise.

### 8. Retargeting and Existing Customers

Define:

- Website visitors.
- Product viewers.
- Add to cart.
- Initiate checkout.
- Video viewers.
- Engagers.
- Purchaser exclusion.

Provide retargeting message themes, but do not write full copy unless asked.

### 9. 3-Step Operation

Always include a practical 3-step operation:

1. Prepare signals: Pixel/CAPI, catalog, events, landing page, creative.
2. Launch structure: Manual Sales + Advantage+ Shopping + optional retargeting.
3. Optimize: read metrics, shift budget, refresh creative, scale winners.

### 10. 14-Day Launch Plan

Provide:

- Day 1-3: check delivery and events.
- Day 4-7: identify weak/strong creative.
- Day 8-10: budget optimization.
- Day 11-14: second creative batch and scale decision.

### 11. Mistakes to Avoid

Include:

- Treating Advantage+ as a magic button.
- Over-narrow targeting.
- Too many campaigns with small budget.
- Weak creative variations.
- Changing during learning phase too frequently.
- Optimizing to cheap clicks.
- Landing page mismatch.

## Output Quality Bar

The user should know:

- Which campaign types to run.
- Which Advantage+ settings to enable or watch carefully.
- How much budget to start with.
- What to check in the first 14 days.
- How to decide scale, optimize, or pause.

