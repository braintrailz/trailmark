# BrainTrailz Composition Notes: The Trailmark Skill

Trail markers for why this skill is built the way it is. Not a changelog.

## The origin: too many tools, one memory

Marc runs Claude (Code, Chat, Cowork, Desktop), ChatGPT (Ask, Codex, mobile,
browser), Cursor, Grok, Gemini, and Muse, often in the same afternoon. Every
one of them has its own memory feature, and none of them talk to each other.
An insight surfaced in a Cowork conversation stays trapped in Cowork.

The fix is not a better memory feature in any one tool. It's a memory that
doesn't belong to a tool at all.

## Why a dotfile, not a database

`~/.trailz` is a plain text file in the home directory, not a database, not a
vector store, not a product feature. That's deliberate: any tool with a shell
and a filesystem can append to it, regardless of vendor, regardless of
whether it has a "memory" feature at all. The format is the interoperability
layer. A dotfile also travels the way the rest of Marc's dotfiles do. It's
already the right shape for a `~/dotfiles` repo or a sync tool, without any
special-casing.

## From trailz to Trailmark: one verb

This skill started as trailz (codemarc/trailz-skill), triggered by `/trailz`,
"save that for my braintrailz" and cairn words. On Dec 4, 2026 it was
renamed Trailmark, with "mark" as the verb: "mark this", "drop a mark",
"mark the trail", "drop me a mark". One short verb you can say out loud,
mid-thought or while driving, beats a product name you have to remember.

The log stayed `~/.trailz`. Renaming the skill is not a reason to move the
notebook; every tool already writing there keeps working.

The test: if a trigger needs explaining, it is the wrong trigger.

## Pin is the fallback, not a second action

"Pin this" and "pin that" also trigger a mark, for when the mark words don't
come to mind. It is a fallback name for the same save, not a lighter or
heavier version. Same lesson as cairn in the trailz days: splitting one save
into two behaviors means deciding, every time, which applies, and that
friction defeats a fast capture command. One action, a few names for it.

## Blaze finds, Trailmark saves

Trailmark only writes. Search, indexing and getting back to a source belong
to Blaze, which builds disposable indexes over the trail. Keeping the two
apart keeps this skill small enough to port to any tool with a shell. That is
also why every mark carries a "Back to it" line: the mark is the pointer,
Blaze is how you follow it.

## Cloud sandbox vs local shell is a real fork, not an edge case

Claude sometimes runs with a real shell against the user's actual home
directory (Claude Code), and sometimes runs in a cloud container that only
reaches the user's machine through a device bridge that can't mount the home
directory root (Cowork). Early drafts assumed direct access and would have
silently failed, or silently written somewhere unexpected, in the sandboxed
case. The skill names both cases explicitly and never lets a mark land
quietly outside `~/.trailz`. It says so, every time, if the entry landed
somewhere other than the real file.

## Ask once, not every time

The first mark in a constrained environment asks the user where to put
things. Every mark after that reuses the answer. A notebook meant for fast
capture cannot start every entry with a setup question.

## Why this file exists

Trailmark is a personal notebook skill; `braintrailz.md` is the same idea
applied to the skill's own construction. Every skill in this ecosystem
(solid, trailz, trailmark, and whatever comes next) carries one of these:
decisions and their reasoning, not a session transcript.

Conversations are transient. Trails persist.
