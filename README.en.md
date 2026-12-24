# mockup-first

**[Русская версия →](README.md)**

A skill for [Claude Code](https://claude.com/claude-code),
[Codex](https://developers.openai.com/codex) and
[Kimi Code](https://moonshotai.github.io/kimi-code/) that stops the agent before any noticeable interface
change and makes it show a clickable mockup first — and only touch the real file after
a yes.

## Why

The gap between what a person pictured and what they got is cheaper to catch in a mockup
than in finished code. Without this skill, "add a monthly spending chart to the page"
makes the agent edit the production file immediately, and the discussion happens over
code that is already written.

The skill inserts exactly one stop. Not a process, not a methodology — one stop.

## What it does

When a request changes how an interface looks or is arranged, the agent:

1. says in one sentence what is changing;
2. takes the styling from an existing project file instead of inventing its own;
3. builds a clickable HTML mockup in a temporary folder — placeholder but plausible
   data, working buttons and tabs, visible empty and error states;
4. shows you the mockup with a short note: what is visible, which decisions it made on
   your behalf, what it deliberately left for later;
5. waits for your answer — revisions go into the same mockup;
6. after approval, carries the mockup into code literally.

The mockup file stays in the temporary folder: it never moves into the project or lands
in git.

## Claude Code vs Codex vs Kimi Code

The line between noticeable and one-off, the order of work, and the excuses table are
identical. What differs is how the mockup reaches you:

| | Claude Code | Codex | Kimi Code |
|---|---|---|---|
| How the mockup is shown | Published as an Artifact, you get a link | Saved as an HTML file and opened in a browser | Same as Codex |
| How revisions work | Same address, the link stays | Same file, just refresh the tab | Same as Codex |
| Where the skill lives | `SKILL.md` at the root, English in `en/SKILL.md` | The `codex/` folder | The `kimi/` folder |

The Kimi version adds one rule: even in "Never Ask" mode the agent does not decide for
you — it shows the mockup and waits for your answer.

## When it fires and when it does not

| Fires | Does not fire |
|---|---|
| A new screen, block, form, table, card, chart | A one-off tweak to a color, size, spacing, font |
| A different layout | Editing copy, a label, a heading |
| A new state: empty, error, loading, limit exceeded | Fixing a broken layout — it must be restored, not re-chosen |
| "Make it look good", "redesign this page" | You said "just do it, no mockup" |

Several small tweaks that together change the layout count as one noticeable change. If
it is unclear whether a change is noticeable, it counts as noticeable — but the mockup
is not built silently: the agent asks in one line.

## Install

### Claude Code

The Russian version lives at the root, the English one in `en/`.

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

### Codex

Copy this line and send it to Codex:

```text
Download the codex folder from https://github.com/leogodnik/mockup-first into ~/.agents/skills/mockup-first, then replace SKILL.md there with SKILL.en.md
```

Or from a terminal:

```bash
git clone --depth 1 https://github.com/leogodnik/mockup-first.git /tmp/mockup-first
mkdir -p ~/.agents/skills
cp -R /tmp/mockup-first/codex ~/.agents/skills/mockup-first
cp ~/.agents/skills/mockup-first/SKILL.en.md ~/.agents/skills/mockup-first/SKILL.md
```

Skip the last line to keep the Russian version. For one project only, use
`.agents/skills/` inside that project instead of `~/.agents/skills/`.

Codex picks up new skills on its own. If `mockup-first` does not show up in `/skills`,
restart Codex.

### Kimi Code

Copy this line and send it to Kimi:

```text
Download the kimi folder from https://github.com/leogodnik/mockup-first into ~/.kimi-code/skills/mockup-first, then replace SKILL.md there with SKILL.en.md
```

Or from a terminal:

```bash
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/leogodnik/mockup-first.git "$tmp"
mkdir -p ~/.kimi-code/skills/mockup-first
cp "$tmp"/kimi/SKILL*.md ~/.kimi-code/skills/mockup-first/
cp ~/.kimi-code/skills/mockup-first/SKILL.en.md ~/.kimi-code/skills/mockup-first/SKILL.md
```

If you have `KIMI_CODE_HOME` set, use its value instead of `~/.kimi-code`. Running the same
commands again updates the skill.

Skip the last line to keep the Russian version. For one project only, use
`.kimi-code/skills/` inside that project instead of `~/.kimi-code/skills/`.

Open a new chat. The skill fires on its own; to call it by hand use `/skill:mockup-first`.

Kimi also reads `~/.agents/skills/`, where the Codex version goes. If you have both, they
share one name — make sure Kimi picked up the one from `.kimi-code`.

## Check it works

In a fresh Claude Code, Codex or Kimi Code session, in a project with some HTML file:

- "Add a monthly spending chart to the page" → you should get **a mockup** — a link in
  Claude Code, an open tab and a file path in Codex and Kimi — not a modified file.
- "Make the Add button green" → you should get **a direct code edit**, no mockup.

## Requirements

- **Claude Code** with skills support. Mockups are published through the Artifact tool;
  if it is unavailable, the skill saves the file and opens it in a browser.
- **Codex** with skills support (the `/skills` command). If the sandbox will not let it
  open a browser, Codex gives you the file path to open yourself.

- **Kimi Code** with skills support. If the browser does not open, Kimi gives you the file
  path.

## License

[MIT](LICENSE)

## Author

Built by the author of the Telegram channel
[@financialpostpunk](https://t.me/financialpostpunk) — on vibe-coding and vibe-boarding
for finance people: getting AI to build working tools instead of pretty excuses.

**[Subscribe to the channel →](https://t.me/financialpostpunk)**
