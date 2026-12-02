# claude-artifact-redesign

[![Support me on SupportKori](https://img.shields.io/badge/Support%20me%20on-SupportKori-FFDD00?style=flat-square)](https://www.supportkori.com/tajbinkhanevan)

A Claude Code skill (`/claude-artifact-redesign`) that redesigns a page, or adds a section to
one, as an interactive Claude Artifact. It designs for the users' tasks first, builds with your
project's own UI library, lets you pick from 2 or 3 variants, and has a fresh reviewer subagent
audit the chosen design each round until the reviewer returns `READY FOR USER VIEW`.

## Requirements

- Claude Code with the Artifact tool enabled (the Claude desktop app's Code tab or claude.ai/code).
- The skill stops if the Artifact tool is missing. It does not fall back to a local HTML file.

## Install

### As a plugin (recommended)

Run these in Claude Code:

```
/plugin marketplace add tajbinkhan/claude-artifact-redesign
/plugin install claude-artifact-redesign@claude-artifact-redesign
```

Updates arrive through `/plugin` like any other marketplace plugin.

### As a personal skill

Clone this repo into your personal skills folder.

macOS or Linux:

```bash
git clone https://github.com/tajbinkhan/claude-artifact-redesign ~/.claude/skills/claude-artifact-redesign
```

Windows (PowerShell):

```powershell
git clone https://github.com/tajbinkhan/claude-artifact-redesign "$HOME\.claude\skills\claude-artifact-redesign"
```

To share it with one project only, clone it into `<project>/.claude/skills/claude-artifact-redesign` instead.
Start a new Claude Code session afterwards so the skill gets picked up.

## Use

```
/claude-artifact-redesign <app, page or section to redesign or add>
```

Examples:
- `/claude-artifact-redesign the customer inbox and ticket detail pages`
- `/claude-artifact-redesign add a refund history section to the order detail page`

Installed as a plugin, the command carries the plugin name as a prefix:
`/claude-artifact-redesign:claude-artifact-redesign`.

The skill sets `disable-model-invocation: true`, so Claude runs it only when you type the command.
Every round starts a new reviewer subagent, and a run can take up to 8 rounds. Delete that line
from `SKILL.md` if you want Claude to start the skill on its own.

The skill asks you at most three things, all before the review loop: the scope (only when your
command doesn't say it), whether to use the UI library it found in your codebase (once, only when
it finds one), and which design variant to build. The loop then runs without asking you between
rounds. Claude Code can still ask you to approve individual tool calls, such as publishing the
artifact, depending on your permission settings.

The reviewer needs a browser tool (Claude in Chrome or the desktop app's built-in browser) to
approve the design. Without one, the skill stops after a retry and tells you why.

## What it does

1. Reads the app's docs and code, and walks the running app when it can, to find the users and
   their top tasks. It writes down each task's flow and step count in the current app, plus the
   UX problems, the visual problems and the features that must stay.
2. Looks for a UI library (shadcn/ui, MUI, Ant Design, Chakra UI, Mantine, HeroUI, Bootstrap,
   DaisyUI, Tailwind) and the theme file. If it finds one, it asks you once to confirm, and then
   builds with that library's components, your theme tokens and your icon set.
3. Designs against [`references/ux-rules.md`](references/ux-rules.md). Task flow rules come
   first: no extra steps on a top task, an obvious next step, and flow beats looks. Then come
   UI library rules, UX patterns chosen by task, UX laws and response times, visual values,
   WCAG 2.2 AA checks, responsive and copy rules, and anti-patterns to reject. Each rule has an
   ID.
4. Builds 2 or 3 clickable variants with different UX approaches in one artifact. For each one
   it gives the step counts, the trade-offs and who it suits. It recommends one, explains the
   others, and asks you which to build.
5. Builds the chosen variant as a working Artifact, with a demo-state switcher for the empty,
   loading and error states.
6. Starts a new `general-purpose` reviewer subagent each round. The reviewer serves the local
   HTML file on 127.0.0.1 and does each top task first, counting the steps. It then checks the
   rest of the page against the rules file and rates 11 areas, with task completion first and
   visual quality near the end. It ranks every issue by severity with the broken rule's ID and
   ends with `READY FOR USER VIEW` or `NOT READY`. Claude fixes the issues, tries the fixes in a
   browser, republishes and starts the next round without asking you.
7. Stops when a review has no critical, high or medium issues left, or after 8 rounds with the
   open issues listed. Claude never approves its own work. The final report includes step counts
   before and after, and any issues still open.

The reviewer starts its server with `python -m http.server`, so Python on the PATH helps. Without
it, the reviewer falls back to the artifact URL.

## License

MIT
