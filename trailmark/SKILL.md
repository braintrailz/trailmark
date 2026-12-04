---
name: trailmark
description: Drop a mark on the trail. Saves an insight, answer, decision or cross-tool comparison to the running personal log at ~/.trailz, so notes captured in Claude, ChatGPT, Codex, Cursor, Grok, Gemini or Muse all land in one plain-text file for BrainTrailz. Trigger on "mark this", "drop a mark", "mark the trail", "drop me a mark", "/trailmark", or as a fallback "pin this" or "pin that".
---

# Trailmark (part of BrainTrailz)

Marc (codeMarc) runs multiple AI tools side by side: Claude (Code, Chat, Cowork,
Desktop), ChatGPT (Ask, Codex, mobile, browser), Cursor, Grok, Gemini, and
Muse. He wants one durable, tool-agnostic notebook that any of them can write
to: a plain text file at `~/.trailz` in his home directory. Trailmark is how
any of them drops a mark on that trail. It does not require any particular AI
product, just a shell and a filesystem, which is why the target is a dotfile
rather than anything product-specific.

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

## Entry format

Each entry is appended to `~/.trailz` as:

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

If `~/.trailz` doesn't exist yet, create it and put a one-line header before
the first entry:

```
# Trailz: codeMarc's running cross-tool notebook
```

## How to write it

**If you have direct local shell/filesystem access** (e.g. running as Claude
Code on the user's machine, or any agent with a real shell against the user's
actual home directory): write the entry to a temp file first, then append
that temp file's contents to `~/.trailz` (avoids quoting and escaping problems
with heredocs full of markdown or code). Confirm back to the user in one line
with the file path and the new total entry count. No need to print the whole
file.

**If you are running in a cloud sandbox without direct access to the real
`~/` on the user's machine** (e.g. a cloud container that reaches the user's
computer only through a device bridge that cannot mount the home directory
root itself): you cannot write straight to `~/.trailz`. Handle it like this:

1. Check whether a device bridge to the user's computer is available and
   whether a folder is already connected.
2. If nothing is connected, ask the user once (not every time) how they'd
   like this handled going forward. Offer to connect a specific folder (a
   dotfiles folder, Documents, or similar; home directory roots typically
   can't be granted directly) that either contains `.trailz` or that you'll
   write a `trailz.md` into, and remember their choice for future marks this
   session.
3. If a suitable connected location exists, append the formatted entry there
   the same way as the local case (temp file, then append).
4. If no device connection is available at all, produce the formatted entry
   as a small file and deliver it to the user directly so they can drop it
   into `~/.trailz` themselves, and say plainly that the automatic append
   didn't happen because there's no path to their local home directory from
   this session.

Never skip a mark silently. Always tell the user in one short line whether
the entry landed in `~/.trailz`, landed somewhere else, or needs to be placed
by hand, so the notebook doesn't quietly drift out of sync.

## Notes

- Plain text and markdown by design, not a Claude-specific format. Other
  tools (ChatGPT, Codex, Cursor, Grok, Gemini, Muse) can append to the same
  file if the user sets them up to, which is the whole point of putting it in
  a dotfile instead of a product's own memory feature.
- Don't ask for confirmation before marking unless what to save is genuinely
  ambiguous. Marking is meant to be a fast, low-friction capture.
- Never use em dashes or double hyphens in entries.
- Trailmark grew out of the trailz skill (codemarc/trailz-skill). Both write
  to the same `~/.trailz`. If both are installed, the mark words go to
  Trailmark, and `/trailz` and cairn go to trailz.
