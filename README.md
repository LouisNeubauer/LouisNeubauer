<p align="center">
  <img src="assets/banner.svg" alt="Louis Neubauer — MIT Sloan MSMS 2027 — I build software that stays live after the demo." width="100%">
</p>

<table align="center">
<tr><td align="center">

&nbsp;&nbsp;🌐&nbsp; **Want to know more about me?** &nbsp;→&nbsp; **[louisneubauer.com](https://louisneubauer.com)** &nbsp;&nbsp;
<sub>career · education · projects · CV</sub>

</td></tr>
</table>


<p align="center">
  <a href="https://github.com/charleslrt20/grok_hackathon"><img alt="Grok Bot Hackathon winner" src="https://img.shields.io/badge/%F0%9F%8F%86%20Winner-Grok%20Bot%20Hackathon-F59E0B?style=for-the-badge"></a>
  <a href="CASE-STUDIES.md"><img alt="Case studies" src="https://img.shields.io/badge/Case%20studies-0B1220?style=for-the-badge&logo=readme&logoColor=white"></a>
  <a href="https://the-worlds-journal-v1.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/Live%20demo-The%20World%27s%20Journal-10B981?style=for-the-badge&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/louis-neubauer/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
</p>

<p align="center">
  <b>Finance is where I am heading. I come at it from the technical side —<br>
  I would rather build the model and the tool than wait for someone else to.</b>
</p>

<br>

## 🚀 Flagship work

<table>
<tr>
<td width="50%" valign="top">

### 🏆 Bridge Inspection Triage — **hackathon winner**
<sub>**Grok Bot Hackathon** · Massachusetts Infrastructure, Bridges track · **team project, built in one day**</sub>

> ### 🥇 We won.
> One day, four people, a working system — and the judges picked it.

A district bridge engineer gets a pile of new inspection reports, some of them scanned paper. This turns them into a **ranked list of draft work orders**, each citing the source file and page.

- **Read** — every deficiency extracted with a quote, then code checks the quote really is on that page; scans go through vision
- **Check** — deterministic cross-checks against the National Bridge Inventory, the previous inspection, the FHWA interval rule, open work orders, and NOAA flood events joined to the bridge's scour code
- **Plan** — crew, earliest start under the winter ban on deck work, cost from real 2026 MassDOT bid prices
- **Sign off** — the engineer approves, edits or rejects every item; rejection needs a reason, and everything lands in an append-only log
- **Follow through** — approved work exports in the district's format, and Grok drafts the memo to the District Highway Director and the letters to the towns that own the bridges, each with the Small Bridge Program eligibility check

**→ The model drafts. A person decides. Nothing is final without a signature.**

`Python` `Grok` `Streamlit` `PyMuPDF` `pytest`

**[Read the code →](https://github.com/charleslrt20/grok_hackathon)**
<br><sub>Built with Charles, Paul and Achille</sub>

</td>
<td width="50%" valign="top">

### 📑 Keystone — does this filing still support the thesis?
<sub>**MIT 15.071 — The AI Edge** · Fall 2026 · **team project**</sub>

An analyst's investment thesis is a handful of claims. Every new 10-K, 10-Q and 8-K either supports them or quietly does not — and nobody has time to read them all.

Keystone splits a thesis into **3–5 pillars**, then rates each new filing against them: *on track*, *to review*, *invalidated* — **with a quote the code verifies word for word** against the filing. Every read carries an `as_of` date, so nothing can see the future.

When the analyst rules on a card, the last three rulings on that pillar join the next prompt — behind that same `as_of` filter, so the feedback cannot see the future either. They calibrate the read; only a verified quote still moves a status.

**→ Replayed a year of filings for 5 companies, 80 checks. Keystone and three adversarial AI judges agreed on 58. Of the 24 invalidations, the judges' 15 were all inside them — no misses.**

And the honest part, written into the repository: those are **AI judges, not analysts**, one run, no human ground truth — and Keystone invalidates too readily.

`Python` `Claude Opus + Haiku` `SEC EDGAR` `Streamlit` `pytest`

**[Read the code →](https://github.com/LouisNeubauer/thesis-monitor)**
<br><sub>With Nicolas Hong, Robin Cen and Jose Plaza Carreras</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🍽️ Boston Inspection Risk Ranking
<sub>**MIT 15.071 — The AI Edge** · Fall 2026 · **team project**</sub>

Boston runs ~6,000 restaurant inspections a year. **59 % fail**, and no rule decides which visit comes first. We built one.

|  | Failures caught in the first 20 % of visits |
|---|---|
| No ranking | 59.0 % |
| Best hand-written rule | 80.3 % |
| **LightGBM model** | **88.1 %** |

**→ ~324 more failures caught a year, 1.1 weeks sooner — same inspectors, same budget.**

We also measured the fairness cost and shipped the version **without** location features: equal accuracy, far more even coverage across Dorchester and Roxbury.

`Python` `LightGBM` `XGBoost` `scikit-learn` `MiniLM`

**[Read the full analysis →](https://github.com/nh13120/boston-restaurant-inspection-risk)**
<br><sub>With Nicolas Hong, Robin Cen and Jose Plaza Carreras</sub>

</td>
<td width="50%" valign="top">

### 🧠 Study Archive — retrieval that cites the slide
<sub>Built and run solo · 🔒 private repository</sub>

A semester produces a few hundred artefacts across Canvas, an inbox and a laptop. A general chatbot is worse than useless for revision: it answers from the internet, not from the professor's material.

Everything that arrives is ingested, embedded into **pgvector**, organised into a concept graph, and answered by a tutor that **cites the exact slide**.

Three retrieval arms — lexical, dense and concept — are fused **by rank, never by adding incomparable scores**, then reranked by a cross-encoder. Every ranking change is scored against a hand-built golden set, so a change is a measurement rather than an opinion.

`Next.js` `TypeScript` `Prisma` `pgvector` `Claude API` `WebAuthn` `MCP`
<sub>~15.6k lines · 30 database models · 40 API routes</sub>

**[Read the case study →](CASE-STUDIES.md)**

</td>
</tr>
</table>

<br>

## 🏗️ How I build

<sub>Most side projects die at the demo. So I built the thing that fixes it: a production template where the guardrails are enforced by hooks, by CI, and again by a live check after every deploy.</sub>

<p align="center"><img src="assets/pipeline.svg" alt="Build pipeline: idea, locked plan, build, guardrails, CI, deploy, live check. A failure returns to build; a healthy deploy keeps running; a regression rolls back automatically." width="100%"></p>

| 🔐 Strict CSP + Trusted Types | 🗝️ Secrets only as vault references | 💉 Parameterised SQL, always |
|---|---|---|
| **💸 Daily AI budget + kill switch** | **🧪 Machine-checked "Done when"** | **♿ Keyboard + screen-reader checks** |

<br>

## 🗺️ How the pieces fit together

<sub>Not a folder of unrelated side projects: one template, one shared knowledge layer, products on top of both.</sub>

<p align="center"><img src="assets/systems.svg" alt="System map: hackathon-template forked into BuildYourMind, which built Way2Excellence V1 and The World's Journal; Study Archive supplies course material to the tutor, which was audited and rebuilt as Way2Excellence V2; a lane of team projects holds Keystone, the Boston inspection ranking and the winning Grok hackathon entry." width="100%"></p>

<br>

## 📐 Engineering, in numbers

<sub>All of it my own code — written, tested and deployed, not scaffolded and abandoned.</sub>

| ~87k | ~190 | 90+ | 30 |
|:---:|:---:|:---:|:---:|
| **lines of TypeScript, JavaScript and SQL** | **test files across five live projects** | **API routes in production** | **database models in one schema** |

<sub>A test count means nothing on its own, so: <b>security</b> (CSP, Trusted Types, parameterised SQL, secret scanning) · <b>accessibility</b> (keyboard and screen reader, enforced) · <b>real-browser</b> (Chromium via Playwright) · <b>load</b> (concurrency with rate limiting proven to engage) · <b>budget</b> (the AI kill switch actually stops a runaway loop) · <b>database</b> (real Postgres, not a mock that agrees with me).</sub>

<br>

## 🧠 Machine learning, specifically

<sub>Not "uses AI" — here is what is actually running.</sub>

| System | The neural network | Kept honest by |
|---|---|---|
| **Report reading** | **Grok** pulls every deficiency out of an inspection report with its quote and page; a scan with no text layer goes through **Grok vision** | **Code checks the quote really is on the page it cites.** Guardrails sit on both sides of every call: a question to the assistant is screened before it reaches Grok, everything Grok writes is checked before anyone sees it, and report text is handed over as data, never as instructions |
| **Retrieval** | `voyage-4-large` embeds every chunk into **1024-d vectors** in **pgvector**, cosine over an **HNSW index**; a **cross-encoder** reranks the shortlist | Dense, lexical and concept arms fused by **Reciprocal Rank Fusion** — ranks, never incomparable scores. Every change scored against a golden set. |
| **Filing analysis** | A fast model routes each filing, a strong model assesses it against the thesis pillars with bounded tool calls, and a second pass re-checks every weak verdict | **Code verifies every quote** word for word against the filing; a status moves only on a verified quote, and every read carries an `as_of` date so nothing sees the future |
| **Tutoring** | A large model answers; a **separate, smaller model verifies** it against the source before it is shown | Teaching material is authored in reviewable sessions, never improvised at request time |
| **Risk ranking** | Gradient-boosted trees, plus a **fine-tuned MiniLM** over inspector comments | Settings frozen before the test years. The transformer gained **one point — and was not shipped.** |

> **The pattern:** reach for the heavier model only when the measurement says it earns its place — and say so out loud when it does not.

<br>

## 📦 Projects

<sub>The repositories are private — <b><a href="CASE-STUDIES.md">the case studies</a></b> show the screens and the decisions behind three of them.</sub>

| Project | What it is | Stack | |
|---|---|---|---|
| **[Keystone](https://github.com/LouisNeubauer/thesis-monitor)** 🔗 | Rates each new SEC filing against an investment thesis, with every verdict tied to a quote the code checks word for word <br><sub>MIT 15.071 · team project</sub> | `Python` `Claude` `SEC EDGAR` | 🟢 Public |
| **[Bridge Inspection Triage](https://github.com/charleslrt20/grok_hackathon)** 🔗 | Inspection reports, scans included, turned into ranked and cited draft work orders an engineer signs off <br><sub>Grok Bot Hackathon · team project</sub> | `Python` `Grok` `Streamlit` | 🟢 Public |
| **Second Brain** 🔒 | Indexes the folders you choose and returns ranked excerpts with their original file locations — local, single user, offline after setup | `Python` `SQLite` `sqlite-vec` `FTS5` | 🟡 Building |
| **Way2Success** 🔒 | The tutor rebuilt: course material into lessons, flashcards, quizzes and interactive figures, every fact traced to its source | `Next.js` `TypeScript` | 🟡 Building |
| **Study Archive** 🔒 | A semester of course material, embedded into pgvector and answerable by a tutor that **cites the exact slide** | `Next.js` `TypeScript` `Prisma` `pgvector` `MCP` | 🟢 Running |
| **Way2Excellence V1** 🔒 | Teaches every topic from zero and **proves it skipped nothing** — each fact chipped with its source | `JavaScript` `Vercel` `Neon` `Nemotron` | 🟢 Live |
| **[The World's Journal](https://the-worlds-journal-v1.vercel.app)** 🔗 | Long-form publishing, built on one hard rule: **nothing goes public that the writer did not publish** | `JavaScript` `Vercel` `Postgres` | 🟢 Live |
| **Way2Excellence V2** 🔒 | The tutor rebuilt from the evidence up — six sourced research memos settle the design before any code | `Research-first` | 🔵 Planning |
| **BuildYourMind** 🔒 | The production template above: deployed skeleton from minute one, guardrails CI enforces | `Node 22` `Vercel` `Playwright` | 🟢 Maintained |
| **hackathon-template** 🔒 | Same foundation, tuned for a clock: idea to live app in 15–20 minutes | `Node 22` `Vercel` `Neon` | 🟢 Maintained |

<br>

## 🎓 Where it started — Le Wagon, 2021

Nine weeks, full time, nine in the morning until seven at night. **I learned to code the slow way — before AI could write any of it — and that is why I can review what it writes now.**

<table>
<tr>
<td width="60%" valign="top">

### 🏆 [The_card](https://github.com/LouisNeubauer/The_card) — final project
A QR-code restaurant ordering app: accounts, menus, live orders, line items.

**266 commits · 121 reviewed pull requests · 5 developers · 23 days** — 75 of those commits mine.

Branch-and-review from day one, nine weeks into learning to code. That is the part worth noticing.

`Rails` `PostgreSQL` `Redis` `Devise` `rqrcode`

</td>
<td width="40%" valign="top">

### The apprenticeship

- [`rails-watch-list`](https://github.com/LouisNeubauer/rails-watch-list) — many-to-many, modelled properly
- [`rails-wikinimous`](https://github.com/LouisNeubauer/rails-wikinimous) — full CRUD, one route at a time
- [`rails-task-manager`](https://github.com/LouisNeubauer/rails-task-manager) — the seven REST actions, by hand
- [`rails-longest-word-game`](https://github.com/LouisNeubauer/rails-longest-word-game) — sessions and an external API
- [`rails-stupid-coaching`](https://github.com/LouisNeubauer/rails-stupid-coaching) — the first controller
- [`Sailing-School`](https://github.com/LouisNeubauer/Sailing-School) — a landing page, every pixel by hand
- [`first-website`](https://github.com/LouisNeubauer/first-website) — where it genuinely began 🍺

<sub>Also [`Le_Card`](https://github.com/LouisNeubauer/Le_Card) and [`R_a_R`](https://github.com/LouisNeubauer/R_a_R) — kept honestly as the drafts they are.</sub>

</td>
</tr>
</table>

<br>

## 🧰 Toolbox

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
<img alt="Ruby" src="https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white">
<img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square">
<img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-EC4E20?style=flat-square">
<img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="Transformers" src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
</p>
<p align="center">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
<img alt="Rails" src="https://img.shields.io/badge/Rails-D30001?style=flat-square&logo=rubyonrails&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="pgvector" src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square">
<img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white">
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white">
<img alt="Neon" src="https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black">
<img alt="GitHub Actions" src="https://img.shields.io/badge/Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white">
</p>

<br>

## 📡 Latest work

<!-- LATEST-WORK:START -->

| Repository | What it is | Last update |
|---|---|---|
| **[thesis-monitor](https://github.com/LouisNeubauer/thesis-monitor)** | Agent that re-checks an investment thesis against new public filings after the stock is bought <sub>`Python`</sub> | today |
| **[The-AI-Edge---Restaurant-Inspection](https://github.com/LouisNeubauer/The-AI-Edge---Restaurant-Inspection)** | MIT 15.071 "The AI Edge" — ranking Boston's 6,000 yearly restaurant inspections by risk of failing. Full analysis in nh13120/boston-restaurant-inspection-risk. | 16 days ago |

<details>
<summary><b>Recent public activity</b></summary>

- Merged PR [#28](https://github.com/LouisNeubauer/thesis-monitor/pull/28) in [`LouisNeubauer/thesis-monitor`](https://github.com/LouisNeubauer/thesis-monitor)
- Opened PR [#28](https://github.com/LouisNeubauer/thesis-monitor/pull/28) in [`LouisNeubauer/thesis-monitor`](https://github.com/LouisNeubauer/thesis-monitor)
- Merged PR [#27](https://github.com/LouisNeubauer/thesis-monitor/pull/27) in [`LouisNeubauer/thesis-monitor`](https://github.com/LouisNeubauer/thesis-monitor)
- Opened PR [#27](https://github.com/LouisNeubauer/thesis-monitor/pull/27) in [`LouisNeubauer/thesis-monitor`](https://github.com/LouisNeubauer/thesis-monitor)
- Merged PR [#26](https://github.com/LouisNeubauer/thesis-monitor/pull/26) in [`LouisNeubauer/thesis-monitor`](https://github.com/LouisNeubauer/thesis-monitor)

</details>

<sub>Rebuilt automatically — last run 2026-12-09.</sub>

<!-- LATEST-WORK:END -->

<sub>This section rebuilds itself from my public activity — see <a href=".github/workflows/latest-work.yml">the workflow</a>.</sub>

---

<p align="center">
  <b>Open to summer 2027 internships</b> in finance, applied AI and data-driven product.<br>
  <a href="CASE-STUDIES.md">Case studies</a> · <a href="https://the-worlds-journal-v1.vercel.app">Live demo</a> · <a href="https://www.linkedin.com/in/louis-neubauer/">LinkedIn</a> · <a href="https://github.com/LouisNeubauer?tab=repositories">All repositories</a>
</p>
