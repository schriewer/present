---
name: prepare-poster
description: Create a branded single-page print or digital poster using a named saved brand kit, supplied copy and permitted imagery.
---

# Prepare a poster

Read the [kit guide](../prepare-brand-kit/references/kit.md). Ask together for missing essentials — which brand kit, what message or source material, who will see it, and where it will be displayed. Invite dimensions, orientation, language, required images, dates, contact details and desired action. Use supplied answers. If size and output format are unspecified, default to A3 portrait (297 × 420 mm) in a single offline HTML file. State assumptions.

1. Load the selected kit as described in the guide. Apply poster-specific rules first. Adapt the brand's hierarchy, grid and imagery to the page. Omit slide navigation, counters and presentation controls. Flag missing mandatory details without fabricating event information or approvals.
2. Compose a readable headline, a clear visual focal point, essential details and an action when applicable. Use approved artwork at sufficient resolution for the target size. Respect crop restrictions and logo clear space. If no suitable imagery is available, use typography and brand color where permitted.
3. Save to the requested destination or a unique `posters/<topic>.html` in the project. Keep the kit and existing work intact. For HTML follow the guide's embedding rules, use a single semantic main element with class `poster`, and scale the screen preview proportionally. For print set explicit CSS @page size and zero page margin, matching physical page dimensions and safe internal margins. Retain print colors and keep essential text legible without background graphics. For digital signage use the target pixel dimensions. Supply the requested export when supported.
4. Render at target size. Inspect text fit, hierarchy, contrast, asset loading, logo placement and offline behavior. For print inspect print preview or a temporary PDF at 100% scale for one page, correct dimensions, no browser headers, clipping or blank pages. Check any supplied links or QR destinations against the brief. Fix issues and repeat.

Return the poster path, kit revision, dimensions, any print instructions and verification limits. Do not claim professional prepress readiness without checking the printer's specifications.
