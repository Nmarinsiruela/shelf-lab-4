# ACTIVE

Index of work in flight. Rewrite rows, don't append. Budget: 100 lines.
Details live in the linked issues, branches and records.

## Current objective
Tags in shelf for the book club demo on Friday 2026-12-18: tags on add and tags
in the list (D-0004).

## Next step
C2 merges first, by Monday 2026-12-14 (D-0002). C1 then rebases on main.

## Active tracks
| Track | Issue | PR | Owner | State | Next gate |
|---|---|---|---|---|---|
| File version | C2 (#8) | none | C2 developer | On branch `c2-file-version`, not merged. Version 1 migration not written: its test is skipped and a version 1 file exits 1 (command, 2026-12-17) | Write the version 1 migration, pass #8, merge by 2026-12-14 (D-0002). Blocked by an open question: does the branch migrate version 1 files? C2 developer to answer (meeting note) |
| Tags | C1 (#7) | none | C1 developer | No branch on the remote (command, 2026-12-17) | Rebase on main after C2 merges. Version 3 migrates version 2 files (D-0003). Ready for the demo, 2026-12-18. Blocked by C2's open question on version 1 (meeting note) |
| Tag filter | not filed | none | not assigned | Split out of C1 (D-0004) | File in the tracker. Starts after the demo |

## Blockers
- C1 cannot merge until C2 does (D-0002).
- C2 fails #8's version 1 criterion (command, 2026-12-17).

## Pending
- Backlog proposal (update #7 and #8, create the filter issue) awaits team approval: kb/meetings/2026-12-09-storage-sync.md.
- Other open questions, including S1 and S4, are in the same note.

## Links
- kb/decisions/D-0002-c2-merges-before-c1.md (supersedes D-0001)
- kb/decisions/D-0003-tags-are-file-version-3.md
- kb/decisions/D-0004-tag-filter-leaves-c1.md
- kb/meetings/2026-12-09-storage-sync.md
- issues/ (export of the tracker, 2026-12-01)
