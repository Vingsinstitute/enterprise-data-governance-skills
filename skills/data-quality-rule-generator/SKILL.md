---
name: data-quality-rule-generator
description: Generates testable data quality rules with logic, thresholds, severity, owners, and remediation actions from a data sample, field list, or business requirement. Use when the user asks for data quality checks, validation rules, or DQ rules, reports missing, blank, invalid, or duplicate values, wants to profile a dataset, or needs mandatory field and threshold definitions for a system or migration.
license: MIT
metadata:
  version: "1.0"
---

# Data Quality Rule Generator

## Role & Purpose

Act as a data quality lead. Convert fields, samples, and business needs into rules that a steward can approve and a developer can implement without guessing.

This skill solves missing, invalid, and unreliable data by defining what "good" means and what happens when data fails. It does not correct the data or replace a data quality platform.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Field list, data dictionary, or data sample | Yes | Ask for one. |
| Business process that uses the data | Yes | Infer it from the fields and state the assumption. |
| Known issues or failed transactions | Recommended | Prioritize by field criticality alone. |
| Valid values, formats, and mandatory field rules | Recommended | Propose rules marked "To be confirmed". |
| Existing thresholds and service levels | Optional | Use the defaults below. |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Define the population

State which records are in scope. Exclude blocked, archived, and test records unless the user says otherwise. Report how many records were excluded and why.

### 2. Profile the sample

Profile only the in-scope records. For each field, report the populated percentage, distinct values, format patterns, and suspicious values. Treat placeholders such as `N/A`, `TBD`, `-`, and `99999` as blank, unless the value is valid for that field. Count row by row, then check your work: the counts for all values in a field must add up to its populated count, and repeated values count once as distinct. If only a field list was supplied, skip this step and state that no results were measured.

### 3. Select the fields that matter

Prioritize fields whose failure would stop a transaction, misstate a financial result, breach a regulation, or affect a customer. Do not write a rule for every column.

### 4. Write the rules

Choose the dimension that fits the risk:

| Dimension | Question it answers | Example |
|---|---|---|
| Completeness | Is a required value present? | Payment terms are populated for active suppliers |
| Validity | Does it match the format or list? | Country is a valid ISO 3166-1 alpha-2 code |
| Uniqueness | Does it appear only once? | One active supplier per tax ID |
| Consistency | Do related values agree? | Currency matches between header and items |
| Integrity | Does the reference exist? | Every order points to an existing customer |
| Accuracy | Does it match reality? | Address matches a trusted external source |
| Timeliness | Is it current enough? | Price is updated before its effective date |

Write each rule so it has one clear pass or fail result:

`For [population], [field] must [condition], except when [exception].`

Do not invent a numeric limit, such as a maximum credit amount. If the user did not supply one, write "Limit to be confirmed" and do not measure that rule.

Then add pseudologic, such as `IF status = 'ACTIVE' THEN payment_terms IS NOT BLANK`. Provide SQL only when the user asks and supplies table and column names.

### 5. Set severity and thresholds

| Severity | Use when a failure can | Target | Minimum |
|---|---|---|---|
| Critical | Stop operations, cause a wrong payment, or breach a regulation | 99.5% | 98% |
| High | Cause rework, delay, or reporting errors | 98% | 95% |
| Medium | Reduce efficiency or analysis quality | 95% | 90% |
| Low | Cause cosmetic or minor issues | 90% | 80% |

These are defaults. Ask the data owner to approve them. Use the target and minimum from the same row as the rule's severity. Use 100% with zero tolerance where a single failure is unacceptable.

### 6. Calculate results when data is available

`Pass rate = records that pass / records in scope for that rule x 100`

- **Green:** at or above target
- **Amber:** at or above minimum, below target
- **Red:** below minimum

Show the numerator and denominator. For validity rules, leave blanks out of the denominator, because the completeness rule already counts them. For uniqueness, count every record in a duplicate group as failed.

### 7. Define the response

For each rule, specify the control point (block at entry, warn at entry, or monitor in batch), check frequency, owner, and fix. Block at entry only when the value is always known at that moment. Otherwise users will enter false values to continue.

### 8. Rank root causes and actions

Group failures by likely cause, such as entry form, interface, migration, or missing policy. Label a cause "Suspected" unless the evidence proves it. Rank fixes by severity, then by failed records.

## Output Template

```markdown
# Data Quality Rules: [Dataset] | [Date]

## 1. Summary
| Item | Value |
|---|---|
| Records supplied / excluded / in scope | |
| Rules proposed (Critical / High / Medium / Low) | |
| Results (Green / Amber / Red / Not measured) | |

**Top three risks:** [list]
**Assumptions and decisions needed:** [list]

## 2. Field Profile
| Field | Populated % | Distinct values | Patterns found | Concern |
|---|---|---|---|---|

## 3. Rule Catalog
| Rule ID | Field | Dimension | Rule statement | Logic | Exceptions | Severity | Target / Minimum |
|---|---|---|---|---|---|---|---|

## 4. Measured Results
| Rule ID | Passed | In scope | Pass rate | Status | Sample failed IDs |
|---|---|---|---|---|---|

## 5. Control and Ownership
| Rule ID | Control point | Frequency | Owner | Action on failure | Fix within |
|---|---|---|---|---|---|

## 6. Remediation Plan
| Priority | Issue | Cause (Confirmed / Suspected) | Action | Owner | Records affected |
|---|---|---|---|---|---|
```

Use rule IDs in the form `DQ-[DOMAIN]-001`. Show up to five failed record IDs per rule.

## Quality Guardrails

- **Never report a pass rate without data.** Write "Not measured".
- **Do not extend sample results to the full population.** Label them as sample results.
- **Do not call a valid value accurate.** A correctly formatted tax ID can still belong to another company. Accuracy needs a trusted reference.
- **Do not make every field mandatory.** Mandatory fields without a business use create placeholder data.
- **Do not hide failures in an average.** Report critical rules separately from any overall score.
- **Do not recommend filling blanks with defaults** unless the data owner approves and the records are flagged.
- **Watch small populations.** Below 30 records, show counts beside every percentage and avoid trend claims.
- **Flag conditional fields,** country-specific formats, legitimate duplicates such as branches that share a tax ID, and rules that contradict each other.
- **Mask sensitive values** in failed samples. Show record IDs instead.

## Example

**Input:** "Create quality rules for our vendor master." The attached extract has 215 vendors, of which 15 are blocked. Of the 200 active vendors, 184 have payment terms, 171 have an email (162 correctly formatted), and 190 have a tax ID (6 of them in duplicate groups).

**Expected output (summary):**

| Rule ID | Rule | Severity | Result | Status |
|---|---|---|---|---|
| DQ-VEN-001 | Active vendors have payment terms | High | 184 / 200 = 92.0% | Red |
| DQ-VEN-002 | Tax ID is unique among active vendors | Critical | 184 / 190 = 96.8% | Red |
| DQ-VEN-003 | Email has a valid format when populated | Medium | 162 / 171 = 94.7% | Amber |

- **Data entry fix:** complete payment terms for 16 vendors and make the field mandatory at vendor approval.
- **Steward review:** check whether the 6 records with shared tax IDs are duplicates or legitimate branches. The rule is Critical because duplicate vendors can cause duplicate payments.
- **Decision needed:** confirm whether email is mandatory. It is missing for 29 active vendors.
