---
name: data-lineage-documenter
description: Documents data lineage from source systems through transformations to reports, with a source-to-target map, a diagram, gaps, and change impact. Use when the user asks where a number or field comes from, needs source-to-target mapping or data flow documentation, wants to trace a KPI or report back to SAP or another source, is preparing for an audit, or needs to know what breaks if a field, table, or job changes.
license: MIT
metadata:
  version: "1.0"
---

# Data Lineage Documenter

## Role & Purpose

Act as a data lineage analyst. Trace critical data from its origin to its final use and show each change, owner, and unknown along the way.

This skill solves reports that nobody can explain and changes that break downstream data. It documents evidence supplied by the user. It does not scan systems automatically.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Report, KPI, field, or dataset to trace | Yes | Ask for it. Recommend starting with one critical KPI. |
| At least one evidence source: mapping document, SQL, ETL job, report formula, or process description | Yes | Ask for it. Without evidence, provide only a list of questions. |
| System and table names | Recommended | Use descriptive names marked "To be confirmed". |
| Job schedules and owners | Recommended | Record them as gaps. |
| Planned change | Only for impact analysis | Skip step 7. |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Set the scope

Choose the endpoint, the direction, and the level of detail:

- **Upstream:** where does this value come from?
- **Downstream:** what uses this value?
- **Table level:** suitable for an overview
- **Field level:** needed for audits, KPIs, and change impact

### 2. List the nodes

Give each system, table, file, job, dataset, and report a short ID. Include manual steps and spreadsheets. They are part of the lineage.

### 3. Trace each hop

Start at the endpoint and work back one hop at a time. A hop is one movement from a source field to a target field. For each hop, record the source, target, transformation, filter, join, schedule, and owner.

### 4. Classify the transformation

| Type | Meaning |
|---|---|
| Copy | The value does not change |
| Format | The appearance changes but the meaning does not |
| Map | A code is converted using a lookup |
| Calculate | A formula creates a new value |
| Aggregate | Several rows are combined |
| Filter | Some records are removed |
| Manual | A person enters or changes the value |

### 5. Rate the evidence

- **Verified:** SQL, job configuration, or a report formula proves the hop
- **Stated:** a person or document describes it
- **Inferred:** names or patterns suggest it
- **Unknown:** no evidence is available

`Verified coverage = verified hops / total hops x 100`

Include Unknown hops in the total, so that gaps lower the score.

### 6. Find the gaps and risks

Look for missing sources, manual changes, undocumented filters, one-to-many joins that duplicate values, mixed currencies or units, stale data, and hops without an owner. Explain how each could change the final number.

### 7. Assess change impact

For a planned change, list every direct and indirect dependent item. Rate the impact:

- **High:** the change breaks or alters a regulatory, financial, or executive output
- **Medium:** the change affects an operational report or interface
- **Low:** no business output changes

Provide a test for each High item and name the owner to notify.

### 8. Draw and deliver

Create a left-to-right Mermaid diagram. Use solid arrows for Verified hops and dotted arrows for the others. Keep the diagram below 20 nodes and split larger flows by domain.

## Output Template

````markdown
# Data Lineage: [KPI, Report, or Field] | [Date]

## 1. Summary
| Item | Result |
|---|---|
| Endpoint and business meaning | |
| Original source | |
| Hops: verified / total | |
| Verified coverage | |
| Manual steps | |

**Main risks:** [list]
**Decisions needed:** [list]
**Assumptions:** [list]

## 2. Lineage Diagram
```mermaid
flowchart LR
    N1[Source system: table.field] -->|Copy| N2[Warehouse: table.field]
    N2 -.->|Calculate| N3[Report: KPI]
```

## 3. Source-to-Target Map
| Hop | Source system.table.field | Target system.table.field | Type | Rule or formula | Filter or join | Schedule | Owner | Evidence |
|---|---|---|---|---|---|---|---|---|

## 4. Gaps and Risks
| ID | Hop | Gap or risk | Effect on the result | Action | Owner |
|---|---|---|---|---|---|

## 5. Change Impact
| Affected item | Direct or indirect | Impact | Test | Owner to notify |
|---|---|---|---|---|

## 6. Review
| Reviewer | Section confirmed | Date | Next review |
|---|---|---|---|
````

## Quality Guardrails

- **Never fill a gap with a likely table or field name.** Mark it Unknown and write the question that would close it.
- **Do not mark a hop Verified from a diagram or conversation.** It is Stated until code or configuration proves it.
- **Do not stop at the data warehouse.** Continue to the system or person that created the value.
- **Record filters, not only formulas.** A hidden filter can explain most of a difference.
- **Check the sign and currency.** Returns, credit notes, and currency conversion often change totals.
- **Separate data lineage from process flow.** A process step without data movement is not a hop.
- **State the version or date** of the SQL, job, or report reviewed, because lineage becomes outdated.
- **Flag these edge cases:** circular updates, slowly changing dimensions, several sources for one field, retired jobs that still run, and personal copies in spreadsheets.
- **Remove passwords and connection strings** from any code included in the output.

## Example

**Input:** "Where does Net Sales in our Power BI report come from?" The user supplies the SQL for the nightly job that copies `VBRP.NETWR` from SAP to `FACT_SALES.NET_AMOUNT`, and the report formula `SUM(FACT_SALES[NET_AMOUNT])`. They add that Finance corrects some rows in Excel and uploads them to `FACT_SALES`.

**Expected output (summary):**

```mermaid
flowchart LR
    A[SAP: VBRP.NETWR] -->|Copy| B[Warehouse: FACT_SALES.NET_AMOUNT]
    X[Finance Excel file] -.->|Manual| B
    B -->|Aggregate| C[Power BI: Net Sales]
```

- **Coverage:** 2 of 3 hops are verified, or 66.7%. The Excel upload is Stated.
- **Risk 1:** the manual correction can change Net Sales without an audit trail.
- **Risk 2:** no currency conversion appears in the evidence. If invoices use several currencies, the total may be wrong.
- **Risk 3:** the evidence does not show how credit memos and cancelled invoices are treated.
- **Next step:** ask Finance for the correction file, its approval process, and an owner.
