---
name: trailmark
description: Drop a mark on the trail. Saves an insight, answer, decision or cross-tool comparison to the running personal log in the ~/.trailz/ folder (default trailmarks.md, or a named trail like codemarc.md or pos/waypoint.md), so notes captured in Claude, ChatGPT, Codex, Cursor, Grok, Gemini or Muse all land in plain-text files for BrainTrailz. Trigger on "mark this", "drop a mark", "mark the trail", "drop me a mark", "/trailmark", optionally with "as <name>" or "to <path>", or as a fallback "pin this" or "pin that".
---

# Trailmark (part of BrainTrailz)

Marc (codeMarc) runs multiple AI tools side by side: Claude (Code, Chat, Cowork,
Desktop), ChatGPT (Ask, Codex, mobile, browser), Cursor, Grok, Gemini, and
Muse. He wants one durable, tool-agnostic notebook that any of them can write
to: plain text files in the `~/.trailz/` folder in his home directory.
Trailmark is how any of them drops a mark on that trail. It does not require
any particular AI product, just a shell and a filesystem, which is why the
target is a dot folder rather than anything product-specific.

Marking is saving. Finding is Blaze's job, not this skill's: Blaze finds,
Trailmark saves.

Conversations are transient. Trails persist.

## When this triggers

The verb is "mark". All of these are the same save action:

- "mark this"
- "drop a mark"
- "mark the trail"
- "drop me a mark"
- `/trailmark`

Fallback: "pin this" or "pin that" also triggers it, for when the mark words
don't come to mind.

The user may give a short label or note along with the trigger
(e.g. "drop a mark: storage decision"). If no label is given, derive a short
one from the content being saved.

## What to save

Default to the most recent substantive answer, decision or comparison in the
conversation (e.g. a cross-tool breakdown of how a feature works). If the
user's trigger message includes its own text (a note, a snippet, a
conclusion), save that instead of re-deriving something from earlier context.
Don't pad the entry with commentary. Save the actual content, trimmed to what
is worth keeping, not a re-summary of the whole conversation.

Always include a pointer back to the source conversation (tool, chat or
channel name, date and time) so the full context can be found again.

## Where it goes

`~/.trailz/` is a folder. The trail file inside it is chosen by context, first
match wins:

1. **Explicit name:** an "as" clause names the trail, and "to" or "in" names a
   path. `/trailmark as codemarc` writes `~/.trailz/codemarc.md`. "Mark this
   to pos/waypoint" writes `~/.trailz/pos/waypoint.md`.
2. **Obvious context:** if the session sits in a named workspace or project
   (a Grok Build workspace, a Cursor project, a repo folder), use its folder
   name, e.g. `trailmark.md`. Skip this for the home directory or any folder
   whose name says nothing.
3. **Default:** `~/.trailz/trailmarks.md`.

Rules for names: add `.md` if missing, create subfolders as needed
(`mkdir -p`), turn spaces into hyphens, and refuse absolute paths or `..` so a
mark can never land outside `~/.trailz/`. Say which file was used in the
one-line confirmation.

If `~/.trailz` is still a single file from the old layout, move it to
`~/.trailz/trailmarks.md` first (rename to a temp name, make the folder, move
it in) and tell the user once.

## Entry format

Each entry is appended to the chosen trail file as:

```
## YYYY-MM-DD HH:MM TZ - <short title>
Source: <tool/context, e.g. "Claude (Cowork)", "Claude Code", "Codex">
Back to it: <where the full conversation lives>

<the saved content, in plain prose/markdown, no em dashes>

---
```

Use the user's local timezone if known (America/New_York unless told
otherwise). Keep the title short (a few words). It is a scan-friendly label,
not a headline.

If the trail file doesn't exist yet, create it and put a one-line header
before the first entry:

```
# Trailz: <trail name, e.g. trailmarks, codemarc, pos/waypoint>
```

## How to write it

**If you have direct local shell/filesystem access** (e.g. running as Claude
Code on the user's machine, or any agent with a real shell against the user's
actual home directory): write the entry to a temp file first, then append
that temp file's contents to the trail file (avoids quoting and escaping
problems with heredocs full of markdown or code). Confirm back to the user in
one line with the file path and the new total entry count. No need to print
the whole file.

**If you are running in a cloud sandbox without direct access to the real
`~/` on the user's machine** (e.g. a cloud container that reaches the user's
computer only through a device bridge that cannot mount the home directory
root itself): you cannot write straight to `~/.trailz/`. Handle it like this:

1. Check whether a device bridge to the user's computer is available and
   whether a folder is already connected.
2. If nothing is connected, ask the user once (not every time) how they'd
   like this handled going forward. Offer to connect a specific folder (a
   dotfiles folder, Documents, or similar; home directory roots typically
   can't be granted directly) that either contains `.trailz/` or that you'll
   write the trail file into, and remember their choice for future marks this
   session.
3. If a suitable connected location exists, append the formatted entry there
   the same way as the local case (temp file, then append).
4. If no device connection is available at all, produce the formatted entry
   as a small file and deliver it to the user directly so they can drop it
   into the right trail file themselves, and say plainly that the automatic
   append didn't happen because there's no path to their local home directory
   from this session.

Never skip a mark silently. Always tell the user in one short line whether
the entry landed in `~/.trailz/`, landed somewhere else, or needs to be placed
by hand, so the notebook doesn't quietly drift out of sync.

## Notes

- Plain text and markdown by design, not a Claude-specific format. Other
  tools (ChatGPT, Codex, Cursor, Grok, Gemini, Muse) can append to the same
  files if the user sets them up to, which is the whole point of putting it in
  a dot folder instead of a product's own memory feature.
- Don't ask for confirmation before marking unless what to save is genuinely
  ambiguous. Marking is meant to be a fast, low-friction capture.
- Never use em dashes or double hyphens in entries.
- Trailmark grew out of the trailz skill (codemarc/trailz-skill). Both write
  to `~/.trailz`. If both are installed, the mark words go to
  Trailmark, and `/trailz` and cairn go to trailz.
