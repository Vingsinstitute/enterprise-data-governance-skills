# Contributing

Thank you for helping data teams work better. This guide covers how to submit a new skill or improve an existing one through a Pull Request.

## What belongs here

A good skill:

- Solves one recurring data governance, MDM, data quality, or ERP data problem
- Produces an artifact a practitioner can use, such as a rule set, register, matrix, or log
- Works from pasted or attached inputs, with no code and no paid tool required
- Does not substantially overlap an existing skill (improve the existing one instead)

For a new skill, open an issue first. Describe the problem, who has it, and the output the skill would produce. Small fixes can go straight to a Pull Request.

## Submit a Pull Request

1. **Fork** this repository and clone your fork.
2. **Create a branch:**

   ```bash
   git checkout -b add-reference-data-manager
   ```

3. **Create one folder and one file:** `skills/<skill-name>/SKILL.md`.
4. **Write the skill** using the template below.
5. **Test it** as described under [Test your skill](#test-your-skill).
6. **Update `README.md`:** add a row to the skills table and a line to the folder tree.
7. **Commit, push, and open a Pull Request** against `main`. Submit one skill per Pull Request.

## SKILL.md template

```markdown
---
name: your-skill-name
description: States what the skill does and what it produces. Use when the user asks to do X, mentions Y, or attaches Z.
license: MIT
metadata:
  version: "1.0"
---

# Your Skill Title

## Role & Purpose
## Required Inputs
## Step-by-Step Workflow
## Output Template
## Quality Guardrails
## Example
```

### Frontmatter rules

| Field | Rule |
|---|---|
| `name` | Required. 1 to 64 characters: lowercase letters, numbers, and single hyphens. No hyphen at the start or end. Must match the folder name exactly. |
| `description` | Required. 1 to 1,024 characters. Say what the skill does **and** when to use it, using words practitioners type. Avoid angle brackets. Quote the value if it contains a colon followed by a space. |
| `license` | Use `MIT` to match this repository. |
| `metadata.version` | Quoted string. Start at `"1.0"` and raise it when behavior changes. |

The full format is defined in the [Agent Skills specification](https://agentskills.io/specification).

### Section rules

| Section | What reviewers look for |
|---|---|
| Role & Purpose | The specific problem solved and where the skill's scope ends |
| Required Inputs | Must-have and optional inputs, plus what Claude does when one is missing |
| Step-by-Step Workflow | Numbered steps with explicit rules, thresholds, and decision points |
| Output Template | Tables or structured Markdown that can be reused without reformatting |
| Quality Guardrails | Real failure modes and edge cases, each with an action |
| Example | One short, fictional input and a summary of the expected output |

### Writing style

- Write instructions to Claude in the imperative: "Flag records with no tax ID."
- Replace vague advice with a testable rule. "Check data quality" is vague. "Flag any mandatory field below 98% populated" is testable.
- Label default thresholds as defaults that the user can change.
- Keep the file under 500 lines.

## Test your skill

1. **Validate the format** with the reference validator (requires Python 3.11 or later):

   ```bash
   pip install skills-ref
   agentskills validate skills/your-skill-name
   ```

2. **Test the trigger.** Install the skill and try three prompts that should activate it and two that should not. Do not name the skill in the prompts.
3. **Test the output** with three inputs: a clean sample, a messy sample, and one with a required input missing. Claude should ask for or flag the missing input, not invent it.

## Pull Request checklist

Copy this into your Pull Request description:

```markdown
- [ ] Folder name matches the `name` field
- [ ] All six sections are present, in the template order
- [ ] `agentskills validate` passes
- [ ] Trigger tested: 3 prompts activate the skill, 2 do not
- [ ] Output tested with clean, messy, and incomplete inputs
- [ ] Example data is fictional
- [ ] No copyrighted or confidential material is included
- [ ] README.md table and folder tree are updated
```

Include one test prompt and a shortened sample of the output so reviewers can see the skill working.

## Data and content rules

- **Never submit real data.** This includes masked production extracts, client names, screenshots, and internal system names.
- **Do not copy proprietary material** from vendors, consultancies, or paid frameworks. Write in your own words and link to public sources.
- **Do not invent facts.** Cite regulations, SAP tables, and standards only when you have checked them.

## Review

Maintainers review for accuracy, practical value, clear triggers, and safety. Expect questions about edge cases. By contributing, you agree that your work is released under the repository's MIT License.
