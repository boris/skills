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
directories, dependencies, entry points, key modules, setup instructions, and
the working and failure modes of the services (how to prove a service is healthy
with concrete commands such as `curl` or gRPC calls, how it can fail, and how to
debug it), then returns the findings in a consistent Markdown format.

### `project-roadmap`

Produces a concise overview of a project with a goal, high-level deliverables
and why they matter, tasks grouped by purpose, and any relevant dependencies,
risks, or success criteria. It keeps enough detail for a development team to
turn the work into tickets without becoming a detailed to-do list.

### `orchestrate`

Runs a task with a Fable model as orchestrator and Opus worker subagents. The
orchestrator plans the work into independent items with acceptance checks,
spawns a worker per item, then verifies each result itself (diff, re-run checks,
worker model from the transcript). Every review and the exact feedback text are
shown to the user before anything is sent back to a worker, with at most three
review rounds per item. Invoke with `/orchestrate <task>`.

This skill depends on Claude Code features (the Agent and SendMessage tools,
`/model fable`, subagent transcripts under `~/.claude/projects`) and does not
apply to Codex.

### `ub-mode`

Applies a reduced set of engineering principles to every code change, in three
phases: First Make it Work (smallest edit, data shape first, TDD, domain
modelling, boundary and type discipline, idempotency), Then Make it Right (root
causes, small verifiable units, behaviour-level tests, CRAP/duplication/mutation
tooling, safe refactoring), and Practice (action log, context hygiene, worktree
cleanup, small commits). Invoke with `/ub-mode` or ask for the reduced
principles.
