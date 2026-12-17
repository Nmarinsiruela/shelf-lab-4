---
id: D-0002
title: C2 (file version) merges before C1 (tags)
status: accepted
decided_on: 2026-12-09
supersedes: D-0001
---

# D-0002 C2 (file version) merges before C1 (tags)

Decided at the storage sync of 2026-12-09, after the recording stopped.
Sources are listed in `kb/meetings/2026-12-09-storage-sync.md`.

## Context
D-0001 put C1 first. Since then, book club members have started using shelf
(recording, 00:03:49). If tags land first, they change a file that has no
version. An older copy of shelf then fails on the unknown `tags` key with a
`TypeError`, and without a version it cannot give a proper error message
(recording, 00:03:10 to 00:03:32).

## Options considered
- Keep C1 first (D-0001): one version with tags means less code
  (recording, 00:03:41 and 00:16:38).
- C2 first, with tags put into version 2 at once: rejected, see D-0003.
- C2 first, then C1 as version 3: chosen.

## Decision
C2 merges first, then C1. Made by the team lead (Priya, q1).

## Consequences
- C2 is merged by Monday 2026-12-14. Owner: C2 developer (Priya, q3).
- C1 starts from main and rebases on main after C2 merges. Owner: C1 developer
  (Priya, q3).
- Whichever merges second updates `tests/test_store.py` (recording, 00:14:11).
- C1 makes the file version 3: see D-0003.
