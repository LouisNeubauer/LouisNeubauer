# Setting up the weekly pass so it can actually push

A scheduled task created from inside a Claude session cannot attach a repository,
so its runs can read public repositories but **cannot push**. A task created in the
**claude.ai scheduled-tasks interface** can, because the repository is selected
there — that is how the daily teaching agent on `tutor-bym-1` works, and it has
been pushing a branch a day since November.

So: create this one the same way, once.

## Settings

| Field | Value |
|---|---|
| Name | `Weekly GitHub profile update` |
| Repository | **`LouisNeubauer/LouisNeubauer`** — this is the field that makes pushing work |
| Schedule | Weekly, Monday, 06:36 America/New_York |
| Notifications | Push on |

## The prompt to paste

---

Weekly maintenance pass on Louis Neubauer's GitHub profile (github.com/LouisNeubauer). This repository is attached to your session, so you can commit and push. Do the work; do not hand back a plan.

**1 · Load the standard.** Read `docs/weekly-pass.md` in this repository. It is the editorial standard and governs this job: how to find what changed, that you must read a repository before writing any claim about it, how to handle team projects, the house style, the hard rules, and the browser check. Read `README.md` and `CASE-STUDIES.md` too — those are the pages you maintain.

**2 · Find what changed.** `docs/public-repos.json` lists every public repository Louis owns, with description, language, topics and last push; a workflow rewrites it on every run, so it is current. `docs/also-contributed.json` lists repositories he contributed to but does not own — no API can enumerate those, so they are kept by hand, and one entry records that the Grok hackathon project **won**, which the repository itself does not state. Keep that win visible.

Compare both against what the two pages already name: repositories worth showing that are missing, statuses that moved, claims gone stale. Then check every repository the pages link with `git ls-remote https://github.com/OWNER/NAME.git HEAD` — one that no longer resolves anonymously has gone private or been renamed, and now 404s for exactly the readers this page is written for. Private repositories are out of reach: leave what the pages say about them alone rather than guessing.

**3 · Read before writing.** Clone anything that needs work (`git clone --depth 1`) and read it: README, plan and architecture docs, manifest, routes, schema, tests. Counts come from counting. Write nothing the repository does not support — an omission costs nothing, an invented detail costs trust in everything around it. A verified weakness is worth printing.

For a project built with other people (MIT course projects, hackathons): say plainly it is team work, give the context in a few words — "MIT 15.071 · team project", "Grok Bot Hackathon · team project, built in one day" — name teammates where the repository does, then tell the project exactly like any other: problem, what it does, the decisions that matter, stack. Do not shrink it, and do not quantify an individual share unless the repository states it.

Keep the pages short and visual. New diagrams are hand-written SVG matching the files in `assets/` — never Mermaid. Never publish personal metrics such as streaks, XP, grades or overdue work.

**4 · Look at the rendered pages.** Screenshot github.com/LouisNeubauer and the CASE-STUDIES.md page with Playwright (chromium is installed; import it from `/opt/node-tools/node_modules/playwright/index.js`) in both light and dark, and actually look at the images. Markdown that reads fine as source renders badly often enough that this is not optional: clipped table cells, lists run together, diagrams overflowing, links reading "undefined". Fix what you find, then screenshot again to confirm.

**5 · Commit and push.** One commit per concern, each message saying what was wrong and why the change fixes it, ending with:
`Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`
If a push is rejected as non-fast-forward, fetch with a depth and rebase onto the remote rather than forcing. Afterwards re-read the changed files from GitHub and confirm your change is really there — never report success from a local commit.

**6 · Report.** What you changed and why · what you deliberately left off · what you found wrong on the live pages · anything needing Louis (repository descriptions, topics and visibility cannot be written from a cloud session; they belong in `scripts/apply-repo-metadata.sh`) · and one question: has a team project started this week that is not yet in `docs/also-contributed.json`? Nothing can discover those, so asking is the only way they reach the page.

If nothing changed, say so in one line. A quiet week is a valid outcome; inventing work to fill it is not.

---

## Afterwards

Once its first run has pushed something, the read-only task created from inside a
session is redundant — delete it, so Monday does not bring two reports.
