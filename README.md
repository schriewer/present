# Offline HTML Slides v2

Turn a brief and source material into **one self-contained HTML presentation** with Codex, Claude Code or GitHub Copilot. Open the finished file in a browser to present, rehearse or print. It needs no server, package installation, CDN or network connection. AI-assisted authoring uses your configured account and may require internet access.

## Try the demo

Open [Inside an offline slide deck](architecture.html) for a four-minute architecture walkthrough. Press **→** to trace how the agent creates the file, how the browser handles reveals and how the presenter window stays in sync. Press **←** to undo one step.

For a five-minute developer walkthrough, open [From repository to offline slides](repo-tour.html). Slide 3 diagrams the architecture, slide 4 demonstrates the reveal code, and slides 5–6 show how to use the skill in another repository.

[**Five minutes, one file**](demo.html) is a 16-slide tour of all 12 layouts. On GitHub, download the raw file and open it in a browser. If you already have the repository, double-click `demo.html`.

- Press **G**, enter **7** and press **Enter** to try Neutral, Swiss, Dark and Editorial. The demo’s theme switcher changes the look until you reload. The fifth setting, Brand, is for approved colors and fonts supplied during authoring.
- Press **P** to rehearse with speaker notes, a timer and a preview of the next step. Allow the popup if prompted.
- Press **O**, then **Page Down** to see the last overview page. Choose a slide or press **Esc** to return.

## Get started with any agent

Clone the repository with Git so the relative symbolic links survive checkout. You need access to the private repository. In VS Code you can use **Git: Clone** or run these commands in a terminal.

```sh
git clone https://github.com/schriewer/present.git
cd present
```

Open the repository root in your preferred agent and sign in. Try the command in the last column to start a brand kit. The agent will ask for the name and source material.

| Agent | Where to find the skills | First command |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | Type `$` in the IDE extension or use `/skills` in the CLI | `$prepare-brand-kit` |
| [Claude Code](https://code.claude.com/docs/en/skills) | Start `claude` in the repository and check `/skills` | `/prepare-brand-kit` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | Open an agent chat in VS Code and type `/` | `/prepare-brand-kit` |

### One shared set of skills

Edit only [`.agents/skills/`](.agents/skills/). Codex and GitHub Copilot support this directory directly. Each entry under [`.claude/skills/`](.claude/skills/) is a relative symbolic link to the corresponding skill. All three use the same instructions, templates, references and project brand kits. No separate `.github/skills/` copy is needed.

- **Reuse in another repository.** Copy the five complete skill folders under `.agents/skills/` and the matching links under `.claude/skills/`, preserving the relative paths. Merge with any existing skills. Keep the sibling folders together because the skills share guides.
- **Add a skill.** Create `.agents/skills/<name>/SKILL.md` and add a matching link. For example, from the project root run `ln -s ../../.agents/skills/my-skill .claude/skills/my-skill`. Include both in Git.
- **Troubleshoot discovery.** Open a fresh session at the project root. Check that `.claude/skills/prepare-brand-kit/SKILL.md` opens the same file as `.agents/skills/prepare-brand-kit/SKILL.md`. ZIP extraction and some Windows Git configurations can turn links into plain text files. If that happens, use a Git checkout with symbolic link support enabled. On Windows, enable Developer Mode if permitted and clone with `git clone -c core.symlinks=true https://github.com/schriewer/present.git`.

## Work with brand kits

The examples use `$` for Codex. Replace the leading `$` with `/` for Claude Code or GitHub Copilot. The brand kit, poster and review skills prompt for missing inputs.

| Example request | Result |
| --- | --- |
| `$prepare-brand-kit Create North Europe from guidelines/ and the attached Confluence link.` | Creates a reusable kit under `brand-kits/north-europe/`. Websites, HTML files, uploads and local folders can be combined. Private pages require access or an export. |
| `$update-brand-kit Check north-europe.` | Revisits recorded sources and reports changes or inaccessible material. Only that kit can change. |
| `$offline-html-slides Use north-europe and brief.md to create launch.html for a 10-minute talk.` | Embeds the saved brand in a new offline deck. |
| `$review-presentations Check launch.html against north-europe.` | Fixes branding in that file in place. Add “review only” for findings without edits. |
| `$prepare-poster Use north-europe and brief.md for an A2 landscape launch poster.` | Creates a single-page poster. The default is printable offline HTML in A3 portrait. |

“Latest” means the current saved kit. Run `$update-brand-kit` first to check for changes upstream. Keep [kit files and source records](.agents/skills/prepare-brand-kit/references/kit.md) in a workspace suitable for company material. Check what Git will include before sharing.

## Example prompts

Use the prefix for your chat. Replace example filenames with your own sources or attach them to the conversation.

**Claude Code or Copilot · Create a decision brief**

```text
/offline-html-slides Create pilot.html for a 10-minute steering committee
meeting. Use pilot-notes.md as the only source. Lead with the decision
we need, compare the options in a matrix and reveal the risks one at a
time. Flag missing evidence. Reserve two minutes for questions.
```

**Codex · Explain an architecture**

```text
$offline-html-slides Turn architecture.md into a 12-minute German talk
for new engineers. Save it as architecture.html. Use the Dark theme,
an inline SVG diagram with labeled arrows and a code walkthrough.
Localize all controls. Include shareable speaker notes and slide timings.
```

**Any agent · Revise and verify** — select the skill first, then paste this request.

```text
Revise pilot.html and save the result as pilot-v2.html. Keep the original
and the skill template unchanged. Split dense slides, check the timing
and embed all assets. Open the file offline at 1366×768 and 1280×720.
Test every reveal in both directions and every overview entry. Report
the result for each size and identify anything you could not verify.
```

## All 12 layouts

Use **G** and the slide number to inspect a layout in the [demo](demo.html).

| Layout | When to use it | Demo slide |
| --- | --- | ---: |
| Title | Introduce the talk and its promise | 1 |
| Executive summary | Put the recommendation and key points up front | 2 |
| Progressive reveal | Ask a question before showing each answer | 3 |
| Section divider | Signal a change of topic | 4 |
| Comparison | Contrast two options side by side | 5 |
| Data visualization | Show labeled values against a shared scale | 6 |
| Key statement | Give one takeaway the whole slide | 8 |
| Architecture | Show systems and their relationships with inline SVG | 9 |
| Process | Explain an ordered sequence of actions | 11 |
| Timeline | Place milestones in time | 12 |
| Decision matrix | Evaluate alternatives against shared criteria | 14 |
| Closing | End with a specific action | 16 |

The [layout guide](.agents/skills/offline-html-slides/references/layouts.md) includes reusable markup. For more examples, see [storytelling](.agents/skills/offline-html-slides/references/storytelling.md), [themes](.agents/skills/offline-html-slides/references/themes.md) and [diagrams and code highlighting](.agents/skills/offline-html-slides/references/diagrams.md).

## Keyboard shortcuts

Use these keys in the audience window. On a touchscreen, swipe left to advance or right to go back.

| Key | Action |
| --- | --- |
| **→**, **Page Down**, **Space** | Reveal the next item or advance one slide |
| **←**, **Page Up** | Hide the last reveal or return to the previous slide |
| **Home** / **End** | Go to the first step / final step |
| **O** | Open the slide overview |
| **Page Up** / **Page Down** in the overview | Move between overview pages |
| **G**, number, **Enter** | Jump to a slide by number |
| **H** | Open tools and keyboard help |
| **F** | Toggle fullscreen |
| **P** | Open or focus the presenter window |
| **Esc** | Dismiss a dialog or leave browser fullscreen |

When a button has focus, **Space** activates it. Use the arrow keys to keep stepping through the deck. The presenter window also accepts **←** and **→** and has controls to pause, resume or restart the timer.

## Verify and share

The [browser checklist](.agents/skills/offline-html-slides/references/browser-tests.md) requires both **1366×768** and **1280×720** at 100% zoom. All controls, reveals and overview pages must fit without scrolling. If the agent cannot open a browser, treat the results as unverified and run the checks manually before presenting.

Share only the audience window during a talk. **Anyone with the HTML file can read its speaker notes.** Remove sensitive material before sending it. For a handout, use the browser’s Print or Save as PDF command. The print layout shows every reveal and omits the presenter notes and controls.
