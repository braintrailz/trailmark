# Trailmark

Drop a mark on the trail.

An Agent Skill for Claude, Codex, Grok, and Muse that saves an insight,
answer, decision, or cross-tool comparison to your running notebook in
`~/.trailz/`, no matter which AI tool you were talking to when it came up.

A [BrainTrailz](https://braintrailz.com) composition by [codemarc](https://github.com/codemarc).
Blaze finds, Trailmark saves.

Conversations are transient. Trails persist.

## The idea

Marc runs Claude (Code, Chat, Cowork, Desktop), ChatGPT (Ask, Codex, mobile,
browser), Cursor, Grok, Gemini, and Muse. Every one has its own memory
feature; none of them talk to each other. Trailmark sidesteps that by not
being a product feature at all. It's a plain text dot folder any tool with a
shell can append to.

## What it does

- **Marks on trigger:** "mark this", "drop a mark", "mark the trail", "drop
  me a mark", or `/trailmark` all do the same thing: append the answer under
  discussion to `~/.trailz/`. "Pin this" works as a fallback.
- **Picks the trail from context:** no context means
  `~/.trailz/trailmarks.md`. A named workspace (a Grok Build or Cursor
  project) uses its name. An "as" or "to" clause wins over both:
  `/trailmark as codemarc` goes to `~/.trailz/codemarc.md`, and "mark this
  to pos/waypoint" goes to `~/.trailz/pos/waypoint.md`
- **Defaults smart:** saves the most recent substantive answer if you don't
  give it your own note
- **Formats consistently:** timestamped, titled, sourced entries with a "Back
  to it" pointer, so the log stays scannable months later
- **Handles sandboxed environments honestly:** when running somewhere
  without direct access to your real home directory (like a cloud sandbox),
  it says so and asks where to save instead of silently doing nothing, or
  silently doing the wrong thing

## Install

**Claude.ai (web/desktop/mobile):**

1. Download [`trailmark.skill`](./trailmark.skill) from this repo (or grab it from Releases)
2. Drop it into a Claude chat and click **Save skill**, or add it via Settings, Capabilities, Skills

**Claude Code:**

```bash
git clone https://github.com/codemarc/trailmark.git
mkdir -p ~/.claude/skills
cp -r trailmark/trailmark ~/.claude/skills/trailmark
```

**Codex:**

```bash
git clone https://github.com/codemarc/trailmark.git
mkdir -p ~/.codex/skills
cp -r trailmark/trailmark ~/.codex/skills/trailmark
```

**Grok Build:**

```bash
git clone https://github.com/codemarc/trailmark.git
mkdir -p ~/.grok/skills
cp -r trailmark/trailmark ~/.grok/skills/trailmark
```

Grok also reads Claude Code skills with no extra setup. If
`~/.claude/skills/trailmark` is already installed, you can skip the copy.

**Muse Code:**

```bash
git clone https://github.com/codemarc/trailmark.git
mkdir -p ~/.config/muse/skills
cp -r trailmark/trailmark ~/.config/muse/skills/trailmark
# or: muse skills install ./trailmark --scope user
```

## Update

```bash
cd /path/to/trailmark
git pull
rm -rf ~/.claude/skills/trailmark
cp -r trailmark ~/.claude/skills/trailmark
```

Swap the target path for `~/.codex/skills`, `~/.grok/skills`, or
`~/.config/muse/skills` as needed.

## Usage

Say "mark this", "drop a mark", "mark the trail", "drop me a mark", or
`/trailmark` at any point in a conversation. If none of those come to mind,
"pin this" works too. Add a label if you like ("drop a mark: storage
decision"). The skill appends the current answer, or a note you supply, to
the chosen trail file with a timestamp, short title, source tool, and a
pointer back to the conversation.

| You say | File |
|:-|:-|
| "mark this" | `~/.trailz/trailmarks.md` |
| "mark this" inside a workspace named `trailmark` | `~/.trailz/trailmark.md` |
| `/trailmark as codemarc` | `~/.trailz/codemarc.md` |
| "mark this to pos/waypoint" | `~/.trailz/pos/waypoint.md` |

An old single-file `~/.trailz` is moved to `~/.trailz/trailmarks.md` on the
first mark.

## Coming from trailz

Trailmark grew out of [trailz-skill](https://github.com/codemarc/trailz-skill).
Both write to `~/.trailz`, and the old file becomes `trailmarks.md`, so
nothing already on the trail is lost.
If you keep both installed, the mark words go to Trailmark, and `/trailz` and
cairn go to trailz.

## How it's built

The reasoning behind the design is in
[`trailmark/references/braintrailz.md`](./trailmark/references/braintrailz.md):
why it's a dot folder instead of a database, why "mark" is the verb and "pin"
the fallback, and why the sandbox fallback never fails silently.

## License

MIT. See [LICENSE](./LICENSE).
