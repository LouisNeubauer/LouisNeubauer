# The weekly task

**Live since 2026-12-10.** Runs Mondays, 06:12 America/New_York, and pushes its own
changes. Its first run confirmed write access with `git push --dry-run`: *"Push works."*

## Why it must be created in the claude.ai interface

A scheduled task created from inside a Claude session **cannot attach a repository**,
so its runs can read public code but cannot push — tested twice on 2026-12-10, once
with the repository listed on a dedicated environment, which did not help either. A
task created in the **claude.ai scheduled-tasks interface** can, because the
repository is chosen there and arrives already cloned and credentialed.

If this task ever has to be rebuilt, rebuild it there. Do not spend an afternoon
rediscovering this.

## Settings

| Field | Value |
|---|---|
| Name | `Weekly GitHub profile update` |
| **Repository** | **`LouisNeubauer/LouisNeubauer`** ← the field that makes pushing work |
| Schedule | Weekly · Monday · morning · America/New_York |
| Notifications | Push on |

## The prompt

Four paragraphs, and no more — the procedure lives in `docs/weekly-pass.md`, which
the run reads anyway. Improve the procedure by editing that file; the task itself
never has to change again.

---

Run the weekly profile pass for github.com/LouisNeubauer.

Read `docs/weekly-pass.md` in this repository before anything else. It is the whole procedure and the editorial standard: how to find what changed, that you must read a repository before writing any claim about it, how to handle team projects, the house style, the hard rules, and the browser check. Follow it exactly.

This repository is attached to your session, so apply your changes and push them rather than proposing them — but verify that first with `git push --dry-run origin HEAD`, and if it is refused, hand back a proposal and say so plainly.

Finish with the short report the standard asks for.

---

## What it cannot do

- **Private repositories** are invisible to it. It leaves what the pages say about
  them alone rather than guessing.
- **Repositories owned by other people** cannot be discovered — no API lists them.
  That is why `docs/also-contributed.json` is kept by hand, and why the run asks
  every week whether a new team project has started.
- **Repository settings** — description, topics, visibility — cannot be written from
  a cloud session. They belong in `scripts/apply-repo-metadata.sh`.
