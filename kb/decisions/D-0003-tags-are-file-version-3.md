---
id: D-0003
title: Tags are shelf file version 3
status: accepted
decided_on: 2026-12-09
---

# D-0003 Tags are shelf file version 3

Decided at the storage sync of 2026-12-09, after the recording stopped.
Sources are listed in `kb/meetings/2026-12-09-storage-sync.md`.

## Context
With C2 first (D-0002), version 2 has no tags, and C1 changes the stored
fields of a book again (recording, 00:09:14).

## Options considered
- Put tags into version 2 now, so no version ever lacks tags: rejected, since
  it amounts to C1 first with extra steps (recording, 00:09:20 to 00:09:29;
  Priya, q2).
- C1 bumps the file to version 3: chosen.

## Decision
C1 sets `SCHEMA_VERSION` to 3 and migrates version 2 files: every book gets an
empty tag list (Priya, q2).

## Consequences
- C1's tests pin the stored fields of a book for version 3, as #8 requires for
  each version (issues/8).
- Files without tags must still load (issues/7), so version 1 files keep loading
  too (issues/8).
- #7 in the tracker needs updating to version 3: see the backlog proposal in
  `kb/meetings/2026-12-09-storage-sync.md`.
