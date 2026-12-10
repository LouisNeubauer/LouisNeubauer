# The weekly task

## Why it has to be created in the claude.ai interface

A scheduled task created from inside a Claude session cannot attach a repository, so
its runs can read public code but **cannot push**. A task created in the claude.ai
scheduled-tasks interface can, because the repository is chosen there — that is how
the daily teaching agent on `tutor-bym-1` works, and it has pushed a branch a day
since November.

## Settings

| Field | Value |
|---|---|
| Name | `Weekly GitHub profile update` |
| **Repository** | **`LouisNeubauer/LouisNeubauer`** ← the field that makes pushing work |
| Schedule | Weekly · Monday · 06:36 · America/New_York |
| Notifications | Push on |

## The prompt — copy everything between the lines

---

Run the weekly profile pass for github.com/LouisNeubauer.

Read `docs/weekly-pass.md` in this repository before anything else. It is the whole procedure and the editorial standard: how to find what changed, that you must read a repository before writing any claim about it, how to handle team projects, the house style, the hard rules, and the browser check. Follow it exactly.

This repository is attached to your session, so apply your changes and push them rather than proposing them — but verify that first with `git push --dry-run origin HEAD`, and if it is refused, hand back a proposal and say so plainly.

Finish with the short report the standard asks for.

---

That is all it needs. Everything else lives in `docs/weekly-pass.md`, so the
procedure can be improved later by editing that file — the task itself never has to
change again.
