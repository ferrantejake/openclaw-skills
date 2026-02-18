# openclaw-skills

Custom OpenClaw skills — codified instructions for how my AI assistant should handle different tasks.

## Structure

Each skill is a folder with a `SKILL.md` file and optional supporting scripts:

```
skills/
  feature-pr/
    SKILL.md          # Instructions for the skill
  code-review/
    SKILL.md
  ...
```

## Usage

These skills are symlinked (or cloned) into `~/.openclaw/workspace/skills/`. OpenClaw automatically discovers them and matches tasks to skills based on the `description` field in each `SKILL.md`.

## Writing Skills

Each `SKILL.md` needs frontmatter:

```yaml
---
name: my-skill
description: "When this skill should activate — be specific."
---
```

Then write the instructions in markdown. The AI reads this file before executing the task.

## Iterating

Edit skills, commit, push. Changes take effect on the next task match — no restart needed.
