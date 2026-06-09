# opsx — OpenSpec slash commands for Claude Code

A set of `/opsx:*` slash commands for the [OpenSpec](https://github.com/Fission-AI/OpenSpec) spec-driven workflow in [Claude Code](https://claude.com/claude-code). This repo bundles the standard OpenSpec experimental commands together with several of my own additions focused on **active learning** and **token economy**.

## Installation

Copy (or symlink) the command files into your Claude Code commands directory so they appear under the `opsx:` namespace:

```bash
# project-local
mkdir -p .claude/commands/opsx
cp *.md .claude/commands/opsx/

# or user-global (available in every project)
mkdir -p ~/.claude/commands/opsx
cp *.md ~/.claude/commands/opsx/
```

Each `.md` file is one slash command. The filename (minus `.md`) becomes the command name, e.g. `explore-socratic.md` → `/opsx:explore-socratic`.

## The commands

### Standard OpenSpec commands

These come from OpenSpec's experimental workflow and are included here essentially unmodified:

| Command | What it does |
|---|---|
| `/opsx:propose` | Propose a new change and generate all its artifacts in one step |
| `/opsx:apply` | Implement the tasks of an OpenSpec change |
| `/opsx:archive` | Archive a completed change |

### My additions and edits

These are **not** part of standard OpenSpec — they are commands I wrote, plus one standard command I extended:

| Command | What it does |
|---|---|
| `/opsx:explain` | Generate a plain-language `explainer.md` for a completed change, written for a domain expert who codes in Python but has no CS background (not just a technical diff). |
| `/opsx:apply-active` | An *active-learning* variant of `apply`. Claude splits the tasks into two buckets: the **core** logic is reserved for **you** to write, and Claude only coaches (escalating help on request) while doing the mechanical tasks itself. Forces you to hold the design weight — and saves tokens by not generating the core logic unless you give up on it. |
| `/opsx:explore-socratic` | The inverse of `explore`: **you** lead and Claude pulls your reasoning out with one pointed question at a time, teaching in one-line facts only when asked. Built for understanding a change deeply rather than having it explained for you. |
| `/opsx:explore` *(extended)* | The standard explore command, with my **parking system** added (see below). |

### The parking system

A way to turn exploration into a cheap, resumable artifact. It lives in two forms across the explore commands:

- **End-of-session parking** (in `/opsx:explore`): when an exploration has produced something worth keeping, Claude offers — only at the end, only on a clear signal — to save it as `openspec/explorations/<name>/exploration.md`, a lightweight snapshot of the thinking that can later feed `/opsx:propose`.
- **Park-and-restart** (in `/opsx:explore-socratic`): a token strategy. When a Socratic thread gets long, Claude offers to compress it into a terse `exploration.md` (decisions + open questions + key file refs) so you can start a fresh, cache-cold thread cheaply instead of replaying the whole transcript.

The common thread in all of my additions: **make the user think and learn**, and **spend tokens deliberately** — Claude does the mechanical work and pulls the reasoning out of you, rather than doing the reasoning for you.

## License

MIT
