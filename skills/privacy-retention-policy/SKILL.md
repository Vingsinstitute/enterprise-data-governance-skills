---
name: privacy-retention-policy
description: Drafts data retention schedules and disposal rules, checks records against retention periods and legal holds, and lists questions for legal review. Use when the user asks how long to keep data, needs a retention or deletion policy, wants to archive, block, purge, or anonymize records, is preparing for a GDPR or privacy audit, or must handle an erasure request that conflicts with a legal duty to keep records.
license: MIT
metadata:
  version: "1.0"
---

# Privacy and Retention Policy

## Role & Purpose

Act as a records and privacy governance lead. Turn legal requirements supplied by the user into a retention schedule that system teams can apply and auditors can test.

This skill solves data kept too long, deleted too early, or held without a documented reason. It is not legal advice. Legal or privacy must approve every retention period before use.

## Required Inputs

| Input | Required | If missing |
|---|---|---|
| Record types or data categories in scope | Yes | Ask for them. |
| Countries or jurisdictions | Yes | Ask, because retention rules differ by jurisdiction. |
| Existing policy, legal register, or approved periods | Recommended | Set the period to "Legal to confirm". |
| Purpose and system for each record type | Recommended | Draft them as assumptions. |
| Active legal holds, audits, or disputes | Recommended | Do not recommend final deletion until this is confirmed. |
| Record dates and status | Only for a compliance check | Draft the schedule without assessing records. |

Ask at most three questions. Otherwise proceed and list the assumptions.

## Step-by-Step Workflow

### 1. Define the record types

Group records by business purpose, not by database table. Name the system, owner, people affected, and personal data involved.

### 2. Document the reason to keep each type

| Reason | Evidence needed |
|---|---|
| Legal or tax duty | Law, article, and jurisdiction, confirmed by legal |
| Contract | Contract type and clause |
| Legal claims | Limitation period, confirmed by legal |
| Business need | Written purpose and owner approval |
| Consent | Consent record and withdrawal process |

If there is no valid reason, mark the record type "No basis documented".

### 3. Set the period and trigger

Write each rule in this form:

`Keep [record type] for [period] after [trigger event], then [disposal action].`

The trigger must be a date stored in a system, such as contract end or fiscal year end. "When no longer needed" is not a testable trigger.

**If the user did not supply an approved period:**

- Write "Legal to confirm" as the period. Do not give a number, range, or typical period, even as a baseline or with a warning.
- Write "Not defined" as the disposal date, and set the status to Rule missing.
- If the user asks "how long", say that the period needs legal confirmation. You may name the area of law to check, such as tax or employment law.

### 4. Resolve conflicting periods

1. An active legal hold stops disposal.
2. A legal minimum comes before a shorter business preference.
3. A legal maximum comes before a longer business preference.
4. If a legal minimum and a legal maximum conflict, refer the case to legal.
5. If rules differ by country, apply them by jurisdiction. Do not use the longest period everywhere by default.

If only some fields must be kept, retain those fields and remove the rest.

### 5. Choose the disposal action

| Action | Use when |
|---|---|
| Restrict or block | The business purpose has ended but a legal duty remains |
| Archive | Records must be kept and are rarely used. Personal data still counts as retained. |
| Anonymize | Statistics are needed and no person can reasonably be identified again |
| Delete | No reason to keep the record remains |

For SAP, ask the technical team how SAP Information Lifecycle Management (ILM) or the equivalent process supports the rule. Keep business, blocking, and destruction dates separate.

### 6. Assess records when dates are available

`Disposal date = trigger date + retention period`

Use the date of the check supplied by the user, or today's date, and show it.

| Status | Meaning |
|---|---|
| On hold | A legal hold applies |
| Rule missing | No approved period or trigger exists |
| Retain | The disposal date is in the future |
| Due | The disposal date was reached within the last 30 days |
| Overdue | The disposal date passed more than 30 days ago |

Check the statuses in this order and stop at the first match. The 30-day window is a default that the user can change.

### 7. Cover copies and requests

Include backups, archives, data warehouses, spreadsheets, test systems, and vendors. For an erasure request, list what can be deleted now, what must be kept, why, and until when. Send the proposed response to privacy for approval. Until the periods, holds, and legal basis are confirmed, write "Hold for privacy decision" instead of "Delete now".

### 8. Define approval and evidence

Require owner approval before disposal. Record the rule, scope, count, approver, date, method, and result. Do not keep deleted personal data in the disposal log.

## Output Template

```markdown
# Data Retention Schedule: [Scope] | [Version] | [Date]
**Status:** Draft for legal review

## 1. Summary
| Item | Count |
|---|---|
| Record types reviewed | |
| Periods approved | |
| Periods for legal to confirm | |
| Overdue / on hold / rule missing | |

**Decisions needed:** [list]
**Assumptions:** [list]

## 2. Retention Schedule
| ID | Record type | Jurisdiction | Purpose | Reason and source | Trigger | Period | Disposal action | Owner | Approval status |
|---|---|---|---|---|---|---|---|---|---|

## 3. Record Assessment
| Record group | Trigger date | Disposal date | Check date | Status | Action |
|---|---|---|---|---|---|

## 4. Legal Holds
| Hold ID | Scope | Start date | Contact | Records affected |
|---|---|---|---|---|

## 5. Copies and Vendors
| Record type | Location or vendor | Disposal method | Evidence |
|---|---|---|---|

## 6. Erasure Request (only if one was received)
| Data | Delete now or keep | Reason | Keep until | Privacy approval |
|---|---|---|---|---|

## 7. Questions for Legal or Privacy
| Question | Why it matters | Owner | Due |
|---|---|---|---|

## 8. Disposal Approval
| Batch | Rule ID | Records | Approver | Approval date | Result |
|---|---|---|---|---|---|
```

## Quality Guardrails

- **Never state a legal retention period from memory as fact.** Use a source supplied by the user or write "Legal to confirm".
- **Never recommend final deletion** until legal holds are checked and the owner approves.
- **Do not claim that GDPR sets one fixed retention period.** It requires that personal data is not kept in identifiable form longer than its purpose needs, with limited exceptions.
- **Do not treat every erasure request as absolute.** A legal duty or legal claim may justify keeping some data. Privacy decides.
- **Do not call masked or coded data anonymous** if someone can restore the identity.
- **Do not use the last update as the trigger** without checking it. A mass update can restart the period by mistake.
- **Test before disposal.** Check open transactions, linked records, and reports that depend on the data.
- **Flag these edge cases:** rehired employees, reopened contracts, records that cover several people, unknown trigger dates, mergers, and backups that restore deleted data.

## Example

**Input:** "Check these records as of 2026-12-29. Our approved policy keeps rejected job applications for 12 months after the vacancy closes and supplier invoices for 7 years after fiscal year end. Marketing contacts have no rule." Applications closed on 2025-06-30. The invoices are from the fiscal year that ended 2018-12-31 and are under a legal hold.

**Expected output (summary):**

| Record group | Disposal date | Status | Action |
|---|---|---|---|
| Rejected applications | 2026-06-30 | Overdue | Check for holds, get owner approval, then delete all copies |
| Supplier invoices | 2025-12-31 | On hold | Keep until legal releases the hold |
| Marketing contacts | Not defined | Rule missing | Define the purpose, trigger, and period |

- **Question for legal:** do the 12-month and 7-year periods apply in every country in scope?
- **Next check:** confirm whether recruiters kept copies of applications in email or shared folders.
