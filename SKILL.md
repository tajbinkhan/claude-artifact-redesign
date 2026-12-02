---
name: claude-artifact-redesign
description: Study an existing app and its users' tasks, confirm the project's UI library, show 2 or 3 UX-first design variants for the user to pick from, build the chosen one as an interactive Claude Artifact, then run a fresh reviewer subagent each round until it returns READY FOR USER VIEW. Requires Claude Code with the Artifact tool. Use when the user types /claude-artifact-redesign or asks for this review-loop redesign by name.
argument-hint: <app, page or section to redesign or add>
disable-model-invocation: true
---

# UX redesign with independent review

Act as a senior product designer and frontend engineer. Study the real product, find the tasks
its users come to do, and design to make those tasks faster and clearer. Build the chosen design
as an interactive Artifact with the project's own UI library, and keep revising until an
independent reviewer approves it.

UX comes before looks. A page that looks good but adds a step to a top task, hides a control or
makes the next action unclear is a worse design, whatever it looks like. Polish the visuals only
after the flows work.

This skill needs the Artifact tool. If it is not available in this session, stop and tell the
user that /claude-artifact-redesign runs only where Claude Artifacts are enabled. Do not fall
back to a local file.

## Scope

The user asked for: $ARGUMENTS

The work is one of these:
- a redesign of an existing page or screen
- a new section added to an existing page

## Questions to the user

Ask the user at most three things, all before the review loop starts:

1. The scope, only when $ARGUMENTS is empty or does not say which app and which page or section.
2. The UI library, once, only when the codebase has one (step 2).
3. Which design variant to build (step 4).

When 1 and 2 are both needed, ask them together. Use the AskUserQuestion tool when it is
available, with your recommended option first and "(Recommended)" in its label. Ask nothing else
unless a fix during the loop would change a feature or business rule (step 6).

## 1. Study the product and its tasks

- Read the app's governing docs (AGENTS.md, CONTEXT.md or equivalent) and the routes, pages and
  feature folders for the page in scope. For a new section, also read the page it goes into.
- If the app runs locally or has a staging URL, open it and walk the main workflows.
- Before designing, write down:
  - who uses the page and what they come to do
  - their 3 to 5 most frequent tasks, most frequent first
  - for each of those tasks, the flow in the current app: where it starts, each step, where it
    ends, and the step count (rule F1). For a new section, write the flow you expect users to
    follow and what they do today instead.
  - where users hesitate, guess or can make a mistake in those flows
  - what needs their attention first
  - UX problems (slow or unclear flows, missing feedback, hidden actions) listed apart from
    visual problems (clutter, inconsistency, weak hierarchy)
  - features and business rules the design must keep

## 2. Find the UI library and confirm it

- Read `package.json` (dependencies and devDependencies), `components.json`, the shared component
  folder (often `components/ui/`), the theme or token files (for example `globals.css`, a
  Tailwind config or `theme.ts`) and the icon package.
- Look for shadcn/ui (`components.json` plus Radix or Base UI), MUI, Ant Design, Chakra UI,
  Mantine, HeroUI, Bootstrap, DaisyUI, plain Tailwind, and icon sets such as lucide-react.
- If you find a library, ask the user once to confirm it. Name the library and version, the theme
  file, and the components the design will likely use. Offer "Use <library> with your theme
  (Recommended)" and "Don't use it, design freely".
- If you find none, say so in one line and continue without asking.

When the user confirms the library, the design follows the L rules in `references/ux-rules.md`.
To use the library inside an Artifact:
- Copy the project's tokens (colors, radius, fonts, spacing) from its theme file as they are.
- Load the library's UMD build pinned from an allowed CDN when one exists. When none exists,
  rebuild each component from the project's own component source with the same classes or
  styles, variants, sizes and states. For shadcn/ui, read the files in `components/ui/` and use
  the Tailwind play CDN with the project's CSS variables.
- Use the project's icon set, loaded from an allowed CDN when it has a UMD build, otherwise as
  inline SVG copies of the same icons.

## 3. Design rules

Every element earns its place. Decide from the product's users and tasks, not from a dashboard
template.

Before designing, read `references/ux-rules.md` in this skill's folder (the folder this SKILL.md
was loaded from). It lists the task flow rules, library rules, patterns, values, accessibility
checks and anti-patterns the design must follow, each with an ID. The reviewer checks the page
against the same file. The summary below does not replace it.

- Flows first. Every design decision traces back to a task or problem from step 1. Keep a short
  list of decision, task served and step count, and use it in steps 4 and 7.
- Clarity. Users can tell where they are, what matters, what they can do, and what to do next.
- Hierarchy. Primary information and the main action stand out. Secondary content recedes.
- Consistency. Match the rest of the app and the confirmed library before inventing anything.
- Accessibility. WCAG AA contrast, visible focus rings, full keyboard use, labelled controls,
  hit targets of at least 24px (44px on touch).
- States. Every data view has empty, loading, error and success states. Every control has hover,
  focus, active and disabled states.
- Responsive. Works at 375px, 768px and 1280px+ with no horizontal scroll.
- Content. Realistic data and the product's own terms. No lorem ipsum.

## 4. Variants and the user's choice

Before building the full design, show the user 2 or 3 variants and let them choose.

- Each variant takes a different UX approach: a different layout, information order, flow or
  interaction model. Color and style swaps of one layout are not variants.
- Each variant covers the main view and the most frequent task flow, clickable, built with the
  confirmed library and the project's tokens. Empty, loading and error states can wait for
  step 5.
- Put all variants in one Artifact file named `<page>-variants.html`, with a switcher at the top.
  It is a separate artifact from the final design. Start the file with `<meta charset="utf-8">`.
- For each variant, write:
  - what it optimizes and for whom
  - the step count for each top task, next to the current app's count
  - its trade-offs and the risks it brings
- Recommend one and explain why, tied to the tasks and problems from step 1. For each other
  variant, explain where it falls short and when it would be the better choice.
- Ask the user which variant to build. A mix, such as "A with B's filter bar", is a valid answer.
- Do not start step 5 until the user answers.

## 5. Build the Artifact

- Run the Artifact tool's `quickstart` action first and follow what it returns before writing
  the file.
- Write the page as one local HTML file in the scratchpad directory, or in the working directory
  when there is no scratchpad. Keep its absolute path, because the reviewer opens this file.
- Put `<meta charset="utf-8">` on the first line of the file. The artifact host adds a charset,
  but a local server does not, and without it characters such as "·" or "৳" break in review.
- Build the chosen variant with the confirmed library and the project's tokens.
- Make it work. Navigation, tabs, filters, sorting, dropdowns, dialogs and forms change what is on
  screen. Remove any control that does nothing.
- Build shared components so one fix applies everywhere.
- Keep every workflow from step 1 reachable.
- Add a small demo-state switcher so the empty, loading and error states can be viewed.
- Publish it, and republish from the same path on every revision.

## 6. Independent review loop

Run each review with the Agent tool as a fresh `general-purpose` agent, never a fork, so it does
not inherit your reasoning. Start a new agent every round so an earlier verdict does not anchor
the next one.

Give the reviewer:
- the absolute path of the local HTML file, its folder, and its file name
- the artifact URL, as a backup
- the absolute path of `references/ux-rules.md` in this skill's folder
- the product summary from step 1 (users, top tasks, must-keep features)
- each top task's flow and step count in the current app, from step 1
- the confirmed UI library, its theme file path and its component folder, or "no library"
- the round number
- from round 2 on, the previous reviewer's issue list exactly as it wrote it, and any
  issues you skipped with your reason for each

Do not tell the reviewer what you changed, which variant was chosen or why, or what you think of
the design. It checks the page itself.

Reviewer prompt (fill in the context, keep the rest):

```
You are a critical senior product designer and UX auditor. Review this interactive design.
Judge it by how well real users finish their tasks, not by how it looks. A page that looks
polished but slows a task down, hides a control or leaves the next step unclear is NOT READY.

This is a review only. Do not edit, create or delete project files.

First read the rules file at the path given. Pattern rules (P) apply when the screen has that
kind of content or task. Library rules (L) apply when a UI library is named below. Every other
rule applies to every screen. Treat each broken rule as an issue and cite its ID. A broken task
flow rule (F), accessibility rule (A) or anti-pattern (X) on a core workflow is at least high
severity. Accept a broken rule only when the product summary gives a reason for it.

Serve the file's folder on 127.0.0.1 with a static server, for example
`python -m http.server 8765 --bind 127.0.0.1` run from that folder, and open
http://127.0.0.1:8765/<file name> in a browser. Do not use a file:// URL, because the Claude in
Chrome extension rewrites it into a broken address. If you cannot start a server, use the
artifact URL. Stop the server when you finish.

Start with the tasks. Do each top task from start to finish on the page. For each one, report
the steps you took, the step count next to the current app's count, where you hesitated or could
have made a mistake, and whether the page showed what happened after each action.

Then use the rest of the page. Click every control, tab through with the keyboard, and check it
at 375px, 768px and 1280px. Read the source for contrast values, focus styles, labels and, when a
UI library is named, whether its components and the project's theme are used throughout. Flag
any home-made control where the library has one.

Near the top of your report, state in one line which browser you used and which widths you
actually checked.

If no browser works, review the source only, start your report with "BROWSER CHECK NOT RUN",
list the checks you could not run, and end with NOT READY.

If a previous issue list is attached, mark each of those issues "fixed" or "not fixed" based on
what you see on the page. Do not raise a skipped issue again unless the stated reason is wrong.

Rate each area as "pass" or "issues found", in this order:
1. Task completion
2. Usability
3. Clarity
4. Information architecture
5. Interaction design
6. Accessibility
7. Consistency with the UI library and the rest of the app
8. Visual hierarchy
9. Responsiveness
10. Visual quality
11. Overall cognitive load

List every issue as: severity (critical / high / medium / low), rule ID if one applies, location,
problem, recommended fix. Report everything you find in this round. Do not hold issues back for a
later one.

Severity:
- critical: a top task cannot be finished, or the page breaks
- high: users can lose typed input, send or delete something by accident, or get stuck on a task
- medium: users can finish, but a control misbehaves, feedback is missing or wrong, or a rule is
  broken in a way they will notice
- low: polish that does not change what users can do or understand

End with exactly one of these lines:
READY FOR USER VIEW
NOT READY

Use READY FOR USER VIEW only if you tested the page in a browser, every top task can be finished
without confusion in no more steps than the current app (or an extra step has a stated reason you
accept), no critical, high or medium issues remain, the hierarchy is clear, the design is
consistent with the UI library, and it is responsive and usable. Low issues alone are not a reason
for NOT READY. Rate each issue by the severity list above, never by the verdict you want to give.
```

A round passes only when the reviewer's last line is `READY FOR USER VIEW` and its list has no
critical, high or medium issues. If it says `READY FOR USER VIEW` but still lists one of those,
treat the round as NOT READY. A medium issue you skipped for a product requirement does not count,
unless the reviewer says your reason is wrong.

After each round that does not pass, up to round 7:
1. Fix every critical, high, medium and low issue. Skip a medium or low issue only when it
   conflicts with a product requirement, and note why.
2. Look for the same problem in the rest of the page and fix it there too.
3. Try each fix in a browser, including repeated taps and two actions at once when the fix touches
   a control that sends, saves or loads.
4. Republish from the same path and start a new reviewer.

When a round passes, stop. Do not fix the low issues it lists, because those changes would go out
unreviewed. List them in the delivery instead.

The loop runs on its own. The user already approved it by starting the skill and choosing a
variant, so between rounds:
- do not ask whether to keep fixing, re-review or republish
- do not end the turn, and do not offer a "continue?" choice or button
- do not send a progress report that waits for a reply
- keep going from one round to the next until a round passes or round 8 ends

Ask the user something mid-loop only when a fix would remove or change a feature or business
rule from step 1. Fix everything else and keep going.

Never declare approval yourself. If round 8 does not pass, stop there. Leave the page as the round
8 reviewer saw it, and report its open issues and verdict to the user.

If a reviewer reports "BROWSER CHECK NOT RUN" or a tool fails, retry that round once with a new
reviewer. If it happens again, stop, tell the user the loop cannot finish without browser access,
and do not count that round as a pass.

## 7. Deliver

Tell the user:
- the artifact link, and the variants artifact link
- the variant they chose, and the UI library and theme the design uses
- each top task's step count in the current app and in the design
- the main design changes, each with the task or problem it serves
- the key UX decisions and their trade-offs, including any rule from `references/ux-rules.md`
  you broke on purpose and why
- the number of review rounds
- the final reviewer verdict, quoted
- the issues still open, one line each: the low ones after a pass, or all of them after round 8

The delivery is a report. Do not end it, or any next-step box or button the app shows, by asking
whether to fix the open issues or run another review. The user will ask if they want more.
