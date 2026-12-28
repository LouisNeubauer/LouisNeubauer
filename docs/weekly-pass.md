# Weekly pass — editorial standard for this profile

A pass runs once a week. Its job: every project worth showing is on the page,
described accurately, and the page still renders properly. Nothing else.

---

## 1 · Find what changed

**First, read the open pull requests.** Run
`gh api repos/LouisNeubauer/LouisNeubauer/pulls --jq '.[] | "\(.number) \(.head.ref) \(.title)"'`
and read the diff of each one. Every past pass pushed a branch and opened a pull
request, and until one is merged `main` still carries the error it corrects — so the
page you are reading is not the page the last pass left. A correction already waiting
in a branch is not rediscovered and rewritten in different words; that produces a merge
conflict and nothing else. If every change you would make is already in an open branch,
make none, and say in the report that the backlog is the thing blocking the page.

**Then find out whether you can write.** In this repository, run
`git push --dry-run origin HEAD`. If it succeeds, you apply your changes yourself
(§7). If it is refused, you do the whole pass anyway and hand back a proposal —
say so plainly rather than implying the page was updated.

Either way you cannot list an account's repositories and cannot read a private
one. Work from these two files instead:

| File | What it holds | Kept by |
|---|---|---|
| `docs/public-repos.json` | Every public repository Louis owns, with description, language, topics and last push | the `latest-work` workflow, on every run |
| `docs/also-contributed.json` | Repositories he contributed to but does not own — the API cannot list these | by hand; add a line when a team project starts |

Clone any of them anonymously (`git clone --depth 1 https://github.com/OWNER/NAME`)
and read it. Private repositories are out of reach: say so rather than guessing at
them, and leave what the page already says about them alone.

Compare both lists against what the profile and `CASE-STUDIES.md` already name.

Three questions per repository:

| | |
|---|---|
| **New?** | Not on the page yet, and substantial enough to show |
| **Changed?** | Status moved (planning → building → live), scope grew, it was made public |
| **Stale?** | The page claims something the repository no longer supports |

Repositories that stay off the page: forks of other people's work, archived
throwaways, empty scaffolds. Say so in the report rather than padding the page.

## 2 · Read before writing

**Clone the repository and read it.** README, the plan or architecture docs, the
manifest, the routes, the schema, the tests. Line and test counts come from
counting, not estimating.

> **Never write a claim the repository does not support.** Not one number, not one
> capability, not one adjective. If a detail cannot be verified, leave it out — an
> omission costs nothing, an invented detail costs the reader's trust in everything
> around it.

A verified weakness is worth printing. "The transformer gained one point and was not
shipped" and "these are AI judges, not analysts" are among the strongest lines on
this page, because they prove the rest was measured too.

## 3 · Projects built with other people

Many of these are team work — MIT course projects, hackathons. Handle them like this:

- **Say it is team work, and give the context in a few words.** `MIT 15.071 · team project`,
  `Grok Bot Hackathon · team project, built in one day`. Name the teammates where the
  repository does.
- **Then tell the project exactly like any other** — the problem, what it does, the
  decisions that matter, the stack. No hedging, no shrinking it.
- **Do not quantify an individual share** unless the repository states it plainly.
  Commit counts measure commits, not contribution.

## 4 · House style

**Show, do not tell.** A result table beats a paragraph. A diagram beats a list. A
number beats an adjective.

**Diagrams are hand-written SVG** in `assets/`, never Mermaid. Mermaid mixes its
pastel defaults with custom fills, clips long labels and slides under GitHub's own
toolbar. An SVG renders identically in light and dark and clips nothing. Dark card,
rounded boxes, one accent rule on top — match the existing files.

**Keep it short.** The page is read in a minute or not at all. New material usually
means tightening something else.

**Prose that does not survive:** "passionate", "cutting-edge", "leveraging",
"state-of-the-art". If a sentence would fit any other profile, it is not doing work.

## 5 · Rules that are not style

- **Never link a private repository.** It 404s for exactly the people this page is
  written for. Name it and mark it private instead. Re-check visibility every pass —
  it changes.
- **Never publish personal metrics.** Streaks, XP, grades, overdue assignments, course
  progress. They say nothing about the software and plenty about the author. If a
  screenshot carries them, paint them out with the background colour — never replace
  them with different numbers.
- **One name per thing.** Whatever the deployed app calls itself wins over an older
  repository name, on the profile, in the case studies and in the diagrams.
- **One answer per fact.** A status in the table and a status in a diagram must agree.
- Repository settings (description, topics, visibility) cannot be written from a cloud
  session. Put them in `scripts/apply-repo-metadata.sh` and say they are waiting.

## 6 · Check it in a browser, every time

Markdown that reads fine as source renders badly often enough that looking is not
optional. Screenshot the live pages with Playwright, light **and** dark, and read them.

Things that have actually broken here:

- A markdown table inside a half-width `<td>` demands more width than the cell has and
  **clips mid-sentence**. Use a list in a narrow cell.
- GitHub **strips `width` from `<table>`**, so an HTML table sits at half width. A
  markdown table stretches.
- List items without `-` markers **run together into one paragraph**.
- An arrow drawn through an unrelated box **asserts a relationship that does not exist**.

## 7 · Finish

**If you can push**, commit each concern separately, with a message that says what
was wrong and why the change fixes it, ending each with
`Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`. If a push is rejected as
non-fast-forward, fetch with a depth and rebase onto the remote rather than forcing.
Then re-read each changed file from GitHub and confirm your change is really there —
never report success from a local commit.

**If you cannot push**, put the whole proposal in the report instead: the exact text
to add or change, and where, complete enough that another session needs no re-reading.
Do not pretend the page was updated.

Either way, report briefly:

1. What was added or changed, and why
2. What was deliberately left off
3. Anything that needs the owner — a repository setting, a dead link, a judgement call
4. Anything found wrong on the existing page, named plainly
5. **One question for Louis: has he joined a team project this week that is not in
   `docs/also-contributed.json`?** Nothing can discover those, so asking is the only
   way they ever reach the page.

If nothing changed, say so in one line. A quiet week is a valid outcome; inventing
work to fill it is not.
