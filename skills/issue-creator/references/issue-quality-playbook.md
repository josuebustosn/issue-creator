# Issue Quality Playbook

The structure and writing standards for a GitHub issue good enough that whoever picks it up — today or in six months — can act on it without a back-and-forth. Use this when the target repo has no issue template; use it as the quality bar even when it does.

This is distilled from how well-run engineering teams and mature OSS projects write issues (GitHub's own issue-writing guidance, Atlassian's bug-report standards, the contribution norms in projects like Rust, Kubernetes, and VS Code). The throughline: **an issue is a contract about a problem and its acceptance criteria — not a design doc, and not a brain dump.**

## Contents

- [The five things every good issue has](#the-five-things-every-good-issue-has)
- [Universal body structure](#universal-body-structure)
- [Per-type shapes](#per-type-shapes)
- [Writing the title](#writing-the-title)
- [Fact / hypothesis / question — keep them separate](#fact--hypothesis--question--keep-them-separate)
- [Acceptance criteria done right](#acceptance-criteria-done-right)
- [Severity and priority, conservatively](#severity-and-priority-conservatively)
- [Anti-patterns (the AI-slop checklist)](#anti-patterns-the-ai-slop-checklist)

## The five things every good issue has

1. **A precise title** — someone scanning 200 issues knows what this one is from the title alone.
2. **A problem statement that leads with *why it matters*** — the impact, then the symptom. "Users see $0.00 prices and abandon checkout" before "the price field renders empty".
3. **Evidence** — whatever makes the problem concrete and verifiable: repro steps, a log line, a screenshot, a `file:line` pointer. Real evidence, not a description of evidence.
4. **Acceptance criteria** — a short, checkable list of what "done" means. Without this, "done" is a matter of opinion and the issue never really closes.
5. **Scope clarity** — what this issue covers, and (when it'd otherwise be ambiguous) what it explicitly does *not*.

Everything else is optional and situational. A two-paragraph issue that has these five is better than a ten-section issue that buries them.

## Universal body structure

Use the sections that carry weight for *this* item; drop the rest. A typical bug uses most of them; a small chore might be three sentences and a checklist.

```markdown
## Problem
<1 short paragraph. Impact first, then the symptom. What's wrong and why we care.>

## What was reported
<The reporter's own description, lightly cleaned up. Their words, their framing.
If they gave a screenshot / video / log, reference it here.>

## What I found in the codebase
<Only facts you verified. Current behavior, the relevant files with line numbers,
how the pieces connect. If you couldn't localize it, say "not yet identified".
Do NOT put fixes here — describe what *is*, not what *should be*.>

## Steps to reproduce        ← bugs
1. …
2. …
<If the reporter didn't give steps and you can't infer them confidently:
"Repro steps: TBD — reported via quick capture, needs confirmation.">

## Expected vs. actual        ← bugs
- **Expected:** …
- **Actual:** …

## Hypothesis (unconfirmed)   ← optional, only if reasonably supported
<Your best guess at the cause, clearly hedged. "Likely…", "possibly…", "worth
checking…". This is a lead for the implementer, not a directive. Never phrase it
as "the fix is X".>

## Acceptance criteria
- [ ] <concrete, checkable outcome>
- [ ] <…>
- [ ] <regression guard if relevant — "X still works">

## Out of scope               ← only when it'd otherwise be unclear
- <thing people might assume is included but isn't>

## Related
- #NN — <relationship: "depends on", "complements", "follow-up of">

## Open questions
- <genuine unknowns: missing repro, ambiguous scope, a decision the owner must make>
```

### Notes on each section

- **Problem** — if you can't articulate the impact, the issue may not be worth filing yet. "It's a bit ugly" is weak; "the misaligned header makes the date picker look broken, users hesitate to use it" is a problem.
- **What was reported vs. What I found** — keeping these apart is the single biggest anti-slop move. The reporter's claim and your verified observations are different epistemic categories; conflating them is how wrong "facts" end up in issues.
- **Steps to reproduce** — for UI bugs include the route/page and the viewport/device if it matters. For backend bugs include the request (endpoint, payload shape — *redacted*) and what came back. Never invent steps. "TBD — needs confirmation" is an honest, useful state.
- **Hypothesis** — optional. Include it only when the code actually points somewhere; omit it rather than guess. Always hedged, always framed as "a place to start", never as the solution.
- **Acceptance criteria** — see the dedicated section below. This is non-negotiable for anything non-trivial.
- **Out of scope / Related / Open questions** — include only when they prevent a real misunderstanding. Empty "Related: none" sections are noise.

## Per-type shapes

Adapt the universal structure per item type. The repo's own template (if any) wins over these — these are the fallback.

- **Bug** — Problem, What was reported, What I found (with `file:line`), Steps to reproduce, Expected vs. actual, Hypothesis (optional), Acceptance criteria, Open questions. Severity matters here — assess it conservatively.
- **Feature / enhancement** — Problem (the user/team need it solves — *not* "it'd be cool"), What exists today (the current behavior, with pointers), Proposed outcome (what the user should be able to do — describe the *capability*, not the implementation), Acceptance criteria, Out of scope, Open questions (the design decisions left to the implementer). Don't ship a design here unless the user explicitly provided one — and if they did, mark it as "the reporter's proposed approach", still not a mandate.
- **Chore / refactor / tech debt** — Problem (why it bites us — slows changes, risks bugs, blocks something), Scope (which files/modules, with pointers), Acceptance criteria (often "behavior unchanged; X is now Y"), Out of scope (very important here — refactors creep). Keep these tight.
- **Infra / ops / vendor** — Problem (what risk/cost/limitation), Current state (how it works now), Desired state, Acceptance criteria, Open questions (who owns it, dependencies, cost). Often no `file:line` — that's fine.
- **Security** — be careful. If the repo has a security policy / private reporting, route there instead of a public issue. If a public issue is appropriate: Problem (the exposure, factually, without a working exploit), Affected area (pointers), Acceptance criteria (what "mitigated" means), and a note on disclosure sensitivity. Don't post exploit code.
- **Spike / research** — Question to answer, Why we need the answer (the decision it unblocks), What "done" looks like (a recommendation? a prototype? a doc?), Timebox if the user gave one, Open questions.

## Writing the title

- **Match the repo's convention.** Conventional-commit style (`fix(area): …`, `feat(area): …`, `chore(area): …`)? Bracketed type (`[Bug] …`)? Plain sentence? Look at recent issues and copy it.
- **Specific, not generic.** "Calendar bug" → "Calendar popover overflows the viewport on screens < 360px". "Slow page" → "Checkout page TTI is ~6s due to unbatched provider calls" (only if you verified the cause; otherwise "Checkout page takes ~6s to become interactive").
- **Under ~70 characters** so it doesn't truncate in lists.
- **No vague intensifiers** ("major", "critical") in the title unless the repo does that — severity is a label, not title text.
- **One issue, one title.** If the title needs an "and", it's probably two issues.

## Fact / hypothesis / question — keep them separate

This is the discipline that keeps issues trustworthy:

- **Fact (reported):** what the user told you. Attribute it ("reported: when searching CCS-MAD the price shows $0.00"). Don't upgrade it to a verified fact.
- **Fact (observed):** what you verified in the repo or by reproducing. Cite it (`quote_engine.py:142`, or "reproduced on `main` at commit abc123").
- **Hypothesis:** your inference about the cause. Hedged. Labeled. "Likely the price isn't being parsed when the provider returns it as a string — see `parsers/sabre.py:67` — needs confirming."
- **Question:** what nobody knows yet. "Does this affect all routes or just MAD?" "Is $0.00 a parse failure or a genuinely-free fare edge case?"

A reader must be able to tell, at a glance, which category each statement is in. When in doubt, downgrade — call a thing a hypothesis rather than a fact.

## Acceptance criteria done right

Acceptance criteria turn "fix the bug" into something you can verify is done. Good ones are:

- **Outcome-focused, not task-focused.** "Prices render the correct amount for string-typed provider responses" — not "edit the parser". The *how* is the implementer's call.
- **Checkable.** Each line is something you can demonstrably tick or not tick. "Better UX" is not checkable; "the date picker stays within the viewport at 320px width" is.
- **Conservative in number.** 2–5 lines for most issues. If you need ten, the issue is probably too big — split it.
- **Include a regression guard when the change is risky.** "Existing CCS-MIA search still returns results."
- **Honest about unknowns.** If part of "done" can't be pinned down yet, that's an open question, not a fake criterion.

For a feature, acceptance criteria are the user-visible capability ("a logged-in user can see their last 10 searches on the dashboard"), plus edge cases worth calling out, plus a perf/quality bar if one matters.

## Severity and priority, conservatively

- Use the repo's labels. Common scales: `urgent`/normal, or `P0`/`P1`/`P2`/`P3`, or `critical`/`high`/`medium`/`low`.
- **Default to normal.** Reserve the top level for: production is affected, users are blocked, data integrity / security is at risk, or a hard deadline depends on it.
- If the reporter said "urgent", respect it — but if your repo findings suggest it's actually cosmetic, note that in the issue ("reporter flagged as urgent; appears to be cosmetic with a workaround — recommend re-triage") and let a human decide.
- Don't sandbag either — a genuine production bug shouldn't be filed as a quiet `P3`.

## Anti-patterns (the AI-slop checklist)

Before finalizing an issue, make sure it does **none** of these:

- ❌ **Invented reproduction steps.** If the user didn't give them and you can't infer them confidently, write "TBD — needs confirmation". Don't make up a plausible-sounding sequence.
- ❌ **Fabricated severity.** Don't slap `urgent` on something to seem thorough, or `P3` on something serious.
- ❌ **Unverified file references.** Never write `foo.ts:42` unless you opened `foo.ts` and line 42 is what you say it is.
- ❌ **Prescribing the solution.** The issue says what's wrong and what "done" means. It does not say "change line 88 to `max-width: 100%`". Hypotheses are fine; mandates aren't.
- ❌ **Boilerplate the repo doesn't use.** If the repo's issues are four sentences, don't file a fifteen-section essay. Match the local norm.
- ❌ **Hype / editorializing.** "This is a great idea that will really improve the product!" — no. Describe; don't sell.
- ❌ **Burying the lede.** Impact and the core problem go first, not after three paragraphs of context.
- ❌ **Conflating reporter claims with verified facts.** Keep "what was reported" and "what I found" in separate sections.
- ❌ **One issue trying to be three.** Split multi-faceted dumps; don't file a mega-issue.
- ❌ **Empty filler sections.** "Related: none." "Out of scope: N/A." Delete them.
- ❌ **Restating the title as the body.** The body must add information the title doesn't.
- ❌ **Leaking secrets / private data** into a public repo. Redact before posting; ask if unsure.

If an issue is short because the item is small and you genuinely don't have more verified information — that's correct, not lazy. Honesty about what's known beats padding.
