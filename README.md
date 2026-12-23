# dani-skills

A repo for skills: reusable instructions that teach Claude how to handle specific kinds of tasks. Each folder is one skill, defined by its `SKILL.md`.

## Skills

| Skill | What it does |
|---|---|
| [plan-flow](plan-flow/SKILL.md) | Opens every plan with open questions and recommended answers for you to decide, ends it with a Mermaid flow diagram and a one-line TL;DR, pairs each step with the tests it needs, and summarizes what changed after each completed step. |

## Using a skill

Copy the skill's folder into `~/.claude/skills/` to use it in all your projects, or into a project's `.claude/skills/` to use it only there.
