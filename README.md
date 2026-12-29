# Enterprise Data Governance Skills

**Turn Claude into a working data governance analyst.** Ten plug-and-play skills for duplicates, ownership, data quality, SAP migrations, privacy, lineage, and executive reporting.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Format-Agent%20Skills-6f42c1.svg)](https://agentskills.io)
[![Skills: 10](https://img.shields.io/badge/Skills-10-0a7f5a.svg)](#the-10-problems-these-skills-solve)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Skills](#the-10-problems-these-skills-solve) · [Install](#installation) · [Usage](#usage) · [Data safety](#before-you-use-real-data) · [Contribute](CONTRIBUTING.md)

Each skill is one `SKILL.md` file that gives Claude a repeatable method, a fixed output format, and guardrails. Built for data stewards, MDM analysts, and SAP consultants. No code to write.

## See it work

**You paste three supplier records and ask:** "Consolidate these suppliers. Trust SAP first."

| Source | Name | VAT ID | Address |
|---|---|---|---|
| SAP | Müller Maschinenbau GmbH | DE123456789 | Industriestr. 12, Stuttgart |
| Ariba | Mueller Maschinenbau | DE 123 456 789 | Industriestrasse 12, Stuttgart |
| Legacy | Müller Maschinenbau Service GmbH | DE987654321 | Industriestr. 12, Stuttgart |

**The golden record skill tells Claude to return:**

| Pair | Decision | Why |
|---|---|---|
| SAP + Ariba | Auto-merge candidate | Same VAT ID, name, and address after normalization |
| SAP + Legacy | Do not merge | Different VAT IDs at a shared address, so a possible related party |

You also get survivorship rules, an ID crosswalk, and a review queue for the steward. The data above is fictional.

## The 10 problems these skills solve

| # | Industry problem | Skill | What you get |
|---|---|---|---|
| 1 | Duplicate and conflicting records | [`mdm-golden-record-rules`](skills/mdm-golden-record-rules/SKILL.md) | Match rules, survivorship rules, golden records, steward review queue |
| 2 | No clear data ownership | [`data-stewardship-charter`](skills/data-stewardship-charter/SKILL.md) | Stewardship charter, RACI, decision rights, escalation path |
| 3 | Poor data quality and missing inputs | [`data-quality-rule-generator`](skills/data-quality-rule-generator/SKILL.md) | Testable data quality rules with thresholds, severity, and owners |
| 4 | Inconsistent formats across systems | [`data-standardization-rules`](skills/data-standardization-rules/SKILL.md) | Format standards, value mappings, exception list |
| 5 | Confusing business definitions and weak metadata | [`business-glossary-builder`](skills/business-glossary-builder/SKILL.md) | Approval-ready glossary entries and a list of conflicting definitions |
| 6 | Broken ERP / SAP data migrations | [`sap-data-migration-validator`](skills/sap-data-migration-validator/SKILL.md) | Pre-load checks, reconciliation results, go/no-go defect log |
| 7 | Unclassified sensitive data and PII risk | [`data-classification-auditor`](skills/data-classification-auditor/SKILL.md) | Field-level classification, handling controls, risk findings |
| 8 | Privacy and retention compliance | [`privacy-retention-policy`](skills/privacy-retention-policy/SKILL.md) | Retention schedule, disposal rules, questions for legal review |
| 9 | No visibility into data lineage | [`data-lineage-documenter`](skills/data-lineage-documenter/SKILL.md) | Source-to-target lineage map, transformation log, gap list |
| 10 | Struggling to prove governance ROI | [`dq-executive-scorecard`](skills/dq-executive-scorecard/SKILL.md) | Executive scorecard with KPIs, cost of poor quality, and asks |

## Repository structure

```text
enterprise-data-governance-skills/
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── .github/            # issue forms and pull request template
└── skills/
    ├── mdm-golden-record-rules/
    │   └── SKILL.md
    ├── data-stewardship-charter/
    │   └── SKILL.md
    ├── data-quality-rule-generator/
    │   └── SKILL.md
    ├── data-standardization-rules/
    │   └── SKILL.md
    ├── business-glossary-builder/
    │   └── SKILL.md
    ├── sap-data-migration-validator/
    │   └── SKILL.md
    ├── data-classification-auditor/
    │   └── SKILL.md
    ├── privacy-retention-policy/
    │   └── SKILL.md
    ├── data-lineage-documenter/
    │   └── SKILL.md
    └── dq-executive-scorecard/
        └── SKILL.md
```

## Installation

### Option A: Claude app (web or desktop)

1. Turn on **Code execution and file creation** under **Settings > Capabilities**. On Team and Enterprise plans, an owner enables this and Skills for the organization.
2. Download this repository (**Code > Download ZIP**) and unzip it.
3. Zip the single skill folder you want, for example `mdm-golden-record-rules`. The folder itself must sit at the root of the ZIP. Do not upload the ZIP of the whole repository.
4. Upload it using the menu your account shows:
   - **Customize > Skills > + > Create skill > Upload a skill**, or
   - **Plugins > Add > Upload plugin**
5. Check that the skill is switched on in your skills list.

Claude's menus change from time to time. If yours look different, follow [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Option B: Claude Code

**Quick install** into your current project (needs [Node.js](https://nodejs.org)):

```bash
npx skills add Vingsinstitute/enterprise-data-governance-skills --skill '*' --agent claude-code
```

This uses the open-source [skills CLI](https://github.com/vercel-labs/skills), which sends anonymous usage data. Set `DISABLE_TELEMETRY=1` to turn that off.

**Or install with Git** for all your projects (this overwrites any installed skill with the same name):

```bash
git clone https://github.com/Vingsinstitute/enterprise-data-governance-skills.git
mkdir -p ~/.claude/skills
cp -R enterprise-data-governance-skills/skills/* ~/.claude/skills/
```

To share the skills with one project team, copy the folders into that project's `.claude/skills/` directory and commit them. If a skill does not appear, run `/reload-skills`.

### Option C: No installation

Paste the contents of a `SKILL.md` file into a Claude chat, followed by your data and your request.

Other tools that support the Agent Skills specification can use the same folders. Check your tool's documentation for its skills directory.

## Usage

Describe the task in plain language and attach your extract. Claude selects the skill from its description. In Claude Code you can also call one directly, for example `/mdm-golden-record-rules`.

| You want to | Try this prompt |
|---|---|
| Consolidate vendors | "Here are vendor extracts from SAP and Ariba. Find the duplicates and propose golden records. SAP is the trusted source for tax IDs." |
| Assign ownership | "Draft a stewardship charter for our customer data domain. The roles are listed below." |
| Check a migration load | "Validate this business partner load file against the source extract before the mock 2 load." |
| Report to leadership | "Turn these data quality results into a one-page scorecard for the CFO." |

### Suggested order for a new governance program

1. **Set ownership and language:** skills 2 and 5
2. **Understand risk and flow:** skills 7, 8, and 9
3. **Fix the data:** skills 4, 3, and 1
4. **Move and prove:** skills 6 and 10

## Before you use real data

- **Mask or minimize first.** Remove personal data, bank details, and other sensitive fields the task does not need. Follow your organization's AI and data handling policy.
- **Use representative samples.** These skills are strongest at designing rules and reviewing samples. Run full-volume matching or cleansing in your MDM, data quality, or ETL platform.
- **Keep a human approver.** Outputs are recommendations. A data owner should approve merges, deletions, and policy changes before anything reaches production.
- **Get expert review.** Privacy, retention, and classification outputs are not legal advice.

## Review status

- **Tested:** all 10 skills in Claude Code, using short fictional examples.
- **Not yet reviewed:** an independent SAP or privacy specialist has not checked the content. Default thresholds and scores are starting points, not industry standards.
- **Reviewers wanted:** if you work in SAP, MDM, data governance, or privacy, [open an issue](https://github.com/Vingsinstitute/enterprise-data-governance-skills/issues/new/choose) that names the skill, what is wrong, and what you would change. Do not include real company data.

## Contributing

New skills and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Released under the MIT License. See [LICENSE](LICENSE).

SAP, Ariba, and other product names are trademarks of their respective owners. This is an independent community project and is not affiliated with or endorsed by SAP or Anthropic.
