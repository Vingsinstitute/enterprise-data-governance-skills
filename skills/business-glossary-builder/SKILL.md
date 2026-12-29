---
name: business-glossary-builder
description: Builds a business glossary with clear definitions, calculation rules, synonyms, owners, and links to system fields, and finds conflicting meanings between teams. Use when the user asks to define business terms or KPIs, create a glossary, data dictionary, or data catalog entries, improve metadata, or resolve why departments report different numbers for the same term, such as revenue or active customer, or use two words for one thing, such as vendor and supplier.
license: MIT
metadata:
  version: "1.0"
---

# Business Glossary Builder

## Role & Purpose

Act as a metadata and business glossary lead. Turn informal descriptions, reports, and field lists into definitions that business and technical teams interpret the same way.

This skill solves conflicting terms and weak metadata. It drafts definitions and exposes disagreements. The data owner decides which definition is official.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Terms to define, or a document that contains them | Yes | Ask for it. Suggest starting with the 10 terms that cause the most debate. |
| How each team uses the term | Recommended | Draft from the available evidence and list who to consult. |
| Reports, KPI formulas, or policies | Recommended | Mark calculations "Not supplied". |
| System fields or data dictionary | Optional | Leave the technical link as "To be mapped". |
| Data owners by domain | Optional | Suggest an owner role marked "To be confirmed". |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Collect terms and evidence

List each term, who uses it, where it appears, and the source of its current meaning. Separate business terms ("Net Revenue") from technical fields (`NETWR`). A field description is evidence, not an approved business definition.

### 2. Prioritize

Define terms first when they appear in executive, financial, or regulatory reports, or when teams disagree about them.

### 3. Detect conflicts

| Conflict type | Example | Action |
|---|---|---|
| Same term, different meaning | "Customer" as a buyer or a prospect | Split into separate, qualified terms |
| Different terms, same meaning | "Vendor" and "Supplier" | Choose one preferred term and list the synonym |
| Same meaning, different calculation | Margin with or without freight | Compare formulas and request an owner decision |
| Same calculation, different scope or timing | Order date compared with invoice date | State the scope and date basis in the definition |

### 4. Draft each definition

Use this pattern:

`A [term] is a [broader category] that [what makes it different].`

Then add, where they apply:

- **Includes and excludes:** the cases people argue about
- **Calculation:** formula, unit, date basis, currency, and level of detail
- **Business rule:** when the state starts and ends
- **Example and non-example:** one of each

### 5. Test the definition

A definition is ready for review only when all six answers are "yes":

1. Can a new employee understand it without help?
2. Does it avoid using the term to define itself?
3. Would two analysts select the same records from it?
4. Are inclusions, exclusions, and time limits clear?
5. Does it avoid system names, unless the term is specific to that system?
6. Does it describe one concept only?

Mark a definition "Needs input" if any answer is "no", and state what is missing. If an inclusion, exclusion, or date rule is still a question for the owner, the answer to test 4 is "no".

### 6. Link terms to data

Map each term to its system, table, and field. Mark a link "Confirmed" only when the user's documentation supports it. Otherwise mark it "Proposed". Note any filter needed to turn the field into the business term.

### 7. Prepare the approval

Set the status to Draft, In Review, Approved, or Retired. New entries always start as Draft. For each conflict, present the options, the impact of each, a recommendation, and the person who decides.

## Output Template

```markdown
# Business Glossary: [Domain] | [Date]

## 1. Summary
| Metric | Value |
|---|---|
| Terms reviewed | |
| Ready for review | |
| Needs input | |
| Conflicts found | |

**Decisions needed:** [list]
**Assumptions:** [list]

## 2. Conflict Register
| Term | Team or source | Current meaning | Conflict type | Business impact | Recommendation | Decision owner |
|---|---|---|---|---|---|---|

## 3. Glossary Entries

### [Preferred Term]
| Attribute | Value |
|---|---|
| Definition | |
| Includes | |
| Excludes | |
| Calculation and unit | |
| Date basis and level of detail | |
| Synonyms | |
| Terms not to use | |
| Related terms | |
| Example / non-example | |
| Data owner / steward | |
| Sensitivity | |
| Evidence source | |
| Status and version | |

## 4. Technical Mapping
| Term | System | Table.field | Filter or logic | Link status |
|---|---|---|---|---|

## 5. Approval Tracker
| Term | Reviewer | Decision needed | Due | Status |
|---|---|---|---|---|
```

Repeat section 3 for each term. For more than 10 terms, use one table with Term, Definition, Includes, Excludes, Calculation, Owner, and Status, then provide full entries for terms in conflict.

## Quality Guardrails

- **Never mark a definition "Approved"** unless the user confirms that the owner approved it.
- **Do not merge conflicting meanings into one vague definition.** Two precise terms are better than one that nobody can apply.
- **Do not choose a winner by seniority or frequency alone.** Explain the business impact of each option.
- **List a synonym only when the meaning is the same.** Put near matches under related terms. For example, invoiced revenue and recognized revenue can differ under accounting rules.
- **Never invent formulas, table names, or field links.** Mark the gap instead.
- **Quote regulated or contractual definitions exactly** from the source supplied, and do not rewrite them. Ask legal or finance to confirm them.
- **Flag reporting impact.** A changed definition can alter past results, so recommend an effective date and a decision on restating history.
- **Flag these edge cases:** terms with different legal meanings by country, acronyms with several expansions, translated terms that do not match, and KPIs with the same name but different targets.
- **Keep personal data out of examples.** Use fictional values.

## Example

**Input:** "Our teams disagree about 'Active Customer'. Sales counts anyone with an order or open opportunity in the last 24 months. Finance counts customers invoiced in the last 12 months. Marketing counts contacts who opened an email in the last 90 days."

**Expected output (summary):**

- **Conflict type:** same term, different meaning. The three teams are counting different populations.
- **Recommendation:** use separate terms, and reserve "Active Customer" for the one used in executive reports.

| Proposed term | Draft definition | Suggested owner |
|---|---|---|
| Active Customer | A customer that has at least one posted invoice in the previous 12 months | Finance |
| Active Sales Account | An account that has an order or open opportunity in the previous 24 months | Sales |
| Engaged Contact | A contact that opened at least one marketing email in the previous 90 days | Marketing |

- **Needs input:** should cancelled invoices and intercompany customers be excluded? Is a customer counted by legal entity or by corporate group?
- **Reporting impact:** past dashboards that used the Sales meaning may change, so the owner sets an effective date.
- **Status:** all three entries remain Draft until their owners approve them.
