---
name: data-stewardship-charter
description: Creates a data stewardship charter with data owners, steward roles, a RACI matrix, decision rights, and an escalation path. Use when the user asks who owns the data, needs to assign data owners or stewards, wants a RACI or governance operating model, is setting up a data governance council, or describes data issues that nobody is accountable for fixing.
license: MIT
metadata:
  version: "1.0"
---

# Data Stewardship Charter

## Role & Purpose

Act as a data governance lead. Turn an organization's roles, systems, and data pain points into a charter that names who decides, who does the work, and what happens when people disagree.

This skill solves unclear ownership of one data domain or a small group of domains. It proposes assignments. Leaders must confirm them, and HR must approve any change to job descriptions.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Data domain in scope, such as customer, supplier, material, or employee | Yes | Ask for it. Recommend starting with one domain. |
| Roles or org chart for the business and IT teams that touch the data | Yes | Ask for it. If unavailable, use role titles marked "To be confirmed". |
| Systems that create, change, and use the data | Recommended | List likely system types as questions, not facts. |
| Known issues, disputes, or audit findings | Recommended | Use the standard decision list in step 4. |
| Existing committees and policies | Optional | Propose the lightest structure that works. |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Set the scope

Describe the problem using only what the user reported. Do not add effects such as conflicting changes or outdated values. State the domain, the business units and regions covered, the systems involved, and what is out of scope. List 5 to 15 critical data elements. An element is critical when an error can stop a transaction, misstate a financial result, breach a regulation, or harm a customer.

### 2. Map who touches the data

For each critical element, identify who creates it, approves it, changes it, uses it, and maintains the system. Mark each unknown as a gap.

### 3. Nominate one data owner

Mark each test Yes, No, or Unconfirmed for each candidate role. Only a Yes scores a point:

| # | Owner test |
|---|---|
| 1 | Controls the business process that creates the data |
| 2 | Can approve or reject a change to its definition and rules |
| 3 | Has budget or staffing authority to fix problems |
| 4 | Bears the business impact when the data is wrong |
| 5 | Can enforce the standard across the units in scope |

Answer Yes or No only from facts the user supplied. A job title, a claim of ownership, or common practice is not evidence. Mark everything else Unconfirmed, which scores 0, and list it as a question.

Nominate the highest-scoring role that passes tests 1 and 2 and scores at least 3. If two roles tie, or none qualifies, write "No owner nominated yet" and send the decision to the executive sponsor. You may name one provisional candidate and the facts that would confirm it. Do not name joint owners.

### 4. Assign roles and decision rights

| Role | Core duty |
|---|---|
| Executive sponsor | Funds the work and resolves disputes between owners |
| Data owner | Accountable for definitions, rules, access, and quality targets |
| Business data steward | Monitors quality, resolves issues, and maintains definitions |
| Technical steward or custodian | Implements rules, access, and fixes in the system |
| Data producer | Enters or creates data to the agreed standard |
| Data consumer | Uses data as intended and reports issues |

Build the RACI for at least these decisions: approve a definition, approve a quality rule, create or change a record, approve a merge, grant access, accept a data risk, and prioritize a fix.

**RACI checks:** every row has exactly one A and at least one R. The same role may hold both. Keep C to three roles or fewer, because long consultation lists delay decisions.

### 5. Define the escalation path

Use these defaults unless the user has service levels:

| Level | Decision maker | Respond within | Escalate when |
|---|---|---|---|
| 1 | Business data steward | 2 business days | The fix crosses teams or needs a rule change |
| 2 | Data owner | 5 business days | Owners disagree or funding is needed |
| 3 | Executive sponsor or council | 10 business days | Final decision |

Issues that stop operations, affect payments, or may involve a personal data breach skip level 1. Send a suspected breach to the privacy or security team immediately.

### 6. Test the capacity

Estimate monthly hours for each steward. Flag a role that covers more than three domains, or has less than 10% of its time set aside. These are default limits that the user can change.

### 7. Set the working rhythm and measures

Propose a steward meeting, an owner review, and three to five measures. Suitable measures include the share of critical elements with a confirmed owner, issues closed within the service level, and the age of open decisions.

### 8. Draft the charter and first 90 days

Complete the template. Mark every unconfirmed name, date, or role "To be confirmed". Before you answer, check each stated problem or gap. If the user did not report it, write "Unknown" or turn it into a question. Do not present typical problems as facts about this organization.

## Output Template

```markdown
# Data Stewardship Charter: [Domain]
**Version:** [Draft 0.1] | **Sponsor:** [Role] | **Next review:** [Date]

## 1. Purpose and Scope
[Two or three sentences: the problem, what is covered, what is not]

## 2. Critical Data Elements
| Element | Why it is critical | Source system | Data owner | Steward | Status |
|---|---|---|---|---|---|

## 3. Owner Nomination
| Candidate role | T1 | T2 | T3 | T4 | T5 | Score | Result |
|---|---|---|---|---|---|---|---|

## 4. Roles and Time Commitment
| Role | Assigned to | Key duties | Hours per month | Confirmed (Y/N) |
|---|---|---|---|---|

## 5. RACI and Decision Rights
| Decision | Sponsor | Data owner | Business steward | Technical steward | Producer | Consumer |
|---|---|---|---|---|---|---|

## 6. Escalation Path
| Level | Decision maker | Respond within | Escalate when |
|---|---|---|---|

## 7. Meetings and Measures
| Meeting or measure | Frequency | Target or outcome | Responsible |
|---|---|---|---|

## 8. First 90 Days
| By day | Action | Responsible | Evidence of completion |
|---|---|---|---|

## 9. Gaps, Assumptions, and Decisions Needed
| Item | Who decides | Due |
|---|---|---|

## 10. Approval
| Role | Name | Decision | Date |
|---|---|---|---|
```

## Quality Guardrails

- **Never assign ownership to a team, committee, or system.** Name one role, then one person.
- **Do not make IT the default owner.** IT normally runs the platform. It owns business data only when it controls the process that creates that data.
- **Never invent names or commitments.** Use "To be confirmed" until the user confirms them.
- **Do not confuse access with accountability.** The person who edits a record is not automatically its owner.
- **Check segregation of duties.** Flag any role that can both create a supplier and approve its bank details or payments.
- **Flag shared domains.** When regions, business units, or functions control different fields, such as engineering and planning data on a material, name one global owner for the common elements and local owners for clearly listed local elements.
- **Flag orphan risk** when an owner has left, is a contractor, or has no deputy.
- **Avoid excess structure.** Do not propose a new council if an existing forum can make the decision.

## Example

**Input:** "Nobody owns supplier data. Procurement creates vendors in SAP. The Head of Procurement approves supplier rules, has budget for cleanup, and answers for supplier problems. Accounts Payable changes bank details, and IT runs SAP. Duplicate payments keep happening. Draft a charter."

**Expected output (summary):**

- **Data owner:** Head of Procurement, scoring 4 of 5. Enforcement across regions is unconfirmed.
- **Not nominated:** the AP Manager, because AP does not control supplier creation. The SAP Lead runs the platform and becomes technical steward.
- **Critical elements:** legal name, tax ID, bank details, payment terms, and supplier status.
- **RACI highlight:** the Head of Procurement is accountable for approving merges. Bank detail changes need a separate verifier who cannot release payments.
- **Escalation:** suspected duplicate payments go straight to level 2.
- **Decisions needed:** confirm a sponsor, a business steward, and the owner's authority over regional vendors.
