---
name: review-presentations
description: Review and correct one selected presentation against the latest saved revision of a brand kit. Use for an existing deck, especially this repo's offline HTML slides.
---

# Review one presentation

Ask “Which single presentation should I review? Please give its file path or attach it.” Skip this if already uniquely identified. If given a folder, wildcard or multiple decks, ask the user to select one before editing. Resolve the actual file and avoid edits through ambiguous links or shared hard links.

Read the [kit guide](../prepare-brand-kit/references/kit.md). Use the requested kit or the deck's brand-kit metadata. Ask which kit when neither identifies a unique saved kit. Compare the deck with the current saved revision even when revision numbers match. Never refresh the kit during a review.

- Inspect rendered slides, including the densest slide, against the kit. Check typography, palette, logo variants, margins, grids, picture usage, charts, footers, contrast and print output. Identify discrepancies by slide and rule. Respect review-only requests.
- Otherwise correct supported deviations in the selected file in place. Preserve facts, wording, order, notes, timing, reveals, links and navigation. Replace stale brand styles and assets without accumulating duplicate overrides. Preserve unrelated custom styling. Avoid rewriting an already compliant file solely to stamp metadata.
- For repo HTML follow the guide's embedding rules and the [offline slide browser checks](../offline-html-slides/SKILL.md#required-browser-tests) at both sizes. Work on a temporary copy outside the project, check it before replacement and confirm the original has not changed concurrently. Fix regressions before delivery. For other editable formats use native editing and verify rendered output. If the file cannot be safely edited, give slide-specific findings and request the editable original.
- Only the selected presentation may change. Never edit templates, shared stylesheets, other decks, the kit or source material. Do not leave backups, exports or report files in the project. If a necessary fix would affect another file, explain the limitation.

Report the selected path, kit revision, changes by slide or shared slide element, outstanding findings and verification results including any unavailable checks.
