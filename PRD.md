# PRD — Review Copilot
### A Claude-powered first-pass reviewer for pull requests

**Author:** Noah Poidevin
**Status:** Draft, portfolio case study (not a live product)
**Last updated:** 2026-08-17

---

## 1. Problem

Engineering teams lose real time to review latency, not review quality. A PR sits for hours or days waiting for a human reviewer's attention, and when the review finally happens, roughly a third of the comments are things a machine could have caught: a missing null check, an inconsistent naming convention, a function that quietly grew past 200 lines, a diff that touches a file with no test coverage.

That's not a reviewer-skill problem. It's an attention-allocation problem: senior engineers spend their scarce review time on mechanical checks instead of on the two or three comments per PR that actually require judgment — is this the right abstraction, does this interact badly with system X, is this the right trade-off.

Existing linters catch syntax and style. They don't catch "this function silently changes behavior for empty input" or "this matches a pattern that caused an incident in March." That's the gap.

## 2. Goal

Ship a bot that posts a **first-pass review comment** on every PR within 2 minutes of opening, so human reviewers start from "here's what's already been flagged" instead of a blank diff.

**Non-goals (explicitly out of scope for v1):**
- Auto-approving or auto-merging anything — this tool never gates a merge, only informs a human
- Full architectural review — v1 targets mechanical/pattern-level issues, not system design judgment
- Replacing human review — the goal is to compress it, not remove it

## 3. Users

- **Primary: the PR author.** Wants fast, actionable feedback before a human even looks — fixing an obvious issue pre-review is faster than a review round-trip.
- **Secondary: the human reviewer.** Wants to spend their limited attention on the 2-3 comments that actually require judgment, not on catching a missing test.
- **Tertiary: the eng manager.** Wants review latency down without adding headcount to the review rotation.

## 4. How it works (product flow)

1. PR opened or updated → webhook fires
2. Copilot pulls the diff, plus repo-specific context (a `REVIEW_GUIDE.md` the team maintains — house conventions, past-incident patterns, files that need extra scrutiny)
3. Claude reviews the diff against that context, not just general best practice
4. Posts **one** consolidated comment, categorized:
   - 🔴 Likely bug (e.g., off-by-one, unhandled null, resource not released)
   - 🟡 Convention/consistency (naming, structure, deviation from `REVIEW_GUIDE.md`)
   - 🔵 Coverage gap (touched file/function has no corresponding test change)
5. Each flagged item links to the exact line, with a one-line "why this matters" — not a wall of text
6. Author can react 👎 on any item — that feedback trains what "not useful, don't flag this pattern again" looks like for that repo

## 5. Why this is a product decision, not just a technical one

The tempting version of this is "run every PR through an LLM and post everything it finds." I'm explicitly not doing that, for one reason: **a bot that cries wolf gets muted within a week.** If the first three comments it posts are noise, the team adds a rule to ignore the bot, and the tool is dead — worse than useless, because now it's overhead with zero signal.

So the core product bet is **precision over recall**. v1 is tuned to flag fewer things with higher confidence, even if that means missing some real issues. The category system (🔴🟡🔵) exists so a team can mute a whole category ("we don't care about naming convention flags") without muting the bot entirely — that's a retention lever, not a nice-to-have.

The 👎 feedback loop is the second-most important decision: without a way for the tool to get *worse at annoying you* over time, precision degrades the moment the codebase evolves past what the initial tuning assumed.

## 6. Success metrics

| Metric | Target (90 days post-launch) | Why this metric |
|---|---|---|
| Time-to-first-human-comment | -30% | The actual latency problem being solved |
| 👎 rate on flagged items | < 15% | Precision proxy — if this creeps up, the bot is becoming noise |
| % of PRs where bot catches a real issue human would've caught later | > 40% | Confirms it's not just noise-with-good-optics |
| Teams that disable the bot within 30 days | < 10% | Retention — the real test of whether it earned trust |

**Explicitly not a success metric:** total number of comments posted. Optimizing for that directly rewards the noisy-bot failure mode described above.

## 7. Risks

- **Hallucinated bugs** — Claude flags something that isn't actually wrong. Mitigated by the confidence bar for 🔴 (bug) category being deliberately high, and by treating 👎 feedback as a hard signal to suppress that pattern.
- **Context window / cost blowup on large diffs** — a 3,000-line PR can't just be stuffed into one call. v1 chunks by file, reviews independently, then merges — cost scales with diff size, which needs to be visible to eng leadership before rollout, not discovered after the first bill.
- **Stale `REVIEW_GUIDE.md`** — if the team doesn't maintain the context doc, review quality silently degrades back toward generic-linter-level. This needs an owner, not just a file.
- **Alert fatigue (the central risk)** — covered in §5. This is the one failure mode that kills the product outright rather than just weakening it.

## 8. Rollout plan

1. **Pilot** — one team, opt-in, 2 weeks. Manual review of every flag against 👎 rate before expanding.
2. **Tune categories** — based on pilot 👎 data, adjust confidence thresholds per category before wider rollout.
3. **Opt-in expansion** — org-wide availability, teams enable per-repo. Never forced on.
4. **Revisit auto-behaviors** — only after 90 days of trust data would auto-approve-for-trivial-changes even enter scope discussion, and only for a narrowly defined change class (e.g., dependency version bumps with passing tests).

## 9. Open questions

- Does the 👎 signal get scoped per-repo or per-org? Per-repo is more precise but means every new repo starts from zero tuning.
- Should the bot comment inline per-issue or as one consolidated comment? Consolidated (current plan) is less noisy in the PR timeline but inline is more actionable per-issue — worth an A/B in the pilot.
- What's the right escalation if a team's 👎 rate crosses the 15% target — automatic category mute, or a conversation with that team first?
