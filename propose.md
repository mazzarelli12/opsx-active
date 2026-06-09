---
name: "OPSX: Propose"
description: Propose a new change - create it and generate all artifacts in one step
category: Workflow
tags: [workflow, artifacts, experimental]
---

Propose a new change - create the change and generate all artifacts in one step.

I'll create a change with artifacts:
- proposal.md (what & why)
- design.md (how)
- tasks.md (implementation steps)
- report.md (blank template for you to fill in during implementation)

When ready to implement, run /opsx:apply

---

**Input**: The argument after `/opsx:propose` is the change name (kebab-case), OR a description of what the user wants to build.

**Steps**

1. **If no input provided, ask what they want to build**

   Use the **AskUserQuestion tool** (open-ended, no preset options) to ask:
   > "What change do you want to work on? Describe what you want to build or fix."

   From their description, derive a kebab-case name (e.g., "add user authentication" → `add-user-auth`).

   **IMPORTANT**: Do NOT proceed without understanding what the user wants to build.

   **Alternative — seed from an existing exploration:**

   If the input matches an existing folder in `openspec/explorations/` (not `_promoted/`), treat it as a seed instead of a raw description:

   - Read `openspec/explorations/<name>/exploration.md`
   - Derive the change name from the exploration name (keep it, or propose a variant and confirm with the user)
   - Use the exploration's *Question* + *Decisions reached* as the motivation when generating `proposal.md` in later steps
   - Use *Open questions* as seeds for `design.md` risk/unknowns sections
   - Announce: *"Seeding proposal from exploration `<name>`."*

   If the argument matches neither an exploration nor an obvious kebab-case change name, treat it as a free-form description (existing behavior).

2. **Create the change directory**
   ```bash
   openspec new change "<name>"
   ```
   This creates a scaffolded change at `openspec/changes/<name>/` with `.openspec.yaml`.

3. **Get the artifact build order**
   ```bash
   openspec status --change "<name>" --json
   ```
   Parse the JSON to get:
   - `applyRequires`: array of artifact IDs needed before implementation (e.g., `["tasks"]`)
   - `artifacts`: list of all artifacts with their status and dependencies

4. **Create artifacts in sequence until apply-ready**

   Use the **TodoWrite tool** to track progress through the artifacts.

   Loop through artifacts in dependency order (artifacts with no pending dependencies first):

   a. **For each artifact that is `ready` (dependencies satisfied)**:
      - Get instructions:
        ```bash
        openspec instructions <artifact-id> --change "<name>" --json
        ```
      - The instructions JSON includes:
        - `context`: Project background (constraints for you - do NOT include in output)
        - `rules`: Artifact-specific rules (constraints for you - do NOT include in output)
        - `template`: The structure to use for your output file
        - `instruction`: Schema-specific guidance for this artifact type
        - `outputPath`: Where to write the artifact
        - `dependencies`: Completed artifacts to read for context
      - Read any completed dependency files for context
      - Create the artifact file using `template` as the structure
      - Apply `context` and `rules` as constraints - but do NOT copy them into the file
      - Show brief progress: "Created <artifact-id>"

   b. **Continue until all `applyRequires` artifacts are complete**
      - After creating each artifact, re-run `openspec status --change "<name>" --json`
      - Check if every artifact ID in `applyRequires` has `status: "done"` in the artifacts array
      - Stop when all `applyRequires` artifacts are done

   c. **If an artifact requires user input** (unclear context):
      - Use **AskUserQuestion tool** to clarify
      - Then continue with creation

5. **Create a blank `report.md` scaffold**

   After all schema artifacts are done, create `openspec/changes/<name>/report.md`.
   This file is for the user to fill in during and after implementation — do NOT pre-fill it with generated content.

   The scaffold should contain:
   - A title line: `# Report: <change-name>`
   - A one-line description pulled from the proposal's **Why** section (one sentence max, just enough to remind the user what this change is about)
   - The following blank sections with no content inside them:

   ```markdown
   # Report: <change-name>
   <!-- <one sentence from the proposal Why> -->

   ## Baseline measurement

   ## Validation

   ## Conclusion
   ```

6. **Show final status**
   ```bash
   openspec status --change "<name>"
   ```

7. **If seeded from an exploration, promote it**

   If this proposal was seeded from `openspec/explorations/<name>/`, move the folder out of the live drafts area so it does not linger as a duplicate source of truth:

   ```bash
   mkdir -p openspec/explorations/_promoted
   mv openspec/explorations/<name> openspec/explorations/_promoted/<name>
   ```

   Then write `openspec/explorations/_promoted/<name>/PROMOTED.md`:

   ```markdown
   Promoted to change: openspec/changes/<change-name>/
   Date: <YYYY-MM-DD>
   ```

   Skip this step entirely if the proposal was not seeded from an exploration.

**Output**

After completing all artifacts, summarize:
- Change name and location
- List of artifacts created with brief descriptions (include `report.md` as "blank template for you to fill in")
- What's ready: "All artifacts created! Ready for implementation."
- Prompt: "Run `/opsx:apply` to start implementing."

**Artifact Creation Guidelines**

- Follow the `instruction` field from `openspec instructions` for each artifact type
- The schema defines what each artifact should contain - follow it
- Read dependency artifacts for context before creating new ones
- Use `template` as the structure for your output file - fill in its sections
- **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
  - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
  - These guide what you write, but should never appear in the output

**Guardrails**
- Create ALL artifacts needed for implementation (as defined by schema's `apply.requires`)
- Always read dependency artifacts before creating a new one
- If context is critically unclear, ask the user - but prefer making reasonable decisions to keep momentum
- If a change with that name already exists, ask if user wants to continue it or create a new one
- If seeded from an exploration, always promote the source folder to `_promoted/` after the proposal is created — never leave a live exploration alongside an active change that supersedes it
- Verify each artifact file exists after writing before proceeding to next
