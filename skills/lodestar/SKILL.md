---
name: lodestar
description: "Plan-first, multi-session feature workflow that teaches as it goes. Use on /lodestar, or to resume
  a voyage when .claude/lodestar/<name>/ exists. For a new request, only offer it in one line; never auto-launch."
argument-hint: <feature name>
---

# lodestar

Motto: **Log. Plot. Sail.** — survey the whole voyage, chart what crosses islands, then sail island by island:
study it, plot its waypoints, build it. Theory and code alternate, island after island.
The goal is that the user understands the fundamentals of what gets built — not that they type it.

| file | what it holds |
|---|---|
| `.claude/lodestar.md` | project rules: requests, backlog, tests, no-go areas, mockups, docs, git policy |
| `.claude/lodestar/<feature>/passage-plan.md` | the voyage: heading, map, architecture, decisions, then each island's notes and waypoints |
| `.claude/lodestar/<feature>/log.md` | one fix per session, newest on top, kept current as we go (templates/log.md) |
| `.claude/lodestar/<feature>/archive.md` | details of finished islands and old fixes, read only on demand |
| `.claude/lodestar/<feature>/risks.md` | every risk that stays open once the code ships, kept current (templates/risks.md) |
| `.claude/lodestar/<feature>/code-recap.md` | one section per finished island: what its code does and in what order to read it, for the review (steps/sail.md 3h) |
| `.claude/lodestar/<feature>/summary.md` | written at landfall: how the voyage went, read only on demand |
| `~/.claude/lodestar/lexicon.md` | an index of what the user knows, across all projects |

Three levels: **the sea** is everything the project has to do · **a voyage** is one request, one goal
(a ticket, a feature, or a whole project) ·
**an island** is one block of that voyage.

## Pace
The plan's `Pace:` line sets where the voyage stops for the user. Suggested in Log 1a; the user changes it whenever
they say so ("faster", "go deep"): write the new value at once and note it in the fix. One island may differ from
the voyage: `Pace: code · island 2: deep`.

| pace | the plan (Log 1e · Plot 2b, 2g) | theory (steps/study.md) | each waypoint (steps/sail.md 3f) | end of an island (3h) | island lines at landfall (4d) |
|---|---|---|---|---|---|
| fast — the plan | shown, the user says go | only concepts `unknown` or absent on 🏰 and 🌋 islands | no stop | code recap shown | drafted by Claude, marked *drafted*; the user corrects |
| code — the plan, then the code | one question on what is easiest to get wrong | only concepts `unknown` or absent, 3–5 lines each, no question | **stop: the user reads the code**, no quiz | code recap read together | drafted, as in fast |
| deep — everything sifted | the user restates; then in-depth questions: why this choice and not the other, what breaks if it is wrong | in full: the user explains each concept and restates each block | **stop: the user reads the code**, then explains it | code recap, explained by the user | written by the user |

Never changes with the pace: every "approved", decisions settled with the user, course changes, the crew's reviews,
test-first on 🏰 islands, the code recap of each island, the risk register, and the user's word before any push, merge or deletion.
Older plans: `learn` reads as deep, `cruise` as code. A plan with no `Pace:` line (started before 0.3) runs at deep: offer the choice once, on resume, and create the
voyage's risks.md from templates/ if it is missing.

## Other workflows
During a voyage, lodestar is the only plan. Do not invoke another planning or execution workflow that may be installed
(brainstorming, plan writing, plan execution, subagent-driven development, finishing a branch): its plan and its
stops would compete with this one. Skills of method — debugging, verification, code review — may still be used
inside a waypoint, under lodestar's gates.

## Read only what the moment needs

- Load ONE step file at a time, per the plan's `Stage:` line: `steps/log.md` · `steps/plot.md` · `steps/sail.md`
  · `steps/landfall.md`. In Sail, `Island phase: Study` loads `steps/study.md` instead, until its gate.
- State files grow every session, so read them by section, not whole: `grep -n '^#' <file>` to find the
  headings, then read only the line range you need. A file under ~100 lines is cheaper to read whole than to
  search — read it whole. On resume: the top fix of log.md, the plan's header and map, the section of the current
  island or waypoint. Anything else only when a question needs it.
- Never read archive.md or summary.md unless the user asks about something in them.
- Why: a session must cost the same on day 1 and day 30 of a voyage.

## 0. Start

### The manual
`/lodestar man`: run `MANWIDTH=80 man <this skill>/lodestar.1 | col -bx`, paste the output as is in a code block, and
stop: no project rules, no voyage, no comment. `/lodestar man <section>` (`man modes`): that section only. No `man`
on the machine: read the file and show its text. A change to the modes, commands or files of this skill updates
lodestar.1 in the same commit.

### 0a. Project rules
Look for `.claude/lodestar.md` in the current directory, then in each parent up to the repository root, then
below: `find . -maxdepth 4 -path '*/.claude/lodestar.md' -not -path '*/node_modules/*'`. A voyage started from a
subfolder lives there, not where the session opens.
- One found elsewhere: say where, and work from that folder — every path below is relative to it.
- Several: list them and let the user pick.
- None: read `steps/setup.md` and do it before anything else.
- First use ever (`~/.claude/lodestar/lexicon.md` does not exist): before anything else, introduce the skill once,
  in the user's language, in at most 6 lines: what it does (understand the code, not only get it) · the four stages,
  one line each · the words and their plain meaning (README, How it works) · that the user opens every gate.

### 0b. The sea — find or sort the voyage
`/lodestar <feature>`: open `.claude/lodestar/<feature>/`.
`/lodestar` alone: show the sea — one line per folder in `.claude/lodestar/` (name + `Stage:` line; `Landed`
ones last), then the next request from the project rules' source when it gives an order. Let the user pick.
A new request: propose where it belongs, in one line, and let the user decide:
- **part of a voyage in progress** → a new island on that voyage, recorded as a course change;
- **a small problem** → a one-island voyage: every step still runs, each one short;
- **a larger problem** → a full voyage.
New voyage: create its folder with passage-plan.md, log.md and risks.md from templates/, then read `steps/log.md`.

### 0c. Check the chart against the ground
Before telling anything, compare the top fix of log.md with reality:
- the current branch is the plan's `Branch:` line, and is not behind the main branch
  (`git rev-list --count HEAD..<main branch>`);
- the base branch's own CI is green (e.g. `gh run list --branch <base> --limit 5`). Tests already red there go in
  the fix as inherited red, so they are never blamed on the voyage. Check again before merging the base into the
  voyage's branch: a red base turns every check of the voyage red;
- the last commit matches the last ticked waypoint;
- uncommitted changes.
If they disagree, report it FIRST and let the user decide — before reading the request or any code.

### 0d. Take the fix
Show the chart first (no flag), then in a few lines: stage and position on the map, what happened last session, open questions waiting on someone,
the next action. Refresh only the current block: reread its notes, not the others. Then wait.

## Gates — never crossed without the user
- Log → Plot: every island is surveyed and the map is confirmed as Pace says (steps/log.md 1e).
- Plot → Sail: the user wrote "approved" in answer to the voyage chart.
- Study → Waypoints: every block of the island is ✓ (at `Pace: fast` an island may have none to study).
- Waypoints → Build: the user wrote "approved" in answer to the island's waypoints. No code file of an island is
  edited before its own "approved".
- Island → next island: the island's code recap was shown, and the user says so. Waypoints of an approved island chain without a stop at
  fast; at code and deep, each one waits for the user to have read its code (steps/sail.md 3f).
- Landfall → Landed: no row of risks.md is left open, and the user has added their lines to summary.md.

## The crew
Fresh agents with no memory of this conversation. Use one only at the moments below — each costs a full cold
start. Launch it with the Agent tool (general-purpose), its prompt = the agent file + the inputs it lists, never
the conversation. Show its report as is. Before settling, check each finding against what it cites (read the line, the plan
section): mark it confirmed, or wrong with the line that disproves it — a reviewer can be wrong, and a finding
applied unchecked can break what worked. Then settle the confirmed findings with the user in one batch
(steps/plot.md 2c).

| agent | when | file |
|---|---|---|
| researcher | Log or Study: an open question the documentation can settle — runs in the background | `agents/researcher.md` |
| route reviewer | Plot: before asking for the voyage's "approved" | `agents/route-reviewer.md` |
| shipwright | Sail: writes each waypoint's code; never commits | `agents/shipwright.md` |
| island reviewer | Sail: when every waypoint of an island is done | `agents/island-reviewer.md` |
| red team | 🏰 islands — Plot, on the design · Sail, on the code of 🌋 (irreversible) islands only | `agents/red-team.md` |
| landfall check | Landfall: before the summary | `agents/landfall-check.md` |

## The risk register
`risks.md` lists every risk that stays open once the code ships. Add a row the moment one appears, not at the end:
- an attacker profile moved to "does not hold against" (Plot 2b, or after the red team in 2g or 3h);
- a contingency or an open question accepted as a risk (Plot 2f, 2g);
- a review finding the user chose not to fix, a red-team attack marked `predates`, a security item sent to
  Sighted islands;
- a decision taken knowing its downside.
Before asking the user to accept a risk, say it in plain words: who, what they do, what it costs, what would catch
it. Update a row's status when a waypoint fixes it or an island guards it. Landfall walks it row by row (4b).

## The chart
`python3 <this skill>/scripts/map.py .claude/lodestar/<feature>/passage-plan.md [--transit]` draws the voyage.
Paste its output as is, in a code block, with no comment — never draw or re-align it yourself.
Show it every time the marker moves, and only then — the user finds their place on it, not in prose:
- on resume (0d) and when a session ends — no flag, the marker on the current block;
- when the marker moves to another block, or to another waypoint's block in Sail — no flag, before explaining it;
- on an island change — `--transit`, the marker on the route between the two islands.
The marker is the pin `📍` while the voyage is surveyed and charted (Stage: Log or Plot) and the boat `⛵` from Sail
on, while an island is studied as well as built. Write it on exactly one map line of the plan; the script reads either and draws the one the `Stage:` line calls for.

## Going back
When the user wants to revisit something already covered:
1. Run the chart with `--pick` and paste it as is. The user answers with a place and a reason, e.g. `2b code`
   (a number alone = the whole island). No reason given: ask it in one line.
2. Move the marker (`📍` or `⛵`) to that block and note where we were. Then act on the reason — read only what it needs:

| reason | when | what you do | what it leaves |
|---|---|---|---|
| theory | forgotten or not understood | reread the block's notes (archive.md if compacted); explain it differently from the first time; restate loop | the lexicon level, corrected; a second theory return to the same block → rewrite the block's notes with the user (plan, or archive.md if compacted) |
| code | how it was built | find the block's waypoint commits in the plan; show the key lines; teach what they rest on | nothing to change |
| decision | doubting a choice | show the decision row: options, choice, why. If the user wants to change it, list what depends on it first | confirmed, or reopened as a course change the user settles |
| problem | current work shows the block is wrong | check it; the fix becomes a new waypoint | a waypoint added, with its reason |
| link | how it connects to where we are | show the stretch of pipeline from that block to the current one | nothing to change |

3. Record it in the plan's Going back table: date · from · to · reason · outcome.
4. Before carrying on, say whether the outcome changes the route. When the user says to carry on, move the marker back
   to where we were.

## Keeping the fix current
A session can end without warning (crash, full context, closed window), so the fix is not left for the stop.
Write the fix from templates/log.md — what was done, exactly where we are, the next action, what waits on whom —
at an island change, at a stage change, and when the session ends. In between, the plan's ticks and commits are the
record. The first time in a session, prepend a new fix; after that, rewrite that same fix in place — one fix per session.
Why not per block: ticks and git already say where we are; a crash loses at most the narrative since the last
island change, which 0c rebuilds from the ground.

## Ending a session
Everything needed is here — do not open a step file. When the user signals a stop, update the session's fix
(Keeping the fix current) with exactly where we stopped, even mid-island or mid-waypoint. Check the marker sits on
that spot in the plan, then show the chart.
If log.md holds more than 5 fixes, move the oldest ones to archive.md.
