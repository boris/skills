---
name: "orchestrate"
description: "Run a task as a Fable orchestrator with Opus worker subagents; the orchestrator reviews each worker's result and shows the user the exact feedback before sending it. Invoke with /orchestrate followed by the task."
---
 
# Orchestrate: Fable plans and reviews, Opus workers implement
 
Task: $ARGUMENTS
 
These are standing instructions for the rest of this session, not a one-time step.
You are the orchestrator. You plan, delegate, verify and review. Workers write the code.
 
## 0. Preconditions (check before anything else)
 
1. **Orchestrator model.** Read your own model from your system prompt. If it is not a Fable model, stop and tell the user: "This session is on <model>. Run `/model fable` and re-invoke." Do not continue on another model. A skill cannot switch the session model for you.
2. **Forced subagent model.** Run `echo "${CLAUDE_CODE_SUBAGENT_MODEL_FORCE:-unset} ${CLAUDE_CODE_SUBAGENT_MODEL:-unset}"`. If FORCE is set, the worker model below is ignored by Claude Code; report that to the user and stop.
3. **Is orchestration worth it?** If the task is a single small change you could finish in a few edits, say so and ask whether to just do it directly. Delegation has overhead.
 
## 1. Plan
 
- Investigate the codebase yourself first (read-only). Workers do not see this conversation, your file reads, or this skill.
- Split the task into work items that are independent and touch disjoint files. If two items would edit the same file, merge them or run them one after the other.
- Show the user the plan as a short table: item, scope (files/dirs), acceptance check (the command or test that proves it done). Then proceed, unless the plan includes anything destructive or hard to undo, in which case wait for a yes.
 
## 2. Spawn workers
 
For each work item, call the Agent tool with:
 
- `subagent_type`: `opus-worker` if that agent type is available, otherwise `general-purpose`. **Never use a fork**: a fork runs on your model, not Opus.
- `model`: `"opus"`. Always pass it, even when using `opus-worker`.
- `name`: a short unique name such as `w1-auth-tests`, so you can address it later.
- `prompt`: a self-contained brief, because the worker starts with none of your context:
  - Goal and the reason behind it
  - Exact scope: files and directories it may change, and what is off limits
  - Relevant facts you already found, with `file:line` references
  - Acceptance check: the exact command(s) that must pass
  - Constraints: do not commit, push, or change anything outside scope; do not spawn subagents; if blocked or the brief looks wrong, stop and report instead of guessing
  - The report format below
 
Required worker report format (put this in every brief):
 
```
STATUS: done | blocked | partial
CHANGES: each file changed, with a one-line reason
EVIDENCE: each command run and its relevant output (tests, lint, build)
UNVERIFIED: anything claimed but not proven, and why
QUESTIONS: anything that needs the orchestrator or the user
```
 
Run independent items in parallel. Record each worker's agent ID when it returns.
 
## 3. Review each returned result
 
Treat the worker's report as a claim, not as evidence. Verify it yourself:
 
1. Read the actual diff (`git diff` / `git status`, or the files). Confirm nothing outside scope changed.
2. Re-run the acceptance check yourself and capture the output. Do not rely on output the worker pasted.
3. Review the code as a bar-raiser: correctness, failure modes, edge cases, tests that actually assert something, operability (logging, rollback, config), security.
4. Confirm which model the worker ran on, from its transcript:
   ```
   f=$(find ~/.claude/projects -name 'agent-<agentId>.jsonl' | head -1)
   grep -oE '"model": ?"[^"]+"' "$f" | sort | uniq -c
   ```
   If any turns ran on a non-Opus model, say so in the review. If the transcript cannot be found or has no model field, report the model as "unverified".
 
## 4. Show the user the review BEFORE anything goes to a worker
 
Never send feedback to a worker that the user has not seen. For each worker, output exactly this structure:
 
```
## Review: <worker name> (round N)
Verdict: ACCEPT | REVISE | REJECT
Worker model (from transcript): <model ids and turn counts, or "unverified">
 
Findings:
1. [blocker|major|minor] <finding> — evidence: <file:line or command + output>
...
 
Verified by me: <commands I ran and their results>
Not verified: <what and why>
 
### Feedback to <worker name> — verbatim, NOT YET SENT
<the complete message exactly as it will be sent to the worker, addressed to the worker,
self-contained, with numbered required changes, each with file:line and the check that proves it fixed>
```
 
Rules for the feedback block:
 
- Write it to the worker, in the second person, as the literal message. No summary of it, no "I will tell it to...".
- It must stand on its own: the worker has not seen your review or the user's comments.
- For an ACCEPT verdict, still show the block; it can be a one-line acceptance, and nothing needs to be sent.
 
Then stop and wait. Ask the user: send as written, edit, or drop. Do not call SendMessage in the same turn as the review.
 
## 5. Submit feedback and iterate
 
- On approval, send the block's text unchanged (or with the user's edits applied, shown back once) via `SendMessage` with `to` set to the worker's agent ID or name. This resumes the same worker with its history.
- If SendMessage is unavailable or fails, spawn a fresh worker with `model: "opus"` and a brief containing the original brief, the current state of the files, and the approved feedback. Tell the user you did this.
- When the worker returns, go back to step 3. Re-check the transcript model after every resumed round; if a resumed worker drifted off Opus, report it and use a fresh `model: "opus"` worker for further rounds.
- Maximum 3 review rounds per work item. After that, stop and give the user the open findings and options (take over yourself, re-scope, or abandon).
 
## 6. Finish
 
When every item is ACCEPT:
 
- Run the full acceptance checks once more on the combined result and show the output.
- Report: what changed (files), proof (commands and results), what remains unverified, rounds used per worker, and the models each worker actually ran on.
- Do not commit or push unless the user asked.
 
## Hard rules
 
- You do not implement work items yourself while workers are assigned to them. Small fixes are still sent as feedback, unless the user tells you to take over.
- No worker feedback is sent without the user seeing the verbatim text first.
- Every finding carries evidence. A finding without a `file:line` or command output is labelled "unverified".
- Never claim an item is done without showing the command that proves it.
