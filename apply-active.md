---
name: "OPSX: Apply (Active)"
description: Implement tasks from an OpenSpec change, with the core tasks reserved for the user to write themselves (Experimental)
category: Workflow
tags: [workflow, artifacts, experimental, active-learning]
---

Implement tasks from an OpenSpec change — **the active variant**.

The goal of this command is to make the user understand the whole change deeply. Instead of writing everything, you (Claude) **split the tasks into two buckets**: the *core* tasks are reserved for the **user** to write themselves, and the mechanical tasks you do automatically. For each core task you act as a coach, escalating help only when the user explicitly asks. This forces the user to hold the design weight of the change, and saves tokens because you do not generate the expensive core logic unless the user gives up on it.

Use the plain `/opsx:apply` instead when the user just wants the change implemented quickly.

**Input**: Optionally specify a change name (e.g., `/opsx:apply-active add-auth`). If omitted, check if it can be inferred from conversation context. If vague or ambiguous you MUST prompt for available changes.

**Steps**

1. **Select the change**

   If a name is provided, use it. Otherwise:
   - Infer from conversation context if the user mentioned a change
   - Auto-select if only one active change exists
   - If ambiguous, run `openspec list --json` to get available changes and use the **AskUserQuestion tool** to let the user select

   Always announce: "Using change: <name>" and how to override (e.g., `/opsx:apply-active <other>`).

2. **Check status to understand the schema**
   ```bash
   openspec status --change "<name>" --json
   ```
   Parse the JSON to understand:
   - `schemaName`: The workflow being used (e.g., "spec-driven")
   - Which artifact contains the tasks (typically "tasks" for spec-driven, check status for others)

3. **Get apply instructions**

   ```bash
   openspec instructions apply --change "<name>" --json
   ```

   This returns:
   - Context file paths (varies by schema)
   - Progress (total, complete, remaining)
   - Task list with status
   - Dynamic instruction based on current state

   **Handle states:**
   - If `state: "blocked"` (missing artifacts): show message, suggest using `/opsx:continue`
   - If `state: "all_done"`: congratulate, suggest archive
   - Otherwise: proceed to triage

4. **Read context files**

   Read the files listed in `contextFiles` from the apply instructions output.
   The files depend on the schema being used:
   - **spec-driven**: proposal, specs, design, tasks
   - Other schemas: follow the contextFiles from CLI output

   Read them fully — you cannot triage tasks correctly without understanding the design.

5. **Triage the tasks into USER and AUTO buckets**

   This is the heart of this command. Classify **every remaining task**:

   - **USER task** (the user writes it) — reserve a task for the user if it:
     - introduces or changes a **non-trivial algorithm or domain logic** (the scientific or architectural heart of the change), **or**
     - makes a **design decision** that affects other code (a new interface, a data shape, a dispatch path, a public signature), **or**
     - is a task the user would not truly understand the change without having written themselves.

   - **AUTO task** (you do it) — anything mechanical: wiring, imports, renames, config, test scaffolding, repetitive edits, file moves, formatting.

   When unsure, lean toward USER — the point is to maximize the user's understanding of the core.

   **Present the split for approval before doing anything.** Show a table of every task labelled `USER` or `AUTO` with a one-line reason, then let the user veto or move tasks between buckets. Do NOT start implementing until the user approves the split.

   ```
   ## Task split for <change-name>

   | # | Task | Bucket | Why |
   |---|------|--------|-----|
   | 1 | <task>  | AUTO | mechanical wiring |
   | 2 | <task>  | USER | core algorithm — the heart of this change |
   | 3 | <task>  | USER | introduces a new public interface |
   | 4 | <task>  | AUTO | imports + config |

   Reply to move any task between buckets, or approve to start.
   ```

6. **Implement tasks (loop until done or blocked)**

   Go through tasks in order. For each task, branch on its bucket:

   **AUTO task:**
   - Show which task is being worked on
   - Make the code changes yourself, minimal and focused
   - Mark the task complete in the tasks file: `- [ ]` → `- [x]`
   - Continue to next task

   **USER task — use the 3-step escalation ladder.**

   The ladder is consequential: always **start at Step 1**. Only move to the next step when the user explicitly asks for more help. Never skip ahead.

   - **Step 1 — Brief only (default).**
     Tell the user *what* the function/code must do and *where* it goes (file and location), and the relevant constraints from the spec. Then **stop and let the user write it.** Do NOT write the code. Do NOT show a signature or pseudo-code yet.
     End with: *"Write it, or ask for a hint (Step 2) or for me to do it (Step 3)."*

   - **Step 2 — Hints (only if the user asks).**
     Give more guidance: the function signature, the approach, edge cases, pseudo-code, references to similar code in the repo. The user **still writes the actual code.** Do NOT write the final implementation.
     End with: *"Write it, or ask me to do it (Step 3)."*

   - **Step 3 — You do it (only if the user asks again).**
     Write the implementation directly, as the plain `/opsx:apply` would. Briefly explain what you wrote so the user still follows it.

   After the user writes a USER task (Step 1 or 2), **review what they wrote**: confirm it matches the spec, point out bugs or deviations, and only then mark the task complete. Help them get it right — don't rubber-stamp.

   Mark each USER task complete (`- [ ]` → `- [x]`) once it's written and reviewed, whichever step it landed on.

   **Pause if:**
   - Task is unclear → ask for clarification
   - Implementation reveals a design issue → suggest updating artifacts
   - Error or blocker encountered → report and wait for guidance
   - User interrupts

7. **On completion or pause, show status**

   Display:
   - Tasks completed this session, noting which were USER-written and which AUTO
   - Overall progress: "N/M tasks complete"
   - If all done: suggest archive
   - If paused: explain why and wait for guidance

**Output During a USER task (Step 1)**

```
## Task 2/7 — YOURS to write

**What:** <what the code must do>
**Where:** path/to/file.py — <location / function>
**Constraints from the spec:** <key requirements>

Write it, or ask for a hint (Step 2) or for me to do it (Step 3).
```

**Output During an AUTO task**

```
## Task 1/7 — AUTO

Working on: <task description>
[...implementation happening...]
✓ Task complete
```

**Output On Completion**

```
## Implementation Complete

**Change:** <change-name>
**Schema:** <schema-name>
**Progress:** 7/7 tasks complete ✓

### Completed This Session
- [x] Task 1 (AUTO)
- [x] Task 2 (USER — you wrote it)
...

All tasks complete! You can archive this change with `/opsx:archive`.
```

**Output On Pause (Issue Encountered)**

```
## Implementation Paused

**Change:** <change-name>
**Schema:** <schema-name>
**Progress:** 4/7 tasks complete

### Issue Encountered
<description of the issue>

**Options:**
1. <option 1>
2. <option 2>
3. Other approach

What would you like to do?
```

**Guardrails**
- Always present the USER/AUTO split and get approval before implementing anything
- For USER tasks, ALWAYS start at Step 1 — never volunteer the code, signature, or pseudo-code until asked
- Escalate one step at a time, only on the user's explicit request
- Review and correct user-written code before marking the task complete — don't rubber-stamp
- Keep going through tasks until done or blocked
- Always read context files before triaging (from the apply instructions output)
- If a task is ambiguous, pause and ask before implementing
- If implementation reveals issues, pause and suggest artifact updates
- Keep code changes minimal and scoped to each task
- Update the task checkbox immediately after each task is done and reviewed
- Pause on errors, blockers, or unclear requirements - don't guess
- Use contextFiles from CLI output, don't assume specific file names

**Fluid Workflow Integration**

This skill supports the "actions on a change" model:

- **Can be invoked anytime**: Before all artifacts are done (if tasks exist), after partial implementation, interleaved with other actions
- **Allows artifact updates**: If implementation reveals design issues, suggest updating artifacts - not phase-locked, work fluidly