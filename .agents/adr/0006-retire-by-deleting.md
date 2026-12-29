# 0006: Retire a skill by deleting it

**Status:** Accepted

## Context

[0002](./0002-flat-skills-directory.md) left retirement undecided until the
first skill in this repo needed it. The ten weekly-cycle skills do now: the
system they served no longer sets goals inside a week.

## Decision

A retired skill is deleted from its plugin's folder, along with its README
entry. Git history keeps it, and the commit that removes it is where to look.

## Why not a `deprecated/` folder

The folder decides what ships ([0005](./0005-folder-per-plugin.md)), so a
retired skill has to leave it either way. A second folder would keep files that
no plugin carries and nobody maintains, and git history already holds them.

## Consequences

An installed copy keeps the skill until its plugin updates to a version without
it. Restoring one is checking its folder out from before its removal.
