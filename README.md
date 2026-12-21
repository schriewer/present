# Offline HTML Slides v2

Turn a brief and source material into **one self-contained HTML presentation** with GitHub Copilot or Codex in VS Code. Open the finished file in a browser to present, rehearse or print. It needs no server, package installation, CDN or network connection. AI-assisted authoring uses your configured account and may require internet access.

## Try the demo

[**Five minutes, one file**](demo.html) is a 16-slide tour of all 12 layouts. On GitHub, download the raw file and open it in a browser. If you already have the repository, double-click `demo.html`.

- Press **G**, enter **7** and press **Enter** to try Neutral, Swiss, Dark and Editorial. The demo’s theme switcher changes the look until you reload. The fifth setting, Brand, is for approved colors and fonts supplied during authoring.
- Press **P** to rehearse with speaker notes, a timer and a preview of the next step. Allow the popup if prompted.
- Press **O**, then **Page Down** to see the last overview page. Choose a slide or press **Esc** to return.

## Install in VS Code

Use **Git: Clone** in the Command Palette and enter `https://github.com/schriewer/present.git`, or download and extract the repository ZIP from GitHub. You need access to the private repository. Open the project folder in VS Code.

The skill is the entire [offline-html-slides folder](.agents/skills/offline-html-slides). When copying it, keep [SKILL.md](.agents/skills/offline-html-slides/SKILL.md), [template.html](.agents/skills/offline-html-slides/template.html) and [references/](.agents/skills/offline-html-slides/references) together. The destination paths below are relative to the project root where you want to create slides.

### GitHub Copilot Chat

1. [Sign in to GitHub Copilot](https://code.visualstudio.com/docs/setup/copilot) in VS Code using the account with Copilot access.
2. In Explorer, create `.github/skills/` in the target project if needed. Copy the entire `offline-html-slides` folder into it. Check that the instructions are at `.github/skills/offline-html-slides/SKILL.md`.
3. Start a new Copilot agent chat. Type `/`, select `offline-html-slides` and add your brief.

### OpenAI Codex extension

1. Install the [Codex IDE extension](https://developers.openai.com/codex/ide/) in VS Code, open its sidebar and sign in.
2. If you opened this repository, the skill is already in place. For another project, copy the folder to `.agents/skills/offline-html-slides/`.
3. Start a new Codex chat in the project. Type `$` and select `offline-html-slides`, or use `/skills` to find it. Add your brief after the skill name. See [Codex skill discovery](https://developers.openai.com/codex/skills/).

**Using both agents in VS Code’s built-in Chat?** The [VS Code Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) documents support for `.github/skills/` in both Copilot and the built-in Codex integration. One copy there is enough for that setup. The separate OpenAI extension uses the `.agents/skills/` path above.

If the skill is missing, check the selected agent, open the workspace root and start a fresh chat. Check that the folder name is not nested twice. As a fallback, attach the skill instructions, template and relevant guides and ask the agent to read them first.

## Example prompts

Use the prefix for your chat. Replace example filenames with your own sources or attach them to the conversation.

**Copilot · Create a decision brief**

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

**Either agent · Revise and verify** — select the skill first, then paste this request.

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
