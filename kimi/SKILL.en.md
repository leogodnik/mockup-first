---
name: mockup-first
description: Use when a request changes how an interface looks or is arranged — a new screen, block, form, table, card, or chart; a different layout; a new screen state (empty, error, loading, limit exceeded); "make it look good", "redo the styling", "redesign this page". Do not use for one-off tweaks to a color, size, spacing, font, or copy, for fixing a broken layout, or when told "just do it, no mockup".
---

# Mockup first, code second

## Why

The gap between what a person pictured and what they got is cheaper to catch in a
mockup than in finished code. This skill inserts one stop: show a clickable mockup,
then wait for a yes before touching the real file.

## Where the line falls

A noticeable change gets a mockup. A one-off tweak goes straight to code.

- Several small tweaks that together change the layout count as one noticeable change.
- If you are unsure whether it is noticeable, treat it as noticeable. But do not build
  a mockup silently — ask in one line.

## Order of work

1. Say in one sentence what is changing. Ask a clarifying question only if the mockup
   would certainly be wrong without an answer. Otherwise take a sensible default and
   name it in the caption.
2. Take the styling from an existing project file: colors, fonts, radii, spacing,
   ready-made markup. Do not invent your own — the mockup should look like a
   continuation of the page.
3. Build the mockup in a temporary folder: the part being changed plus enough
   surroundings to show where it lives. Placeholder data, but plausible. Buttons press,
   tabs switch, empty and error states show if the task involves them. Never touch the
   real file.
4. Save the mockup as a single self-contained HTML file — styles and scripts inline, so
   it opens without a server. Open it in a browser: `open` on macOS, `xdg-open` on
   Linux, `start` on Windows. Give the file path and 3–4 plain sentences: what is
   visible, which decisions you made on the person's behalf, what you deliberately left
   for later. If the browser does not open, give the path so the person can open it —
   but do not drop the step.
5. Wait for an answer — end your turn here. Only what the person typed or picked counts.
   "Never Ask" mode does not cancel this stop: do not decide for the person, show the mockup
   and stop. A skipped or unanswered question is not a yes. Revisions go into the same file at the same path; the person only
   needs to refresh the tab. Never slip into code silently.
6. After a yes, carry the approved version over literally: layout, labels and states
   match the mockup. The only deviations are ones you were asked for.
7. The mockup file stays in the temporary folder: it never moves into the project or
   lands in git.

## Neighboring skills

- Not yet decided what to build — talk the idea through with the person first, then
  the mockup.
- UI design skills, if installed, apply while building the mockup, not instead of it.

## Excuses that do not work

| The thought | What is actually true |
|---|---|
| "It is obvious how this should look" | Obvious to you; it still needs agreeing. |
| "It is a small change" | The layout changes — then it is not small. |
| "I will just show it in finished code" | Then rework happens in the real file. |
| "I will do the mockup and the code at once" | Approval is their answer, not your guess. |
| "They are in a hurry" | A mockup takes two minutes; reworking code does not. |
