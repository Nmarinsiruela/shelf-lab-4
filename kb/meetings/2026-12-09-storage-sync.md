# Storage sync, 2026-12-09

## Decisions
| Decision | Owner | By | Source | Record |
|---|---|---|---|---|
| C2 merges before C1 | Team lead | Now | Priya, q1 | D-0002 |
| Tags are version 3; version 2 files get empty tags | C1 developer | With C1 | Priya, q2 | D-0003 |
| C2 is merged | C2 developer | 2026-12-14 | Priya, q3 | D-0002 |
| C1 starts from main, rebases after C2 | C1 developer | 2026-12-18 | Priya, q3 | D-0002 |
| `list --tag` leaves C1 for a new issue | Not assigned | After the demo | Priya, q4 | D-0004 |
| Demo shows tags on add and in the list | Team lead | 2026-12-18 | Priya, q5 | D-0004 |

## State
- C2: on branch `c2-file-version`, not merged (recording, 00:01:06). Version 1
  migration not written: its test is skipped and a version 1 file exits 1
  (command, 2026-12-17). The report that it migrates them was withdrawn
  (Priya, q9).
- C1: not started (recording, 00:01:15). No branch on the remote
  (command, 2026-12-17).

## Backlog proposal
Pending team approval. Once approved, the tracker is the truth, not this note.

**Close:** None. #7 only narrows (D-0004); #8 is unfinished and goes first (D-0002).

**Update**
- #7: drop `list --tag` (D-0004), add version 3 with migration (D-0003), merge
  after #8 (D-0002).
- #8: merge by 2026-12-14, blocks #7 (D-0002).

**Create**
- `shelf list --tag`, after the demo (D-0004).

## Open questions
| Question | Who | Blocks |
|---|---|---|
| Does C2 migrate version 1 files? | C2 developer, by 2026-12-14 | C2, then C1 |
| C1 status and branch? | C1 developer | No |
| Approve the backlog, and who applies it? | Team, team lead | No |
| Who owns the filter issue? | Team lead | No |
| S1 and S4: plan and owner? Not decided (Priya, q11) | Team lead | No |
