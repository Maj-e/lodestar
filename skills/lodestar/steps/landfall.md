# 4. Landfall — close the voyage

### 4a. Check
Send the landfall check (SKILL.md, The crew) with: the heading and "done when" lines, the scope table, the project
rules' full-suite command, the full diff range, and the docs page if one was written. Show its report as is.
A failure becomes a waypoint: set `Stage: Sail` and fix it there. A suite failure that is already in the fix's
inherited red is reported as such, not as a failure of the voyage.
A voyage with a 🏰 island: when a security scanner is installed (for instance the `claude-security` plugin's scan
of changes), offer it on the full diff — it hunts classic code flaws, where the red team attacks the threat
model. It runs only on the user's word: it costs time and tokens.

### 4b. Risks
Walk risks.md with the user, row by row, each said in plain words (who, what they do, what it costs, what would
catch it). Every row still `open` ends as: fixed (a waypoint: set `Stage: Sail`) · accepted (by whom, today) ·
deferred to a new
request. No row stays open.

### 4c. Sighted islands
Hand over the list for the user to decide, item by item: new request · drop. A security item kept off the voyage
also gets its row in risks.md.

### 4d. Summary
Three lines per island: what it does · why · what is dangerous. At `Pace: deep` the user writes them — do not hand
over empty lines: recall each island's theme in one line, then a real question per line, worded for that island.
At code or fast, draft them yourself from the voyage, marked *drafted*; the user corrects them.
Write `summary.md` from templates/summary.md — how the voyage went, not how the system works (that is the docs'
job): heading, islands and their three lines, decisions with the options set aside and why, the risks left open (accepted
or deferred, with who decided), course changes, the going-back table, concepts learnt (from the plan's Lexicon for
this voyage). Then ask the user for their own lines. Gate: no landing without them — at code or fast, the user may waive
them in so many words: write `waived by the user` under the heading.

### 4e. Compact
Append passage-plan.md and log.md to archive.md, under a heading with today's date, then delete them.
The folder keeps summary.md, code-recap.md, risks.md, archive.md and research/ — the lexicon's `where` pointers still resolve.

### 4f. Git
Offer what the project rules' Git section says (pull request · local merge · keep the branch). Nothing is pushed,
merged or deleted without the user's word for that exact action.

Set `Stage: Landed` on the first line of summary.md. The voyage now shows last in the sea.
