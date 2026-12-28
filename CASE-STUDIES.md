<h1 align="center">Case studies</h1>

<p align="center">
  <b>What they do, and the decisions that made them work.</b><br>
  <sub>The repositories are private. The thinking is not.</sub>
</p>

<p align="center"><a href="https://github.com/LouisNeubauer">← back to profile</a></p>

---

# Keystone — does this filing still support the thesis?

<sub>**MIT 15.071 — The AI Edge**, Fall 2026 · **team project** with Nicolas Hong, Robin Cen and Jose Plaza Carreras · [code](https://github.com/LouisNeubauer/thesis-monitor)</sub>

**The problem.** An analyst's investment thesis is a handful of claims. Every new 10-K, 10-Q and 8-K either supports them or quietly does not — and nobody reads every filing for every position.

**What it does.** A strong model splits the thesis into **3–5 pillars** the analyst approves. For each new filing it rates the pillars it touches *on track*, *to review* or *invalidated* — and **a status only ever moves on a quote the code has verified word for word** against the filing text.

<p align="center"><img src="assets/keystone.svg" alt="Keystone pipeline: EDGAR filings are parsed into sections; a fast model routes each filing, a strong model assesses it against approved pillars with bounded tool calls, code verifies every quote against the source, weak verdicts are re-checked, and only a verified quote moves a pillar's status." width="100%"></p>

### The decisions that matter

**The model proposes; code decides.** A verdict without a quote that is literally in the filing does not land. That single rule is what separates this from a chatbot with an opinion about Costco. Across the run, **432 of 432 quotes were found word for word** in the filing they cite — which proves the evidence is real, not that it supports the rating.

**No look-ahead, by construction.** Every read carries an `as_of` date. A backtest that can see next quarter's filing is not a backtest, and the easiest way to fake a good result is to let it.

**Spend the strong model where it changes the answer.** A cheap model routes each filing; the strong one assesses, with a bounded number of tool calls; a second pass re-checks only the weak verdicts. Cost follows difficulty, not volume.

**The analyst's ruling is kept, not discarded.** Every card can be agreed with, disagreed with or corrected with a reason, and the last three rulings on a pillar are fed into the next prompt for it. The repository is careful about how far that goes: tuning on a firm's own log of rulings is named as a possible moat, and marked untested.

**The evaluation says what it is worth — and what it is not.** A year of filings for five companies, four pillars, four quarters: 80 checks. Keystone and three adversarial AI judges agreed on **58**. Of Keystone's **24** invalidations, the judges' **15** were all inside them — **no invalidation missed, nine extra flags.**

It does miss the softer call. Of the judges' **24** *to review* checks, Keystone returned 4 as *on track* and 2 as uncertain — twice reading direction where the pillar asked about distance, as when a raised revenue forecast still fell short of the growth the thesis required.

> And written into the repository, not buried: these are **AI judges, not analysts.** One run. No human ground truth. Keystone invalidates too readily, and reads filings only. The run also predates the self-check described above, which has not been measured at all.

That last paragraph is the part worth keeping. A number you cannot caveat is a number you should not publish.

`Python` · `Claude Opus + Haiku` · `SEC EDGAR` · `SQLite` · `Streamlit` · `pytest`
<sub>~9.2k lines · 10 test files, 129 tests · 138 commits</sub>

---

# Study Archive — retrieval that cites the slide

**The problem.** A semester produces a few hundred artefacts across Canvas, an inbox and a laptop. A general-purpose chatbot is worse than useless for revision: it answers confidently from the internet rather than from the professor's actual material.

**The hard part is not the chatbot. It is the retrieval.** A single search strategy fails in a predictable way — keyword search misses a paraphrase, vector search misses an exact token like `15.071`, and neither knows that two slides belong to the same concept.

<p align="center"><img src="assets/retrieval.svg" alt="Retrieval pipeline: a query fans out to a lexical arm, a dense vector arm and a concept-graph arm; their ranks are fused by Reciprocal Rank Fusion, reranked by a cross-encoder, and scored against a golden set." width="100%"></p>

### The four decisions that matter

**Fuse ranks, not scores.** A BM25 score and a cosine distance are not comparable quantities. Adding them asserts a conversion factor nobody measured, and the weighting then drifts silently as the corpus grows. Reciprocal Rank Fusion only asks *where* each arm placed a chunk — a question both arms can actually answer.

**Put the cross-encoder last.** The embedding model scores query and chunk separately, which is what makes it cheap enough to run over the whole corpus. A cross-encoder reads both together and is far more accurate — and far too slow for the corpus. Running it over ~50 fused candidates buys the accuracy at a cost that stays flat.

**Rerank the same text that was embedded.** The reranker is given the prefixed chunk, because the prefix is in the embedding too. Scoring bare text against a prefixed embedding ranks a different string than the one that was indexed — a silent, permanent quality loss.

**Measure, do not assert.** A hand-built golden set of real questions and their correct answers turns every ranking change from an opinion into a number. Without it, "the search feels better" is all anyone can ever say.

### Two more, briefly

**One scheduler, not two.** The web pages and the Claude tool call the *same* spaced-repetition function. Two schedulers would mean a page and a conversation disagreeing about what is due today — which the user experiences as the system being untrustworthy. The trade-off is written down: cards within a concept come due together.

**Passkeys only.** The archive holds a semester of personal academic material. A reused password is the obvious way to lose it.

`Next.js` · `TypeScript` · `Prisma` · `Neon Postgres` · `pgvector` · `voyage-4-large` · `WebAuthn` · `MCP` · `Cloudflare R2`
<sub>~15.6k lines · 30 database models · 40 API routes</sub>

---

# Way2Excellence V1 — a tutor that proves it skipped nothing

**The problem.** Study tools either drill you on what you already picked, or improvise explanations that sound right. Neither tells you what to do at eleven at night.

<p align="center"><img src="assets/shots/way2excellence.png" alt="The Way2Excellence dashboard: a dated greeting and Today's quest — the day ordered by deadlines and classes first, then review, then new material. Personal progress counters are left out of this screenshot." width="100%"></p>

### The decisions that matter

**Every fact carries its source.** A chip naming the lecture and slide sits on the page — `L7 · slide 12`. Anything the tutor adds beyond the course is labelled **"Beyond your course."** A study tool that quietly invents a definition is worse than none, because the student cannot tell which half to trust.

**Teaching material is written, not generated on demand.** Cards, overviews, diagrams and questions are authored in sessions that can be reviewed before a student sees them. Generating a lesson live is faster to build and impossible to quality-check — and a wrong flashcard gets memorised.

**Quick answers are checked by a second model.** Conversational Q&A runs on a fast model for responsiveness; a separate checker then holds the answer against the source material. Speed where it is safe, verification where it is not.

**The dashboard answers one question.** Not "here is everything" — but *what should I do right now*: deadlines and classes first, then review, then new material.

`JavaScript, no build step` · `Vercel` · `Neon Postgres` · `NVIDIA Nemotron` · `Canvas API`
<sub>~25.7k lines · 60 test files · 39 API routes · V2 is a ground-up rebuild, in planning, so the two can be compared</sub>

---

# The World's Journal — publishing that respects the writer

<p align="center"><b><a href="https://the-worlds-journal-v1.vercel.app">Open it →</a></b>  <sub>· live, no sign-in needed to read</sub></p>

**The problem.** Long-form writing online is squeezed between social feeds optimised for speed and publishing tools optimised for everyone except the writer.

<p align="center"><img src="assets/shots/worlds-journal.png" alt="The World's Journal landing page: a serif masthead, the line 'A media platform where everyone has their own journal', and a quiet two-button call to action." width="100%"></p>

### The decisions that matter

**One rule that cannot bend.** Nothing goes public that the writer did not publish. Drafts stay private until **Publish**. Nobody edits or deletes anyone else's work. Every post shows who wrote it. Most product rules are preferences; this one is the only promise a writer actually needs.

**Be excellent at two things.** A quiet editor, and an article page that reads like a well-set magazine. The feed and the following graph have to work properly — they do not have to be clever. Scope discipline is the feature.

**Start with one audience.** US graduate students first, and the people around them. A product built for everybody reads as though it was built for nobody — and the register of the whole design follows from knowing who opens it.

`JavaScript, no build step` · `Vercel` · `Neon Postgres`
<sub>~19.1k lines · 40 test files · <a href="https://the-worlds-journal-v1.vercel.app">live</a></sub>

---

<p align="center">
  <sub>All three run on a template I maintain, where a strict CSP with Trusted Types, parameterised SQL,<br>
  secret scanning, an AI budget guard and accessibility checks are enforced by hooks, by CI,<br>
  and again by a live check after every deploy.</sub>
</p>

<p align="center"><a href="https://github.com/LouisNeubauer">← back to profile</a></p>
