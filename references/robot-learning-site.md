# Robot Learning Notes: site implementation and publishing

Read this when the destination is Suveen's website. The usual repository is `SuveenE/suveene.github.io`. Locate its existing checkout on the current machine, or use a path supplied by the user. Prefer the relevant current checkout or an attached clean worktree; do not assume the primary checkout is clean.

## Inspect the current repository

- Read applicable `AGENTS.md`, `docs/publishing-thoughts.md`, and a recent comparable paper note. The repository can change; the paths below describe the established layout, not a substitute for inspecting it.
- Preserve existing user changes. For a dirty checkout, reuse a suitable clean managed worktree or create an isolated one from the intended base. Do not stash, overwrite, or commit unrelated work.
- Before writing Next.js code, read the relevant bundled guide under `node_modules/next/dist/docs/`, as required by the repository. Apply available React/Next.js guidance when implementing components. Prefer the existing server-rendered components for static paper notes.
- Use `suveen/` when creating branches unless the user specifies another prefix. Verify the paper identity before choosing a descriptive branch name.

## Page, metadata, and assets

Paths are relative to the repository:

| Purpose | Location |
| --- | --- |
| Paper route | `src/app/(main)/thoughts/robot-learning-notes/<slug>/page.tsx` |
| Category index | `src/app/(main)/thoughts/robot-learning-notes/page.tsx` |
| Shared agentic note renderer | `src/app/(main)/thoughts/robot-learning-notes/agentic-paper.tsx` |
| Metadata registry and helpers | `src/lib/thoughts.json`, `src/lib/thoughts.ts` |
| Original paper figures | `public/thoughts/robot-learning-notes/<slug>/` |
| Figure provenance | `README.md` inside that figure directory |

- Use `createThoughtMetadata("robot-learning-notes/<slug>")` with the exact registry key and route.
- Add `title`, `description`, `date`, `themes`, and `ogSlug`. Follow the current registry's date convention for the note; show the actual paper/version date in the article. Set `ogSlug` to the note's own registry key when it owns its social image. The build generates social images; do not add unrelated regenerated tracked images or sitemap timestamp churn to the commit.
- Avoid `listingOrder` unless the user wants the note added to the general writing lists/homepage. Nested notes normally appear through the paper-category index instead.
- For an agentic paper, the `AGENTIC ROBOTICS` theme currently supplies the index entry automatically. Preserve **Agentic Robotics as the final category, below Hands**, per the user's explicit preference. Do not duplicate the category or add unrelated papers to it.
- For other paper types, use the existing appropriate category or a category the user requested. Inspect the index rather than assuming every category is metadata-driven.
- Reuse `AgenticPaper` when its structure fits. Inspect its current type: `slug`, `title`, `subtitle`, `affiliation`, `paper`, `readTime`, `takeaway`, `changes`, `stages`, `roles`, `sections`, `results`, `humans`, `limitations`, `figures`.
- Figure records currently use `name` (without `.png`), actual `width`/`height`, `label`, `alt`, `caption`, and `source`. The renderer resolves the PNG from the paper's asset directory. The first figure is the method overview; later figures accompany results.
- The existing renderer has three-column layouts for stages/results and fixed agentic headings. Use roughly three meaningful stages/cards when appropriate, but do not distort a paper to satisfy that layout. Adapt headings/layout deliberately if the method needs it, considering other consumers of shared components.
- Keep the established white article background, shared `ThoughtHeader`, readable explanatory prose, responsive cards, source captions, and full-size figure links. Do not use em dashes anywhere under `robot-learning-notes` or in related diagram copy.

## Verification

Run the repository's required checks. Established commands are:

```sh
make lint
npm run check
npm run build
```

`make lint` runs formatting and ESLint fixers. **After it runs, inspect `git status` and `git diff` and include relevant formatter changes before committing.** Check the current `Makefile` and package scripts if these commands change.

Review desktop (about 1440px) and mobile (about 390px) renders:

- Correct title and readable typography, no horizontal overflow or overlapping content.
- Every original figure loads, preserves its aspect ratio, and has readable labels at full size.
- Index entry opens the correct note; the return link reaches its category.
- Existing paper links remain present. For agentic notes, the category stays last.
- Source and full-size links point to the intended paper version and assets.
- No browser runtime errors or em dashes introduced.

Use existing browser tooling or an isolated temporary QA runtime; do not add browser dependencies to the project just to take review captures. Temporary screenshots are useful for visual verification.

## PR and merge scope

- When a PR is requested or part of the explicitly authorized task, use **`gh pr create`** and create a normal ready-for-review PR, not a draft. Make the description explain the final note, source figures, relevant evidence qualifications, and completed validation.
- The user's established preference for these paper-note PRs is **original paper diagrams/graphs instead of committed PR screenshots**. They explicitly waived the repository's screenshot rule for this workflow. Do not commit UI screenshots unless requested; continue doing visual QA.
- If the user requests separate PRs, put one paper in each. Avoid dependencies or conflicting category edits where practical. Prefer minimal additions to existing shared components; verify how independent changes combine if adding common infrastructure.
- Attach each created PR to the chat with the available artifact tool. Include the PR link in the final response.
- Creating a PR does not authorize merging it. Merge only when the user explicitly requests it for the current work. If asked to merge after CI passes, wait for required checks on the actual head commit and handle failures before merging; do not force or bypass failing checks.
- Use squash merge and **delete the remote branch** when merging this repository. With `gh pr merge --match-head-commit`, supply the full head SHA, not an abbreviated SHA. Run from the intended repository, or use `--repo SuveenE/suveene.github.io` from outside a checkout to avoid unwanted local branch switching.
- Verify merged state and remote-branch deletion. Report CI or deployment as complete only when confirmed; a merged PR does not itself prove deployment finished.
