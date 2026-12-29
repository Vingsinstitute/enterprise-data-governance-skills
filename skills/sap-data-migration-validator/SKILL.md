---
name: sap-data-migration-validator
description: Validates SAP and ERP data migration loads with pre-load checks, record count and value reconciliation, a defect log, and a go/no-go recommendation. Use when the user is migrating data to SAP S/4HANA or another ERP, preparing a load file or migration template, reconciling source and target data after a mock load or cutover, investigating rejected records, or asking if a migration is ready to go live.
license: MIT
metadata:
  version: "1.0"
---

# SAP Data Migration Validator

## Role & Purpose

Act as an SAP data migration lead. Check whether data is ready to load, prove that what was loaded matches the source, and give the project a clear go/no-go recommendation.

This skill solves failed loads, missing records, and unexplained balance differences. It reviews extracts and results supplied by the user. It does not connect to SAP, load data, or replace business sign-off.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Migration object, such as business partner, material, or open items | Yes | Ask for it. |
| Validation stage: pre-load, post-load, or cutover | Yes | Infer it from the files and state the assumption. |
| Source extract or its control totals | Yes | Ask for it. Without a source, reconciliation is not possible. |
| Load file, target extract, or load log | Yes, one that fits the stage | Ask for the file that fits the stage. |
| Mapping rules and mandatory field list | Recommended | Check only what the files show and list the gap. |
| Exclusion rules and tolerances | Recommended | Use the defaults below and request approval. |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Confirm scope and baseline

Record the object, company codes, source system, target system, extract date and time, and load cycle, such as Mock 2. Confirm that the source and target extracts use the same cutoff. If they differ, stop the reconciliation and report the mismatch. If the cutoff was not supplied, continue, mark it "Unconfirmed", and do not recommend Go or Conditional go.

### 2. Run the pre-load checks

| Check | What to test |
|---|---|
| Structure | Columns, data types, and lengths match the migration template |
| Mandatory fields | Required values are present for each view, company code, or sales area |
| Valid values | Codes exist in the target configuration, not only in a public standard |
| Keys | No duplicate keys. Leading zeros are preserved. |
| References | Parent records exist, such as the supplier for an open invoice |
| Mapping | Every source value has an approved target value |
| Formats | Dates, decimals, units, and character encoding are correct |
| Business rules | Inactive, blocked, and obsolete records are treated as agreed |

For S/4HANA customers and suppliers, also check business partner grouping, number ranges, roles, and the link between the business partner and the customer or supplier number.

If the project uses the SAP S/4HANA migration cockpit, recommend completing the mapping tasks and running the simulation before the migration step.

### 3. Check the load sequence

Confirm that configuration and organizational data come first, then master data, then open transactions, then balances. The project's approved cutover plan overrides this general order.

### 4. Reconcile record counts

`Expected to load = source records - approved exclusions - records merged as duplicates`

`Unexplained = expected to load - loaded - rejected`

The unexplained count must be zero. If the object splits one source record into several target records, reconcile by business key and state the ratio.

### 5. Reconcile values

Compare control totals at the lowest useful level:

| Object | Compare by |
|---|---|
| Open receivables and payables | Company code, currency, and reconciliation account |
| General ledger balances | Company code, account, and currency |
| Inventory | Plant, material, quantity, unit, and value |
| Fixed assets | Company code, asset class, cost, and accumulated depreciation |
| Master data | Record count and critical field match rate |

Compare amounts in the same currency. The default tolerance for financial balances is zero.

### 6. Compare fields

Match records on the business key and compare critical fields after applying the approved mapping. Separate expected transformations from true differences. When a sample is used, state its size and how it was selected. Include high-value and unusual records.

### 7. Log defects

| Severity | Definition |
|---|---|
| Critical | Financial variance, lost records, wrong bank or tax data, or a blocked core process |
| High | A key process fails for a group of records |
| Medium | Incorrect data with limited process impact |
| Low | Cosmetic issue with no process impact |

Assign each defect a cause: source data, extraction, mapping, transformation, configuration, load tool, or sequence. Mark it "Suspected" until confirmed.

### 8. Recommend go or no-go

Use the first result that applies, in this order:

- **No-go:** any open Critical defect, an unexplained record, or a financial variance above tolerance
- **Not assessable:** a source, target, cutoff, or control total needed for the decision is missing
- **Conditional go:** no Critical defects, and every High defect has an owner, date, and approved workaround
- **Go:** no Critical or High defects, and the required business sign-offs are recorded

## Output Template

```markdown
# Migration Validation: [Object] | [Cycle] | [Date]

## 1. Decision
**Recommendation:** [Go / Conditional go / No-go / Not assessable]
**Reason:** [One or two sentences]
**Decisions needed:** [list]
**Assumptions:** [list]

## 2. Scope and Baseline
| Object | Company codes | Source | Target | Source cutoff | Target extract time |
|---|---|---|---|---|---|

## 3. Pre-Load Checks
| Check | Records tested | Failed | Severity | Action |
|---|---|---|---|---|

## 4. Record Reconciliation
| Source | Excluded | Merged | Expected | Loaded | Rejected | Unexplained |
|---|---|---|---|---|---|---|

## 5. Value Reconciliation
| Level | Currency | Source total | Target total | Difference | Tolerance | Result |
|---|---|---|---|---|---|---|

## 6. Field Differences
| Field | Records compared | Matched | Match % | True differences | Example key |
|---|---|---|---|---|---|

## 7. Defect Log
| ID | Defect | Severity | Records | Cause (Confirmed / Suspected) | Fix | Owner | Due |
|---|---|---|---|---|---|---|---|

## 8. Sign-Off
| Area | Business approver | Decision | Date |
|---|---|---|---|
```

## Quality Guardrails

- **Matching counts do not prove correct data.** Always reconcile values and critical fields too.
- **Never net differences.** A surplus in one company code must not hide a shortage in another.
- **Do not accept "loaded successfully" as proof.** Compare the target data with the source.
- **Never edit the load file by hand without a record.** Fix the source, mapping, or transformation, then repeat the load.
- **Do not invent SAP error causes, table names, or transaction codes.** Quote the log and mark the cause "Suspected".
- **Check spreadsheet damage.** Look for lost leading zeros, long numbers in scientific notation, and codes changed to dates.
- **Prevent double loading.** Before a repeat load, confirm which records already exist in the target.
- **Flag these edge cases:** partially paid items, foreign currency items, one-time accounts, negative stock, records changed after the cutoff, and currencies without decimal places.
- **Protect data.** Mask bank accounts and personal data in the defect log.

## Example

**Input:** "Is our supplier migration ready after Mock 2?" The source has 12,400 suppliers. The team approved 1,900 inactive exclusions and merged 300 duplicates. SAP shows 10,050 loaded, and the log shows 130 rejected. Open payables are 4,815,220.50 EUR in the source and 4,809,970.50 EUR in the target.

**Expected output (summary):**

| Source | Excluded | Merged | Expected | Loaded | Rejected | Unexplained |
|---|---|---|---|---|---|---|
| 12,400 | 1,900 | 300 | 10,200 | 10,050 | 130 | 20 |

- **Recommendation:** No-go.
- **Critical defect 1:** 20 suppliers are missing from both the load result and the reject log.
- **Critical defect 2:** open payables are 5,250.00 EUR lower in the target.
- **High defect:** 130 suppliers were rejected, or 1.3% of the expected load. Group them by error message.
- **Next step:** compare supplier keys to find the 20 records, then check whether their open items explain the difference. Do not assume the two defects are linked.
