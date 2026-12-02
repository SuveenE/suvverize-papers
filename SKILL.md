---
name: suvverize-papers
description: Create source-checked visual research-paper notes for Suveen's Robot Learning Notes, with original paper figures, clear method explanations, qualified results, and repository publishing practices. Use when asked to add a paper to these notes, make this style of technical paper note, or invoke suvverize-papers; ordinary abstract summaries do not need this workflow.
---

# Suvverize Papers

Turn a research paper into a technical visual note that explains how the method works, what changes or learns, and what the evidence actually establishes. Favor a useful mental model over a compressed retelling of the abstract.

For additions to Suveen's website, read [references/robot-learning-site.md](references/robot-learning-site.md) before implementing. For a different requested destination, preserve the research and writing approach while adapting the artifact to that destination.

## Establish the source

- Resolve supplied links to the actual title, authors/affiliations, publication date, and version before naming the page or branch. Read the paper, not just the user's summary or abstract. Use the requested version; otherwise use the latest available version and record it.
- Prefer primary sources: the paper's HTML/PDF, author project page, and official code. Use available source-fetch tools, including TinyFish where available. HTML is convenient for text and original figure assets; inspect the PDF when formulas, tables, layout, or extraction are ambiguous.
- Read the method, experiments, relevant appendices, figure captions, and limitations. Retrieve additional sections as needed rather than dumping the whole paper into the conversation.
- Build a compact working evidence ledger: claim or number, source section/table/figure, evaluation setting, baseline, sample count, and qualification. It can remain in temporary working notes. Resolve unsupported claims before putting them in the article; identify unresolved uncertainty instead of inventing detail.
- Distinguish the date of the paper/version from the date the note is written.

## Explain the mechanism

Answer the questions that apply to this paper:

- What problem does it address, and what is the one idea to remember?
- What are its inputs, outputs, and main stages? Walk through a concrete observation-to-action or data-to-update path.
- What changes: model weights, a residual controller, generated code, prompts, a skill library, a curriculum, or only inference-time state? State what stays frozen when that distinction matters.
- Which agents or modules exist, what does each observe, and what does each produce? Distinguish separate agent roles from prompt roles, ordinary software modules, and learned motor policies. Do not invent an agent team for a paper without one.
- What feedback drives revision, how are changes validated, and what knowledge persists? Separate generation, within-trial recovery, and learning across trials.
- What do humans supply: code examples, demonstrations, labels, APIs, setup, evaluator checks, calibration, resets, or interventions? Describe optional human feedback separately from the evaluated autonomous protocol.

Explain specialist terms on first use. For example, robot **primitives** are callable perception, planning, or control functions. Show the difference between `pick_up(object)` and composing detection, grasp selection, motion, gripper closure, and lifting when primitive abstraction matters.

Use equations, dimensions, pseudocode, or a small example when they clarify the mechanism. Avoid details that merely make the note sound technical.

## Keep results attached to their protocol

For each headline number, preserve its metric, baseline, benchmark/task scope, evaluation split, and trial count when reported. In particular:

- Percentage-point changes versus relative percentage improvements.
- Code compilation or unit-test success versus robot task success.
- Simulation versus real hardware; quantitative trials versus qualitative demonstrations.
- First-attempt success versus retries/recovery, pass@1 versus pass@N, and greedy versus sampled decoding.
- Fixed development seeds versus held-out evaluation; one run versus independent repeated runs.
- Full environment/task release versus the subset actually benchmarked.
- Online model-judged outcomes versus independent human-assessed evaluation.
- Training-free inference improvements versus post-training or RL.
- Matching human-written reference programs versus matching human operators; account for different retry or compute budgets.

Make the caveat close to the associated claim. Do not present limited transfer evidence as general reliability, a permitted per-task regression as zero regressions, or a proposed iterative process as a demonstrated continual-learning run. A graph of memory growth is not a success-rate graph.

## Use the authors' actual figures

- Include a useful original method/architecture figure and original experimental graphs where available. Choose enough figures to explain and substantiate the note; there is no fixed figure count. If the paper has no graphs, use the relevant original table/figure and say what it measures rather than fabricating one.
- Prefer original assets from the versioned paper HTML. Otherwise extract or render the relevant PDF figure at readable resolution, without clipping axes, legends, panel labels, or units. Never redraw the authors' data as if it were their original graph.
- Preserve aspect ratio. Rasterize SVGs when needed; resize excessively large assets proportionally and keep labels readable. A 2,400px width cap is a useful site convention, not a required resolution for every figure. Inspect the result.
- Add descriptive alt text, the original figure/panel number, a caption explaining how to read it, a verified source anchor or PDF page link, and a link to the local full-size asset. Keep shared legends or explain them explicitly when using isolated panels.
- Store provenance next to the image assets: source paper/version, original asset URLs or PDF page/crop, and any rasterization, resizing, or panel extraction. Call explanatory cards or diagrams summaries so they are distinguishable from original author figures.

## Write the note

Use a plain, explanatory voice with short connected paragraphs. A good note usually contains:

1. Title, a mechanism-focused subtitle, and source identity.
2. The central idea and exactly what improves or learns.
3. Original method figure and a short sequence of explanatory stages.
4. Responsibilities of applicable agents/modules.
5. Deeper explanations of the mechanism and useful distinctions from related methods.
6. Results with original graphs and protocol-aware captions.
7. Human contributions, evidence limits, and primary-source links.

Adapt this structure to the paper. Do not force a non-learning method into an improvement-loop narrative. Compare papers only when the comparison explains a real distinction supported by the sources.

## Finish the authorized deliverable

Verify the rendered result, source links, figures, and factual consistency before delivering it. For website work, follow the linked repository workflow, including local checks, mobile/desktop review, and the user's requested PR/merge scope. Do not treat use of this skill as permission to publish or merge unrelated work.
