---
id: D-0004
title: The tag filter (list --tag) moves out of C1
status: accepted
decided_on: 2026-12-09
---

# D-0004 The tag filter (list --tag) moves out of C1

Decided at the storage sync of 2026-12-09, after the recording stopped.
Sources are listed in `kb/meetings/2026-12-09-storage-sync.md`.

## Context
The demo on Friday 2026-12-18 shows tags on add and tags in the list
(recording, 00:02:38; Priya, q5). The `list --tag` filter is half of C1
and the part that collides with S1 in `list_books` (recording, 00:04:45). C1
with the filter would be tight for the demo (recording, 00:12:35).

## Decision
C1 keeps `--tag` on add, stores the tags and shows them in the list. The
`list --tag` filter moves to a new issue, for after the demo
(Priya, q4).

## Consequences
- The new issue has to be filed in the tracker. No issue number was given, so it
  is treated as not filed yet (Priya, q10a).
- The criterion in #7 that combines `--tag` with `--status` (S1) moves with the
  filter.
- #7 in the tracker needs the filter removed: see the backlog proposal in
  `kb/meetings/2026-12-09-storage-sync.md`.
