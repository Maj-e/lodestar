# 1. Log — survey the whole voyage

A short pass over everything, so that what would break another island is known before any island is built.
No deep study here: that happens island by island, in Sail (steps/study.md). Aim for one session.

### 1a. Heading
Find where the project says what this request asks for (project rules, Requests; `Tickets` in older files). Quote it. Nothing written
down: write the request with the user in a few lines, and quote that.
Write the goal in ONE sentence and a "done when" line. If the goal does not fit in one sentence, stop and ask.
Then the pace (SKILL.md, Pace): suggest one in one line, with its reason — deep when the request's stack or product
is new to the user (the lexicon says so), code otherwise; fast only on the user's word. Write it on `Pace:`.

### 1b. Scope and words
First say what the request asks, in plain words and without tracker codes: what exists today · what we build ·
what we do not. Names first; a code only in brackets after the name. Then the table.
If the project rules name a backlog, read it ONCE, here, in full. Classify each item of the request:
already done elsewhere · redundant with <request> · deferred to <request> · depends on <request/person>.
Output an in-scope / out-of-scope table with one reason per line, citing the request each time.
Nothing enters scope without a line in the request. The table is what later sessions read — never reread the backlog.
Backlog "none": say so in the table header ("no backlog — redundancy not checked") and classify from the request alone.
**Words of this voyage.** Fill the plan's Words table: the code words the voyage will keep meeting whose everyday
meaning misleads (an `order` that is a sort position, a `charge` that is a refund…), each with the plain word we use
instead. Show it in one message; from then on every message uses the plain words. Add a row whenever a new one bites.

### 1c. Map the archipelago
Break the feature into islands (major blocks). Each island may hold sub-blocks, which may hold their own. Every
island states, in one sentence, how it serves the heading; an island that cannot is out of scope — move it to the
scope table with its request. The map's order is the sailing order; Plot may change it.
Write the map as a nested list in passage-plan.md, in the template's shape: each island opens with its nature
(🏝️ ordinary · 🌋 irreversible · 🏰 security · 🌫️ open questions), and the pin `📍` sits on the island being
surveyed — on exactly one line. Nothing is ticked in Log: a block is ticked once studied, an island once built.
The boat `⛵` only appears from Sail on: until the route is approved nobody sails.
Show the proposed map to the user in this shape — each island its own paragraph, one block per line, a blank line
after an island's last block (a numbered list collapses those blank lines, so do not use one):
```
**1 · 🏝️ <island>** — <how it serves the heading>
- Today: <what happens now, in the plainest words, no code names>
- After: <what changes, for the user or for the attacker>
- <block>
- <block>

**2 · 🌋 <island>** (irreversible) — <how it serves the heading>
- Today: …
- After: …
- <block>
```
Today and After: one line each, said as to someone who has never opened the code.

### 1d. Survey each island — one message per island
For each island, in plain words, with `file:line` anchors marked ✔ verified (read it) or ≈ assumed (inferred):
- what it touches: the files or tables it creates or changes
- what it reads, and what it feeds — which other islands depend on it
- whether it is irreversible (data format, migration, published contract, permission name) — then it is 🌋
- the questions it raises, in the Open questions table: question · who can answer · what it blocks · **which
  islands** it touches. A question that touches more than one island is cross-island: Plot settles it before any code.
- the concepts it needs, by title only, under the island in the plan's Survey notes — checked when the island is
  studied, not now.
When the documentation can settle a question (a library, an API, a standard), send the researcher (SKILL.md, The
crew) in the background with the question alone; its file lands in `.claude/lodestar/<feature>/research/`.
No restate loop per island here: say it, answer the user's questions, move on when they say so. Move `📍` to the
next island, update the fix (SKILL.md, Keeping the fix current), show the chart.

### 1e. Restate the whole map
When every island is surveyed, confirm the map as Pace says:
- deep: the user restates the voyage in their own words — the islands, in which order, and which ones could break
  the others. Ask only about what the restatement missed.
- code: one question — which island could break which — and correct what the answer misses.
- fast: show the chart; the user says go.

GATE: Plot starts when every island is surveyed and the map is confirmed. Set `Stage: Plot` and read `steps/plot.md`.
