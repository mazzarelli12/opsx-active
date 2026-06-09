---
name: "OPSX: Explain"
description: Generate a plain-language explainer for a completed change, written for a non-CS-background audience
category: Workflow
tags: [workflow, documentation, experimental]
---

Generate a plain-language `explainer.md` for a completed change.

The explainer is written for someone who codes in Python but has no computer science background — a domain expert (e.g. hydrogeologist, scientist) who wants to understand *what* was changed and *why it matters*, not just the technical diff.

---

**Input**: Optionally specify a change name after `/opsx:explain` (e.g., `/opsx:explain add-auth`). If omitted, infer from conversation context or prompt for selection.

**Steps**

1. **Select the change**

   If a name is provided, use it. Otherwise:
   - Infer from conversation context if the user mentioned a change recently
   - Run `openspec list --json` to get available changes; use **AskUserQuestion tool** if ambiguous

   Announce: "Generating explainer for change: **<name>**"

2. **Read change artifacts**

   Read whichever of these exist in `openspec/changes/<name>/`:
   - `proposal.md` — the *why*: what problem was solved, what changed
   - `design.md` — the *how*: key technical decisions and their rationale
   - `tasks.md` — the *what*: the concrete list of things that were done
   - `report.md` — the *results*: measured data, before/after numbers, observations

   Also read the user profile from the project memory at:
   `~/.claude/projects/-home-smazzarelli--plugins-qgis-cawaqsviz/memory/user_profile.md`

   Use the profile to calibrate tone and depth. For this project the user is a hydrogeologist / researcher with ~1 year of coding experience and no CS background.

3. **Generate the explainer**

   Write `openspec/changes/<name>/explainer.md` following the structure below.

   **Writing rules:**
   - Use plain language. No acronyms without definition. No jargon without analogy.
   - For each technical concept, provide a real-world analogy before the technical explanation.
   - Explain *why something was slow or wrong* before explaining *what was changed*.
   - Include before/after numbers from `report.md` if available — concrete results anchor the explanation.
   - Keep each section short. Prefer two clear paragraphs over one dense one.
   - Do NOT copy text verbatim from `design.md` — that document is for engineers. Rewrite for the audience.
   - Do NOT use bullet lists as a substitute for explanation. Short paragraphs are clearer.

   **Structure:**

   ```markdown
   # Explainer: <change-name>

   ## What was the problem?
   <!-- 2-3 sentences describing the user-facing symptom (e.g. "the plugin froze for 30 seconds after clicking Generate Map").
        No code. No jargon. Just what the user experienced. -->

   ## What did we change?
   <!-- One subsection per major change. For each:
        - Give it a short plain-language title (NOT the task number)
        - Start with a real-world analogy
        - Then explain what the code was doing before and what it does now
        - Keep it to 3-5 sentences per change -->

   ### <Plain-language title for change 1>
   ...

   ### <Plain-language title for change 2>
   ...

   ## What was the root cause?
   <!-- Explain WHY the original code was slow or wrong — the structural reason,
        not just "it was a bug". E.g. "loops that do text conversion don't benefit
        from the speed tricks Python uses for number arrays."
        Use one analogy. Keep it to 1 paragraph. -->

   ## Results
   <!-- If report.md has before/after numbers, show them here in plain language.
        E.g. "Generating a rainfall map dropped from 34 seconds to under 1 second."
        If no numbers available, describe the qualitative improvement. -->
   ```

4. **Confirm and display**

   After writing the file, output a brief summary:
   - File location
   - Number of changes explained
   - Before/after highlight (if report data was available)

**Guardrails**
- Always read all available context files before writing — the quality of the explanation depends on having the full picture
- If `report.md` is missing or empty, note that results section will be qualitative only — do not fabricate numbers
- If `design.md` is deeply technical, focus on the *decision rationale* not the implementation mechanics
- The explainer is a separate file (`explainer.md`) — never append to or overwrite `report.md`
- Tone: conversational, curious, respectful of the reader's domain expertise even if CS background is limited
