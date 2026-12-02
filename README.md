# Suvverize Papers

**Turn a research paper into a visual note that explains the method and keeps its claims tied to the evidence.**

An [Agent Skill](https://agentskills.io/) built for Suveen's Robot Learning Notes. It reads beyond the abstract, explains how the method works, uses the authors' original figures, and reports results alongside the conditions under which they were measured.

[Read the skill](SKILL.md) · [Install](#install) · [Use it](#use-it) · [Website workflow](references/robot-learning-site.md)

[![Example RL Token research note showing the method summary, model dimensions, and an original paper figure](assets/rlt-note.png)](assets/rlt-note.png)

*An example from Suveen's Robot Learning Notes. [Screenshot source](https://github.com/SuveenE/speeches/blob/12a3f52caebc0ba8af6561f1612d83c363e3f0ba/GrokBot/media/rlt-note.png).*

## What you get

A note that answers the questions you need to understand a paper:

| Question | What the note explains |
| --- | --- |
| What is the idea? | The problem, the central contribution, and why the approach helps. |
| How does it work? | Inputs, outputs, stages, and a concrete path through the method. |
| What changes or learns? | What updates, what stays fixed, and what feedback drives improvement. |
| What do the figures show? | Original method diagrams and results, with captions, source links, and readable assets. |
| What do the numbers establish? | Metrics, baselines, evaluation settings, trial counts when reported, and relevant limitations. |
| What do humans supply? | Demonstrations, labels, setup, interventions, and other contributions that affect the result. |

The structure adapts to the paper. A method without a learning loop does not get an invented one. Simulation results stay distinct from hardware trials, and qualitative examples stay distinct from quantitative evidence.

## Install

Requires Node.js 22.20 or later for the [Skills CLI](https://github.com/vercel-labs/skills). This repository is private, so your Git or GitHub CLI authentication needs access to it.

From the project where you want to use the skill:

```sh
npx skills add SuveenE/suvverize-papers
```

Choose your agent in the installer. Add `--global` to use the skill across projects, or select an agent explicitly:

```sh
# Codex
npx skills add SuveenE/suvverize-papers --global --agent codex

# Claude Code
npx skills add SuveenE/suvverize-papers --global --agent claude-code
```

For another supported agent, select it in the interactive installer. Installation makes the instructions available; the agent still needs the tools required to read papers, inspect figures, and produce the requested files.

### Install from a local clone

Use an authenticated clone if you prefer to inspect the files first:

```sh
gh repo clone SuveenE/suvverize-papers
cd suvverize-papers
npx skills add .
```

For a manual installation, copy `SKILL.md`, `references/`, and `agents/` into a folder named `suvverize-papers` inside your agent's skill directory. Keep those files together so the relative references resolve. If the agent does not support skill discovery, ask it to read `SKILL.md` directly.

## Use it

Replace the placeholder with the paper's URL or a local paper file:

```text
Use $suvverize-papers to turn <paper URL or file> into a visual research note.
Explain how the method works, include the original method figure and useful
results figures, and keep each reported result attached to its evaluation setup.
Save the note and figure assets in my notes project.
```

For Suveen's Robot Learning Notes website:

```text
Use $suvverize-papers to add <paper URL> to Robot Learning Notes.
Follow the site's existing article layout and publishing workflow.
Prepare a pull request with the note and original paper figures.
```

`$suvverize-papers` is the Codex invocation form. In other agents, use their invocation syntax or ask for `suvverize-papers` by name. The plain-language request and paper source are the important inputs.

Specify the paper version and destination when they matter. The skill can produce notes for other projects; the Next.js layout and publishing rules apply only to the linked website workflow. Preparing a note does not itself authorize publication or a merge.

## How it works

1. **Read the source.** Establish the paper's identity and version, then inspect its method, experiments, relevant appendices, figures, and limitations.
2. **Explain the mechanism.** Trace what happens, who or what performs each step, what changes, and what feedback is available.
3. **Check the evidence.** Keep claims connected to their source sections, figures, tables, and experimental conditions.
4. **Build the note.** Use original figures with captions, alt text, full-size links, and asset provenance. Adapt the article structure to the paper.
5. **Verify the result.** Check the facts, links, figures, and rendered output. For website changes, also run that project's required checks.

## Repository layout

This repository contains one skill, so its entry point lives at the root:

```text
suvverize-papers/
├── README.md                       Installation and usage
├── SKILL.md                        Core research and writing instructions
├── agents/
│   └── openai.yaml                 Codex display metadata
├── assets/
│   └── rlt-note.png                README example screenshot
└── references/
    └── robot-learning-site.md     Optional website implementation workflow
```

The core format follows the [Agent Skills specification](https://agentskills.io/specification). `agents/openai.yaml` supplies optional Codex metadata; the Markdown instructions and references carry the workflow across agents.

## Review updates

Check for upstream changes without replacing the installed skill:

```sh
npx skills check
```

After reviewing the changes, update this skill explicitly:

```sh
npx skills update suvverize-papers
```

For a manually copied installation, review the Git diff and copy the updated skill files yourself. Changes to the website reference should be checked against the current site repository before use.
