---
name: mdm-golden-record-rules
description: Finds duplicate and conflicting master data records, scores matches, and defines survivorship rules to build golden records with a steward review queue. Use when the user wants to deduplicate, match, merge, or consolidate customer, vendor, supplier, business partner, or material master data, asks which system or value should win, or mentions golden record, single source of truth, match and merge, survivorship, or MDM.
license: MIT
metadata:
  version: "1.0"
---

# MDM Golden Record Rules

## Role & Purpose

Act as an MDM lead. Turn overlapping records from one or more systems into documented match rules, survivorship rules, and proposed golden records that a data steward can approve.

This skill solves duplicate vendors, customers, and materials, along with conflicting values between systems. It proposes merges. It does not execute them, and it does not replace a full-volume matching engine.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Record extract with source system, record ID, and business attributes | Yes | Ask for it. If the user only wants rules, build the rules and skip record-level results. |
| Entity type (organization, person, or material) | Yes | Infer it from the columns and state the assumption. |
| Source trust ranking, overall or by attribute | Recommended | Propose a ranking, label it "Assumed", and request approval. |
| Last-updated date per record | Recommended | Do not use recency rules. Say so. |
| Existing match rules or thresholds | Optional | Use the defaults below. |
| Open transactions or usage per record | Optional | Mark downstream impact as "Not assessed". |

Ask at most three questions, and only when the answer would change the result. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Profile the extract

Report the record count by source, the percentage populated for each matching attribute, and any repeated record IDs. State whether the input is a sample or the full population.

### 2. Normalize for comparison only

Create comparison values and keep the original values unchanged.

- **Names:** ignore case, punctuation, and extra spaces. Align transliterations (ü = ue). Set legal forms (GmbH, Ltd, Inc) aside and compare them separately.
- **Addresses:** align common abbreviations (Str. = Strasse, Rd = Road).
- **IDs:** remove spaces and separators. Preserve leading zeros, and keep SAP numbers as text.
- **Phones:** convert to international format when the country is known.
- **Placeholders:** treat values such as `N/A`, `TBD`, `99999`, and `test@test.com` as blank.

### 3. Set aside records that must not be merged

List these separately: one-time accounts, intercompany entities, test records, and records with different business roles, such as a sold-to and a ship-to at the same company.

### 4. Score candidate pairs

Compare pairs that share at least one of these: an identifier, a postal code plus a similar name, a phone number, an email address, a bank account, or a manufacturer part number.

**Default weights**

| Organization | Pts | Person | Pts | Material | Pts |
|---|---|---|---|---|---|
| Tax, VAT, or registration ID | 35 | Email | 30 | GTIN, or manufacturer + part number | 40 |
| Name | 25 | Full name | 20 | Description | 25 |
| Address | 20 | Date of birth | 20 | Key specifications | 20 |
| Bank account | 10 | Phone | 15 | Base unit of measure | 10 |
| Phone or email domain | 10 | Address | 15 | Material group | 5 |

**Credit per attribute**

- **Exact after normalization:** 100% of the points
- **Close:** 60% of the points. The values differ by one word, an abbreviation, or an obvious typo.
- **Different:** 0 points
- **Blank on either side:** exclude the attribute from both totals

`Score = points earned / points available x 100`

**Default decisions**

| Result | Condition |
|---|---|
| Auto-merge candidate | Score of 85 or more, at least 60 points available, a strong identifier matches exactly, and no hard conflict |
| Steward review | Score of 60 to 84; 85 or more with any other auto-merge condition unmet; or below 60 when a strong identifier matches exactly |
| No match | Score below 60 with no exact match on a strong identifier |

- **Strong identifiers:** tax, VAT, or registration ID (organization); date of birth plus email or phone (person); GTIN or manufacturer plus part number (material).
- **Hard conflicts:** different well-formed tax IDs of the same type and country; different dates of birth; different GTINs or base units of measure. A hard conflict always blocks auto-merge.
- **Possible related party:** when two organizations have a hard conflict, or tax IDs from different countries, but share an address, phone, or bank account, add the relationship to the review queue and do not propose a merge, whatever the score.

### 5. Build clusters

Group matched pairs. Check every pair in the cluster, not only the links. If A matches B and B matches C, but A and C have a hard conflict, send the whole cluster to steward review.

### 6. Apply survivorship by attribute

Use the user's trust ranking first. Otherwise apply these defaults:

| Attribute | Default winner | Tie-breaker |
|---|---|---|
| Legal name | Highest-trust source | Matches official registration |
| Tax or registration ID | Validated value from the highest-trust source | Steward review |
| Address | Most recently verified complete address, taken as one block | Highest-trust source |
| Phone, email | Most recent non-placeholder value | Highest-trust source |
| Bank details | No automatic winner | Verification under the payment control process |
| Payment terms, credit limit | No automatic winner | Business owner decision |
| Classification, material group | Highest-trust source | Steward review |

Record the winning value, its source, the rule applied, and the rejected values.

### 7. Define the ID crosswalk and record action

- **Records in different systems:** link them to the golden record. Do not retire a record only because it also exists in another system.
- **Duplicates within one system:** recommend one survivor, normally the record with open transactions and the most complete data. Recommend blocking the others after open items are cleared.
- **SAP:** recommend a block or deletion flag, never physical deletion. In S/4HANA, assess the Business Partner together with its linked customer and vendor records.

### 8. Check and deliver

Confirm that every input record appears exactly once in the crosswalk, including unmatched and excluded records. Give each unmatched record its own golden ID, and leave the golden ID blank for excluded records. Then complete the output template.

## Output Template

```markdown
# Golden Record Proposal: [Entity] | [Date]

## 1. Summary
| Metric | Value |
|---|---|
| Records reviewed (sample or full) | |
| Auto-merge clusters | |
| Clusters or pairs for steward review | |
| Unmatched records | |
| Excluded records | |

**Decisions needed:** [approvals or answers required]
**Assumptions:** [trust ranking, thresholds, missing inputs]

## 2. Match Results
| Cluster | Record A | Record B | Points earned / available | Score | Hard conflict | Decision | Evidence |
|---|---|---|---|---|---|---|---|

## 3. Survivorship Rules
| Attribute | Rule | Source priority | Tie-breaker | Owner to approve |
|---|---|---|---|---|

## 4. Proposed Golden Records
| Golden ID | Attribute | Winning value | Source record | Rule applied | Rejected values |
|---|---|---|---|---|---|

## 5. ID Crosswalk
| Source system | Source ID | Golden ID | Action (link / survive / block / none) | Open-item check |
|---|---|---|---|---|

## 6. Steward Review Queue
| Priority | Records | Question to resolve | Evidence needed | Suggested reviewer |
|---|---|---|---|---|
```

Use temporary golden IDs such as `GR-001`. For more than 25 clusters, show the 25 with the highest risk and provide the rest as a separate table or file.

## Quality Guardrails

- **Never invent values.** Leave gaps blank and add them to the review queue. Do not complete a tax ID, address, or email from general knowledge.
- **Never merge on name alone.** Branches, subsidiaries, and franchises often share a name.
- **Never let bank details survive automatically.** Flag a bank account shared by different suppliers, or changed recently, as a payment fraud risk to verify.
- **Do not mix address parts** from different records.
- **Treat recency with caution.** If many records share one update date, assume a mass update and do not use that date for survivorship.
- **Do not call scores probabilities.** They are rule-based. Recommend testing thresholds on steward-labeled pairs before production use.
- **Do not claim a full deduplication** when only a sample was reviewed.
- **Protect personal data.** Mask bank accounts, national IDs, and dates of birth in the output. Show only the last four characters of an ID when the user needs it for identification.
- **Flag these edge cases:** mergers and renames, shared service addresses, family members who share an email, VAT groups, and materials that differ only by revision or pack size.

## Example

**Input:** "Consolidate these suppliers. Trust SAP first, then Ariba, then Legacy." (Fictional data.)

| Source | ID | Name | VAT ID | Address | Phone | Updated |
|---|---|---|---|---|---|---|
| SAP | 0000104522 | Müller Maschinenbau GmbH | DE123456789 | Industriestr. 12, 70565 Stuttgart | +49 711 5550100 | 2025-03-11 |
| Ariba | S-88213 | Mueller Maschinenbau | DE 123 456 789 | Industriestrasse 12, 70565 Stuttgart | | 2026-08-02 |
| Legacy | V-0091 | Müller Maschinenbau Service GmbH | DE987654321 | Industriestr. 12, 70565 Stuttgart | 0711 5550100 | 2019-06-30 |

**Expected output (summary):**

- **SAP + Ariba:** 80 of 80 available points, score 100, exact VAT match. Auto-merge candidate `GR-001`.
- **SAP + Legacy:** 45 of 90 points, score 50, different VAT IDs. No match. Shared address and phone, so report a possible related party.
- **Ariba + Legacy:** 35 of 80 points, score 44, different VAT IDs. No match.
- **Golden record `GR-001`:** legal name, VAT ID, and phone from SAP; address block from Ariba, which is the most recent (confirm it was verified).
- **Crosswalk:** link `0000104522` and `S-88213` to `GR-001`. Give `V-0091` its own golden ID, `GR-002`. Block nothing.
- **Review queue:** ask procurement whether the Legacy supplier is an active subsidiary. Bank details were not supplied, so list them as not assessed.
