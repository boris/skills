# Skills

Collection of AI skills, mostly used with Codex. Each skill packages reusable
instructions for a specific workflow so Codex can apply the same process
consistently across repositories and tasks.

## Enabling Skills in Codex

Clone this repository into your Codex skills directory:

```bash
git clone <repo-url> ~/.codex/skills
```

Codex discovers skills from `~/.codex/skills`. Each skill should live in its own
subdirectory with a `SKILL.md` file that defines its name, description, and
workflow instructions. Restart Codex after adding or updating skills so the
latest definitions are loaded.

## Current Skills

### `analyze-repository`

Deep repository analysis workflow for newly cloned, updated, or unfamiliar
codebases. It guides Codex through read-only inspection of architecture,
directories, dependencies, entry points, key modules, and setup instructions,
then returns the findings in a consistent Markdown format.

### `project-roadmap`

Produces a concise overview of a project with a goal, high-level deliverables
and why they matter, tasks grouped by purpose, and any relevant dependencies,
risks, or success criteria. It keeps enough detail for a development team to
turn the work into tickets without becoming a detailed to-do list.
