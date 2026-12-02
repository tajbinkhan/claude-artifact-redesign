# Changelog

## 1.5.0 (2026-12-02)

Fixes from a run that stopped three times to ask whether to fix the issues left after an approval.

- A review passes only when it lists no critical, high or medium issues. Before, the loop stopped
  at the first approval even with medium issues open.
- After a round that does not pass, Claude fixes the low issues too, looks for the same problem in
  the rest of the page, and tries each fix in a browser before the next review.
- The reviewer gets a definition for each severity. Losing typed input or sending something by
  accident is high.
- The limit is 8 rounds, up from 5. If round 8 does not pass, the page stays as that reviewer saw
  it and the open issues are listed.
- The final report no longer asks whether to fix the open issues or run another review.

## 1.4.0 (2026-12-02)

- UX comes before looks. Step 1 records each top task's flow and step count in the current app.
  A new F group in `references/ux-rules.md` requires no extra steps on a top task, an obvious
  next step, and flow over visual effects.
- The skill finds the project's UI library and theme file and asks the user once to confirm it.
  A new L group of rules makes the design use the library's components, the project's tokens and
  icons, and no home-made controls where the library has one.
- Before the full build, the skill shows 2 or 3 clickable variants with different UX approaches
  in one artifact, with step counts and trade-offs for each. It recommends one, explains the
  others, and waits for the user to choose.
- The skill also handles adding a new section to an existing page, not only redesigns.
- The reviewer does each top task first and counts the steps. It rates task completion first and
  visual quality near the end, checks library consistency, and cannot approve a design that adds
  unexplained steps to a top task.
- The delivery reports the chosen variant, the library used, and step counts before and after.

## 1.3.0 (2026-11-28)

- Added `references/ux-rules.md` with UX patterns by task, UX laws and response times, visual
  values, WCAG 2.2 AA checks, responsive and copy rules, and anti-patterns. Each rule has an ID.
- The builder reads the rules before designing, and the reviewer checks the page against them
  and cites the broken rule's ID in each issue.
- A broken accessibility rule or anti-pattern on a core workflow counts as at least high
  severity.
- The delivery lists any rule broken on purpose, with the reason.

## 1.2.0 (2026-11-26)

Fixes from the first end-to-end test run, which approved a redesign in 2 rounds.

- The reviewer serves the file on 127.0.0.1 instead of opening a file:// URL, which the Claude
  in Chrome extension rewrites into a broken address.
- The page file starts with `<meta charset="utf-8">`, so characters such as "·" and "৳" render
  when served locally.
- Medium and low issues still open at approval are listed in the delivery, not fixed without a
  review.
- The reviewer states which browser and widths it checked, and is told not to edit files.

## 1.1.0 (2026-11-26)

- The reviewer opens the local HTML file in a browser, with the artifact URL as a backup. Without
  a browser it reports "BROWSER CHECK NOT RUN" and cannot approve.
- From round 2 on, the reviewer gets the previous issue list and checks each issue on the page.
  It no longer gets Claude's summary of what changed.
- Skipped medium issues go to the next reviewer with the reason, so they are not raised every
  round.
- The text after the command now reaches the skill as its scope, and the command shows an
  argument hint.
- The fix and re-review loop runs without asking the user between rounds.
- Added a plugin version and this changelog.

## 1.0.0 (2026-11-24)

- First release as a personal skill and a Claude Code plugin marketplace.
