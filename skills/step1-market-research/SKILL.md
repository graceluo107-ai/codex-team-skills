---
name: step1-market-research
description: Create the first-step market research report for DTC or ecommerce products before Meta/TikTok/Google ad planning. Use when the user asks for “第一步市场调查”, “market research”, Ads Library research, Amazon/Reddit/TikTok/Google intelligence gathering, competitor mapping, review mining, user pain points, or first-batch ad angle discovery. Keep this skill limited to market investigation and do not write differentiation positioning.
---

# Step 1 Market Research

Use this skill to produce a first-step market research document for a product, category, website, or DTC launch idea. This skill answers: **Is there demand, who competes, what do users complain about, and what ad angles are worth testing?**

Do **not** do second-step positioning work here. Avoid final brand positioning, unique mechanism naming, deep psychological repositioning, or landing page rewrite strategy unless the user explicitly asks to continue to step 2.

## Inputs

Infer missing details when reasonable and mark assumptions:

- Product/category name.
- Target country or market.
- User’s website or product page, if provided.
- Sales channel: independent site, Amazon, TikTok Shop, Meta ads, Google ads.
- Product type and main variants.
- Known price range or target selling price.

If target market is missing, default to the user’s recent context or ask only when the assumption would materially change research.

## Required Research Behavior

- Browse for current market, competitor, retailer, platform, review, and safety/compliance signals because these change.
- Prefer official brand sites, major retailers, public recall/regulator pages, reputable review sites, Meta Ads Library, TikTok Creative Center, Google Trends, Amazon/Walmart/Target/Home Depot/Lowe’s pages, Reddit, and credible industry sources.
- Separate sourced facts from inference. Label estimates or inferred findings clearly.
- Include source links near the relevant claims or in a source list.
- Do not invent market size, CAGR, ad volume, review counts, recall details, or compliance requirements.
- If a source cannot be accessed, write “待补充” and list what to verify manually.

## Workflow

### 1. Define Scope

Clarify product boundaries before researching.

Examples:

- Steam clean: distinguish handheld steam cleaner, steam mop, canister steam cleaner, carpet/upholstery cleaner, garment steamer.
- Tool kit: distinguish cordless drill kit, drill + hand tool set, power tool combo kit, professional jobsite tools.

Output a short table:

| Type | Price band | Main use case | Representative competitors |
|---|---:|---|---|

### 2. Market Demand Signals

Collect evidence for demand:

- Search demand and seasonality.
- Retailer presence.
- Best-seller or review signals.
- Media/review site coverage.
- Social content trends.
- Purchase occasions and seasonal nodes.

Do not over-focus on abstract market size if the user is preparing ads. Connect demand to practical buying scenarios.

### 3. Competitor Landscape

Map competitors by tier:

- Category leaders.
- Mid-market/common household brands.
- Budget/value players.
- White-label marketplace sellers.
- Emerging DTC/TikTok brands.

Use this table:

| Brand/Product | Type | Price band | Channel | Core message | Weakness/opportunity |
|---|---|---:|---|---|---|

### 4. Ads Library 5-Question Analysis

Use Meta Ads Library as a manual research framework. If live ad pages cannot be fully accessed, provide search terms and a tracking template.

Answer:

1. Who is advertising?
2. Who are they selling to?
3. What sales arguments do they use?
4. What creative formats are they using?
5. Where do they send traffic?

Include suggested search terms and a table:

| Brand | Active ads | Long-running ads | Main product | Promo | Landing page |
|---|---:|---|---|---|---|

### 5. Multi-Channel Intelligence

Cover these channels:

- Amazon/ecommerce reviews: mine good reviews, bad reviews, mid reviews.
- Reddit/forums: mine authentic objections, use cases, skepticism, alternatives.
- TikTok/short video: identify hooks, before/after moments, visual proof, comment questions.
- Google/Search/Trends: identify high-intent keywords and problem questions.

For each channel, output:

- What users praise.
- What users complain about.
- What they fear or doubt.
- What ad/message implications follow.

### 6. User Personas

Create 3-5 personas grounded in the research.

Each persona should include:

- Who they are.
- Use case.
- Pain points.
- Buying motivation.
- Ad angle.

### 7. First-Batch Ad Angles

End with a testable ad angle table:

| Angle | Hook | Core promise | Creative format |
|---|---|---|---|

These are not final positioning. They are market-derived test directions for later messaging and positioning.

### 8. Risks and Verification Checklist

List:

- Product risks.
- Compliance/safety risks.
- Review/return risks.
- Trust risks.
- Claims to avoid until verified.
- What to verify before step 2.

## Output Requirements

- Write in Chinese unless the user requests otherwise.
- Save a Markdown file in the current working directory unless the user asks for another location.
- Use a clear deterministic filename, for example:
  - `{Product}_第一步_市场调查.md`
  - `{Brand}_第一步_市场调查.md`
- Keep step 1 separate from step 2. Do not include final differentiation positioning.
- Include a source list.

## Final Recommendation Language

Use one of:

- 建议测试：market demand is clear and risks are manageable.
- 谨慎测试：demand exists but compliance, safety, price, trust, or competition requires validation.
- 暂不建议：weak demand, saturated market without credible opening, or serious unresolved risk.
