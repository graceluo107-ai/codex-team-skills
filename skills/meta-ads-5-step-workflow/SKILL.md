---
name: meta-ads-5-step-workflow
description: Orchestrate the full Meta/Facebook ads 5-step workflow with mandatory user confirmation between steps. Use when the user asks to run the complete Meta投流5步法, automate the 5-step ads workflow, process a product/site through market research, differentiation, performance calculation, winning copywriting, and Advantage+ settings, or wants each step executed only after approval. This skill coordinates step1-market-research, step2-differentiation-positioning, step3-ad-performance-calculation, step4-winning-copywriting, and step5-advantage-plus-setting without merging their outputs.
---

# Meta Ads 5-Step Workflow

Use this skill as the controller for the 5-step Meta/Facebook advertising workflow.

The key rule:

> Complete one step, save its output, summarize it, then stop and wait for the user to confirm before continuing.

Do **not** run all five steps in one pass unless the user explicitly says to skip confirmations.

## The 5 Steps

Run the workflow in this exact order:

1. `step1-market-research`
   - Market research.
   - Ads Library 5-question method.
   - Multi-channel intelligence: Amazon/Shopee reviews, Reddit, TikTok, Google.

2. `step2-differentiation-positioning`
   - Differentiation positioning.
   - Customer pain-point reverse push.
   - Competitor blind spots.
   - Personal story / brand angle when relevant.

3. `step3-ad-performance-calculation`
   - AOV.
   - Break-even ROAS.
   - CPA / CAC.
   - Profit and performance comparison tables.

4. `step4-winning-copywriting`
   - Winning ad copy.
   - Powerful sentence.
   - Demand resonance.
   - Selling-point data.
   - CTA.
   - Complete examples.

5. `step5-advantage-plus-setting`
   - 2026 recommended Meta settings.
   - Advantage+ Shopping / Audience / Creative / Placements.
   - 3-step operation.
   - Launch and optimization plan.

## Mandatory Confirmation Gate

After every step, stop and ask for confirmation.

Use this checkpoint format:

```markdown
**Step {n} Complete**

已完成：{step name}
输出文件：[{filename}]({absolute path})

核心结论：
- {point 1}
- {point 2}
- {point 3}

请确认是否进入 Step {n+1}：{next step name}
```

Do not proceed to the next step until the user clearly confirms, such as:

- 继续
- 确认
- 下一步
- 进入第二步 / 第三步 / 第四步 / 第五步
- approved
- go on

If the user asks for changes, revise the current step output first, then ask for confirmation again.

## Required Inputs

At the start, collect or infer:

- Product/category.
- Brand name.
- Website.
- Target market.
- Sales channel.
- Price / cost / AOV if available.
- Any existing product files or screenshots.

If the user only provides a website and product category, start Step 1 with reasonable assumptions.

## Output Discipline

Each step must be a separate Markdown file.

Use these filenames:

```text
{Brand_or_Product}_第一步_市场调查.md
{Brand_or_Product}_第二步_差异化定位.md
{Brand_or_Product}_第三步_广告绩效测算.md
{Brand_or_Product}_第四步_爆单文案.md
{Brand_or_Product}_第五步_Advantage+设置.md
```

Do not merge steps into one document unless the user asks after all five steps are complete.

## Step Handoff Rules

### Step 1 to Step 2

Pass only:

- Competitor patterns.
- User pain points.
- Channel insights.
- First-batch ad angles.
- Risks and trust barriers.

Do not treat Step 1 as positioning. Step 2 must make strategic choices.

### Step 2 to Step 3

Pass:

- Product variants.
- Target pricing direction if known.
- Differentiated audience.
- Offer implications.

If price/cost data is missing, ask for it at the Step 3 checkpoint before calculating. Use assumptions only if the user approves.

### Step 3 to Step 4

Pass:

- AOV target.
- Break-even ROAS.
- Target CPA.
- Margin pressure.
- Bundle or upsell requirements.

Copy should reflect economics. If AOV must increase, Step 4 should write bundle/offer copy.

### Step 4 to Step 5

Pass:

- Winning message angles.
- Hook categories.
- Creative formats.
- Landing page promise.
- CPA / ROAS targets from Step 3.

Advantage+ settings should amplify the strongest message and creative signals.

## User Confirmation Behavior

If the user gives a broad command like “开始”, run Step 1 only.

If the user says “继续执行没有完成的步骤”, resume from the next unconfirmed step based on available files and conversation context.

If the user says “重新做第 n 步”, redo only that step and wait for confirmation again.

If the user says “全部做完”, clarify that the default workflow requires confirmation after each step. Ask whether to skip confirmation gates.

## Quality Bar

A successful workflow should feel like a guided operating system:

- One step at a time.
- One output file per step.
- Clear checkpoint after each step.
- User approves before moving forward.
- No step is merged or skipped silently.

