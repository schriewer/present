---
name: offline-html-slides
description: Create or revise a polished one-file HTML slide deck for offline presentation. Use for presentations requiring keyboard navigation, click-to-reveal steps, reusable layouts, or an approved company theme without npm, npx, or external runtime dependencies.
---

# Offline HTML slides · v2

Generate one working HTML file, not just an outline or a code snippet. Read [template.html](template.html) first and copy it to a new output file. Keep the original unchanged unless asked to update the template.

## Prepare before coding

Use [storytelling](references/storytelling.md) to turn the brief into an argument, map the sources to slides and budget speaking time. Follow its conversion guidance for supplied PowerPoint files. Keep the storyboard as working material unless requested. If the user asks for visual options, use the three-preview process in [themes](references/themes.md).

## Saved brand kits

When the brief specifies a saved brand kit, follow the [kit guide](../prepare-brand-kit/references/kit.md#using-a-saved-kit) before styling the output. If the guide is absent in a standalone installation, read the selected kit's BRAND.md and brand.css, embed approved assets and record the kit ID and revision. Ask which kit if the request is ambiguous. Preserve the neutral default for unbranded briefs.

## Workflow

1. Use the user's sources and instructions. Identify audience, speaking time, language and desired outcome. Infer reasonable defaults rather than block unnecessarily. Flag unsupported facts; do not invent examples that look real, numbers, references or branding.
2. Draft the sequence: hook, takeaway, evidence or example, and next step. Default to one main point per slide. Use a short assertion as each headline. If content is dense, split the slide rather than shrinking type.
3. Replace the sample sections inside `<main id="deck">`. Keep `<section class="slide">` and its heading. Update the title, document language, accessible labels and control text to match the deck language. Choose from the twelve [layouts](references/layouts.md), including the four template examples. For technical visuals or progressive code highlighting read [diagrams](references/diagrams.md). For custom diagrams, use semantic HTML or inline SVG with an accessible text equivalent.
4. Keep the presentation engine and styles intact unless the request requires a change. Select one of the five theme settings. Use the brand rule only with approved values. Use only supplied or approved assets and brand specifications. Do not fetch a logo, invent the corporate color, or claim brand compliance. The default theme is intentionally neutral. Embed approved images as inline SVG or data URIs; include no external fonts, CDNs, remote scripts, telemetry, or network requests. Plain source hyperlinks may be included and only open if explicitly clicked.
5. Animate only where timing supports the story. Add `data-reveal` to an item to reveal it on the next step. Preserve reduced-motion support. Keep the explicit controls and their keyboard equivalents. Treat any hidden material and embedded assets as part of the shared file, not private presenter notes.
6. Replace sample `data-seconds` with each slide’s planned duration in whole seconds. Set `data-notes` to short approved plain text or remove it. Escape attribute values. Remove stale examples, comments and notes. Localize the dialogs, title attributes, accessible names and JavaScript messages too.
7. Run the required browser tests below for every new or revised deck and every template change. Also check reduced motion, narrow width, print preview, unresolved sample text, console errors and outbound requests.

## Present and rehearse

Use the arrows, Page Up/Down, horizontal swipes or buttons to step. Home and End go to the boundaries. O opens the overview. Page Up/Down switch overview pages. G jumps by slide number. H shows tools. F toggles fullscreen. P opens a separate local window with notes, next step, elapsed time, pause and restart. Allow the popup and move it to the speaker display before sharing only the audience window. Printing includes every reveal and excludes controls and notes.

## Required browser tests

Open the final HTML file directly in a browser, preferably offline. Test both **1366×768** and **1280×720** at 100% zoom. Use the browser viewport dimensions in CSS pixels. Repeat the following checks at each size.

1. Navigate from the first slide to the last and back using the buttons, then repeat with the keyboard. Check every reveal in both directions, including transitions between slides. Verify the position indicator and disabled buttons at the first and last steps.
2. Open the overview, select a slide, verify the jump, then reopen and dismiss the overview. Check all entries and the close button.
3. At every step, all active slide content, revealed items and controls must fit fully within the viewport. The overview must also fit when open. Fail the test if anything is clipped or requires horizontal or vertical scrolling, including inside the dialog. Check visibility before interacting so automatic scrolling cannot mask a failure.
4. Inspect rendered screenshots for overlaps, contrast and readability. Follow [browser tests](references/browser-tests.md) for all additional checks. For every template change, also run the mandatory 15-slide long-title regression and a larger paginated deck at both sizes.

Fix any failure and rerun both sizes. Report the result for each size. If browser access is unavailable, mark the tests as unverified and describe any static checks. Only report a pass after both browser tests succeed.

## Install without a terminal

Open the repository root. Choose `$offline-html-slides` in Codex or `/offline-html-slides` in Claude Code or GitHub Copilot. When moving the workflow to another project, keep the complete skill folders in `.agents/skills/` and preserve the matching Claude Code links in `.claude/skills/`.

If this skill does not appear, open or attach the skill, template and relevant guides directly in chat. Select the model available to you and paste:

> Read SKILL.md and template.html. Create presentation.html for a 12-minute talk on [topic], for [audience], in [language]. Use [source material]. Include one example revealed on click. Do not change the template or install anything. Return the HTML file and report what you verified.

No package install is needed. The finished deck runs offline; the AI-assisted authoring step depends on your configured model and workplace policies.
