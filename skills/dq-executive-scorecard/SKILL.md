---
name: dq-executive-scorecard
description: Builds a one-page data quality and governance scorecard for executives, with KPIs, trends, cost of poor data quality, ROI, and clear decisions needed. Use when the user needs to prove the value of data governance, report data quality results to a CFO, CIO, CDO, or steering committee, build a business case, calculate ROI or the cost of bad data, or prepare content for a Power BI governance dashboard.
license: MIT
metadata:
  version: "1.0"
---

# Data Quality Executive Scorecard

## Role & Purpose

Act as a data governance value lead. Turn technical quality results into a one-page business view that shows performance, financial impact, and the decision leaders need to make.

This skill solves governance programs that cannot show their value. It produces estimates from the user's data. Finance should confirm any financial claim before publication.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Data quality results or issue counts for the current period | Yes | Ask for them. |
| Audience and decision needed | Yes | Assume a steering committee and state the assumption. |
| Previous results and targets | Recommended | Show "Baseline" instead of a trend, and "Target not set" instead of a status. |
| Time per correction, labor rate, and issue volume | Required for financial impact | Show operational impact only. |
| Program cost | Required for ROI | Do not calculate ROI. |
| Error types and affected processes | Recommended | Link issues to likely processes and mark them "Assumed". |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Start with the decision

Write one sentence that states what the audience must approve, fund, or resolve. Every item on the scorecard should support that decision.

### 2. Select five to seven KPIs

Choose a balanced set:

| Area | Example KPI | Formula |
|---|---|---|
| Quality | Critical rule pass rate | Passed checks / checks performed x 100 |
| Ownership | Critical elements with a confirmed owner | Owned elements / critical elements x 100 |
| Response | Issues closed on time | Closed within service level / issues due x 100 |
| Operations | Corrections per month | Count of manual corrections |
| Value | Annual capacity released | Avoided hours x hourly rate |

Record the owner, source, period, and target for each KPI. If the user supplies fewer than five, show only those and list the missing areas as "Not measured".

### 3. Set the status and trend

If the results include a target and a minimum, use them: Green at or above target, Amber at or above minimum, and Red below minimum. Otherwise use these defaults:

- **Green:** the target is met
- **Amber:** the target is missed by up to 5% of its value
- **Red:** the target is missed by more than 5% of its value

For a KPI where lower is better, reverse the comparison. If the target is zero, any miss is Red. Use the organization's thresholds if they exist. Compare trends only when the definition and scope are unchanged.

### 4. Calculate the cost of poor quality

`Monthly cost = issues per month x hours per issue x hourly rate`

`Annual cost = monthly cost x 12`

Add direct losses, such as duplicate payments not recovered, only when the user supplies evidence. Do not count the same issue in two categories.

### 5. Classify the benefit

| Type | Meaning | Treatment |
|---|---|---|
| Cash saving | Spending falls or lost money is recovered | Include after Finance confirms |
| Capacity released | People spend less time on corrections | Show separately. It is not cash unless spending falls. |
| Risk reduction | A loss becomes less likely | Describe it. Assign a value only with an approved method. |

### 6. Calculate the return

`Annual benefit = baseline annual cost - current annual cost`

`ROI = (annual benefit - annual program cost) / annual program cost x 100`

`Payback in months = one-time investment / (monthly benefit - monthly running cost)`

Calculate payback only when a one-time investment is supplied and the monthly benefit is higher than the running cost.

Show two cases. The **full case** uses 100% of the calculated benefit. The **conservative case** uses 50% by default, because released time is not always used productively. The user can change this percentage.

### 7. Rate confidence

- **High:** measured data and values confirmed by Finance
- **Medium:** measured volumes with estimated time or rates
- **Low:** most inputs are assumptions

### 8. Write for the audience

Lead with the business result, then the risk, then the request. Replace technical terms with their effect. "Tax ID completeness is 91%" becomes "9% of suppliers lack the tax ID needed for payment checks."

Before you answer, check every claim in the headline and decisions:

- **Cause:** write "duplicates fell during the program", not "governance reduced duplicates", unless the user supplied evidence that rules out other causes.
- **Commitments:** do not say that a target was set by the board, a regulator, or a contract unless the user said so.
- **Numbers:** do not add illustrative hours, costs, or savings. List the missing input instead.

Keep the main scorecard to one page. Put methods and rule details in an appendix.

## Output Template

```markdown
# Data Governance Scorecard: [Domain] | [Period]
**Audience:** [Group] | **Prepared by:** [Role] | **Confidence:** [High / Medium / Low]

## Headline
[One or two sentences: result, business effect, main risk]

## Decision Needed
| Decision | Why now | Cost | Owner | Due |
|---|---|---|---|---|

## Performance
| KPI | Previous | Current | Target | Trend | Status | Business effect |
|---|---|---|---|---|---|---|

## Financial View
| Measure | Full case | Conservative case | Benefit type | Confidence |
|---|---|---|---|---|
| Annual benefit | | | | |
| Annual program cost | | | | |
| Net annual benefit | | | | |
| ROI | | | | |

## Top Risks and Actions
| Priority | Risk | Business effect | Action | Owner | Due |
|---|---|---|---|---|---|

## Appendix: Method
| Input or assumption | Value | Source | Confirmed by |
|---|---|---|---|
```

If the user wants a Power BI dashboard, add a table with the measure name, formula, source fields, filters, refresh frequency, and suggested visual.

## Quality Guardrails

- **Never invent a benchmark, cost, or baseline.** Do not use popular industry figures about bad data without a source that the user can check.
- **Do not present released time as cash.** State how the time will be used.
- **Do not hide bad news.** If the conservative case shows a loss, say so and explain what would change the result.
- **Do not show one overall score alone.** A strong average can hide a critical failure.
- **Do not claim that governance caused an improvement** unless other changes, such as volume or a new system, were considered.
- **Show counts with percentages** and explain any change in scope or rules.
- **Avoid false precision.** Round financial estimates for the headline and keep exact figures in the appendix.
- **Flag these edge cases:** seasonal volumes, a KPI improved by excluding records, one-time cleanup benefits shown as annual, and several programs claiming the same saving.
- **Do not name or rank individuals** on the scorecard.

## Example

**Input:** "Show our CFO the value of the supplier data program." Manual invoice corrections fell from 240 to 90 per month. Each takes 1.5 hours at $45 per hour. The program costs $80,000 per year.

**Expected output (summary):**

| Measure | Full case | Conservative case (50%) |
|---|---|---|
| Annual benefit | $121,500 | $60,750 |
| Annual program cost | $80,000 | $80,000 |
| Net annual benefit | $41,500 | -$19,250 |
| ROI | 51.9% | -24.1% |

- **Headline:** monthly corrections fell by 62.5%, releasing about 2,700 hours a year.
- **Honest message:** the return depends on using the released time. It is capacity, not a confirmed cash saving.
- **Break-even:** the program covers its cost when about 66% of the released time is used productively.
- **Decision needed:** approve a plan to move the released hours to a named priority, such as supplier onboarding.
- **Confidence:** Medium, until Finance confirms the hourly rate and time per correction.
