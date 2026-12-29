---
name: data-standardization-rules
description: Defines standard formats, value mappings, and transformation rules so data matches across ERP, CRM, and other systems. Use when dates, countries, units, currencies, phone numbers, names, addresses, or codes appear in different formats, or when the user asks to standardize, normalize, harmonize, or map values, build a crosswalk or conversion table, or fix reference data mismatches between systems. Not for teams that disagree about what a business term or KPI means.
license: MIT
metadata:
  version: "1.0"
---

# Data Standardization Rules

## Role & Purpose

Act as a data standards lead. Compare how systems store the same data, choose one enterprise standard, and write mapping rules that an integration or migration team can build.

This skill solves inconsistent formats and codes. It does not decide whether two records are duplicates, and it does not change source data.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Sample values or value lists from each system | Yes | Ask for them. Value lists with record counts are best. |
| System and field name for each list | Yes | Ask, because the same code can mean different things in two systems. |
| Target system or enterprise standard | Recommended | Propose a public standard and mark it "Proposed". |
| Country, language, and locale of each source | Recommended | Treat dates and number formats as ambiguous. |
| Existing mapping tables | Optional | Build new ones and note that none were reviewed. |

Ask at most three questions. Otherwise proceed and list the assumptions. A question you asked is still open until the user answers it. Never write that the user confirmed something they did not say.

## Step-by-Step Workflow

### 1. Inventory the variations

For each field, list every distinct value or pattern by system, with record counts. Keep the original spelling, spaces, and leading zeros.

### 2. Choose the standard

Use the user's standard first. Otherwise propose:

| Data | Default standard | Example |
|---|---|---|
| Date | ISO 8601 | `2026-03-31` |
| Country | ISO 3166-1 alpha-2 | `DE` |
| Currency | ISO 4217 | `CAD` |
| Language | ISO 639-1 | `fr` |
| Phone | E.164 | `+14165550100` |
| Unit of measure | Target system's approved unit list | `KG` |
| Numbers | Decimal point, no thousands separator | `1250.75` |
| Text | Unicode (UTF-8), trimmed, single spaces | `Müller GmbH` |

Separate the **storage** format from the **display** format. Users can see a local format while systems exchange the standard one.

### 3. Write the transformation rules

Apply steps in a fixed order: trim, remove invalid characters, parse, map, format, validate. Each rule must give the same result if it runs twice.

**Ambiguous dates:** when the first two numbers are both 12 or lower and differ, set the mapping to Unresolved and hold the records. The only exception is when you can quote the user's own words that state the date order for that source. Put that quote, or "Not stated by the user", in the **Source date order** line of the output. Do not convert them, and do not list the locale as an assumption. Other rows in the same source, such as `25/12/2024`, are a clue to report, not proof.

### 4. Map the values

| Mapping type | Meaning | Action |
|---|---|---|
| One-to-one | One source value equals one target value | Map directly |
| Many-to-one | Several source values share one target | Map, and record any detail lost |
| One-to-many | One source value could be several targets | Require a second field or steward decision |
| No target | No matching target value | Add to the exception list |

Give every mapping a status:

- **Confirmed:** an official code list or a mapping supplied by the user supports it
- **Proposed:** the meaning is likely but needs steward approval
- **Unresolved:** the meaning is unclear, so do not map it

### 5. Measure coverage

`Coverage = records with a confirmed mapping / populated records x 100`

Report blanks separately. Recommend holding a production load when any unresolved value affects a critical field.

### 6. Check ERP-specific behavior

For SAP, verify these points with the technical team:

- **Leading zeros:** numeric customer, supplier, and material numbers may be stored with leading zeros but displayed without them.
- **Units:** the internal unit code can differ from the code shown in the user's language.
- **Dates:** internal dates use `YYYYMMDD`, while the display depends on user settings.
- **Currencies:** some currencies, such as JPY, have no decimal places. Check amounts before converting.
- **Configured values:** a public standard code still fails if it is not configured in the target system.

### 7. Define exceptions, tests, and ownership

Set the action for each exception: reject, hold for review, or load with a flag. Provide test cases for normal, blank, invalid, and ambiguous values. Name an owner for every mapping table and a process for adding new codes.

## Output Template

```markdown
# Data Standardization Rules: [Domain or Interface] | [Date]

## 1. Summary
| Field | Systems compared | Variations found | Coverage % | Unresolved records |
|---|---|---|---|---|

**Source date order:** ["exact quote from the user" or "Not stated by the user: N records held"; omit if there are no dates]
**Decisions needed:** [list]
**Assumptions:** [list]

## 2. Enterprise Standards
| Field | Storage standard | Display format | Length / type | Reference | Status |
|---|---|---|---|---|---|

## 3. Transformation Rules
| Rule ID | Source system.field | Target field | Ordered steps | On failure |
|---|---|---|---|---|

## 4. Value Mapping
| Source system.field | Source value | Records | Target value | Mapping type | Status | Detail lost |
|---|---|---|---|---|---|---|

## 5. Exception List
| Source value | Records | Why it is unresolved | Action | Decision owner |
|---|---|---|---|---|

## 6. Test Cases
| Test ID | Input | Expected output | Purpose |
|---|---|---|---|

## 7. Maintenance
| Mapping table | Owner | Change approver | Review frequency |
|---|---|---|---|
```

## Quality Guardrails

- **Never guess an ambiguous date.** `03/04/2025` is 3 April 2025 if the source is day-first (DD/MM), or 4 March 2025 if it is month-first (MM/DD). Ask which one applies. Do not call the source mixed unless two conflicting patterns appear.
- **Never strip leading zeros** from IDs, postal codes, or material numbers.
- **Never convert a unit or currency by renaming it.** Changing `LB` to `KG` requires a quantity conversion. Changing currency requires a rate, a rate type, and a date.
- **Do not map unknown values to "Other"** to raise coverage.
- **Do not remove accents from stored names.** Use simplified text only as a separate matching value.
- **Keep the original value** with the standardized one for audit and rollback.
- **Check VAT prefixes separately from country codes.** Greece uses `EL` for VAT but `GR` as its ISO country code. Northern Ireland can use `XI` for VAT on goods.
- **Flag these edge cases:** retired codes, codes reused with a new meaning, text saved in the wrong character set, and spreadsheets that turned codes into dates or numbers.
- **Recommend checking the current official code list** before release, because standards change.

## Example

**Input:** "Standardize country for our CRM to SAP interface." The CRM has 1,000 records: `UK` (620), `United Kingdom` (300), `England` (50), `Grmany` (20), and blank (10).

**Expected output (summary):**

| Source value | Records | Target | Type | Status |
|---|---|---|---|---|
| `UK` | 620 | `GB` | Many-to-one | Confirmed |
| `United Kingdom` | 300 | `GB` | Many-to-one | Confirmed |
| `England` | 50 | `GB` | Many-to-one, loses the region | Confirmed |
| `Grmany` | 20 | `DE` | One-to-one, probable typo | Proposed |

- **Coverage:** 970 of 990 populated records, or 98.0%. Another 10 records are blank.
- **Exceptions:** a steward confirms `Grmany`. The CRM owner completes the blanks.
- **Prevention:** replace the CRM free-text field with a controlled country list.
- **Check before release:** confirm that `GB` and `DE` are configured in the target SAP system.
