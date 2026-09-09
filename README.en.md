# mockup-first

**[Русская версия →](README.md)**

A [Claude Code](https://claude.com/claude-code) skill that stops the agent before any
noticeable interface change and makes it show a clickable mockup as a link first — and
only touch the real file after a yes.

## Why

The gap between what a person pictured and what they got is cheaper to catch in a mockup
than in finished code. Without this skill, "add a monthly spending chart to the page"
makes Claude edit the production file immediately, and the discussion happens over code
that is already written.

The skill inserts exactly one stop. Not a process, not a methodology — one stop.

## What it does

When a request changes how an interface looks or is arranged, Claude:

1. says in one sentence what is changing;
2. takes the styling from an existing project file instead of inventing its own;
3. builds a clickable HTML mockup in a temporary folder — placeholder but plausible
   data, working buttons and tabs, visible empty and error states;
4. publishes it as an Artifact and gives the link with a short note: what is visible,
   which decisions it made on your behalf, what it deliberately left for later;
5. waits for your answer — revisions republish to the same address, the link stays;
6. after approval, carries the mockup into code literally.

The mockup file stays in the temporary folder: it never moves into the project or lands
in git.

## When it fires and when it does not

| Fires | Does not fire |
|---|---|
| A new screen, block, form, table, card, chart | A one-off tweak to a color, size, spacing, font |
| A different layout | Editing copy, a label, a heading |
| A new state: empty, error, loading, limit exceeded | Fixing a broken layout — it must be restored, not re-chosen |
| "Make it look good", "redesign this page" | You said "just do it, no mockup" |

Several small tweaks that together change the layout count as one noticeable change. If
it is unclear whether a change is noticeable, it counts as noticeable — but the mockup
is not built silently: Claude asks in one line.

## Install

The skill is a single file. The Russian version lives at the root, the English one in
`en/`.

**Globally (all projects):**

```bash
git clone https://github.com/leogodnik/mockup-first.git ~/.claude/skills/mockup-first
cp ~/.claude/skills/mockup-first/en/SKILL.md ~/.claude/skills/mockup-first/SKILL.md
```

**In one project only:**

```bash
git clone https://github.com/leogodnik/mockup-first.git .claude/skills/mockup-first
cp .claude/skills/mockup-first/en/SKILL.md .claude/skills/mockup-first/SKILL.md
```

Skip the second line to keep the Russian version. Install one of the two, not both —
they share the name `mockup-first`.

Restart Claude Code and the skill shows up in the available list.

## Check it works

In a fresh session, in a project with some HTML file:

- "Add a monthly spending chart to the page" → you should get **a link to a mockup**,
  not a modified file.
- "Make the Add button green" → you should get **a direct code edit**, no mockup.

## About the other skills it mentions

The "Neighboring skills" section references `course-handout`,
`superpowers:brainstorming`, `frontend-design` and `make-interfaces-feel-better`. Those
are the author's personal and third-party skills; you may not have them. The skill works
without them — the references exist only so it stays out of their lane when they are
installed. Feel free to delete that section or swap in your own skill names.

## Requirements

Claude Code with skills support. Mockups are published through the Artifact tool; if it
is unavailable, the skill saves the file and opens it in a browser.

## License

[MIT](LICENSE)

## Author

Built by the author of the Telegram channel
[@financialpostpunk](https://t.me/financialpostpunk) — on vibe-coding and vibe-boarding
for finance people: getting AI to build working tools instead of pretty excuses.

**[Subscribe to the channel →](https://t.me/financialpostpunk)**
