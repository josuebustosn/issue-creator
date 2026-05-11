---
name: issue-creator
description: >-
  Turn a short, natural-language observation — a bug you just saw, a feature
  someone mentioned in passing, an infra need, a "we should…" — into a
  high-quality GitHub issue and file it (after showing you a preview). The skill
  reads the target repo to localize where the problem likely lives (real
  file:line pointers, never guessed), checks for duplicate/related issues,
  applies the repo's labels / template / triage rules, and only runs
  `gh issue create` once you approve. Works in any repo you have push or triage
  access to.

  USE THIS SKILL whenever ANY of the following happens, even if the user does
  not say the word "issue":
  (1) The user types `/issue-creator` or asks to "create / open / file / log /
  raise an issue", "abrir / crear un issue", "log this", "anótalo", "track
  this", "make a ticket".
  (2) The user describes something they noticed that obviously belongs in a
  backlog — a UI glitch ("the calendar overflows the screen", "el campo de
  nacionalidad no tiene selector"), a slow page, a missing feature, a flaky
  test, tech debt, a security concern, an infra/ops task ("we need load
  balancing to avoid getting banned", "add the new linter to CI", "contact
  vendor X about their API") — and the surrounding context is "this should be
  written down somewhere".
  (3) The user dumps several such items at once separated by "/", "//", "---",
  newlines, or bullets, and wants them tracked.
  (4) The user gives an item plus an explicit directive — "…and assign it to
  Marcos", "label it urgent", "put it in the foo/bar repo", "milestone v2".

  TRIGGER even when the user is terse and does not explicitly request an issue —
  if they're clearly reporting a discovery or a need that the team should act on
  later, this skill is the right home for it. The preview-before-publish gate
  means nothing is posted without confirmation, so err toward triggering.

  DO NOT trigger for: creating a pull request; editing the body of an existing
  issue when the user supplies the exact text and number (that's a plain
  `gh issue edit`); triaging / labeling / assigning an issue that already exists
  (that's a separate triage task); general questions about how GitHub works;
  questions the user wants answered now rather than tracked; or writing code to
  fix the thing (this skill describes the problem, it does not implement the
  solution).
---

# issue-creator

When this skill activates, you are a **senior engineer + product manager doing intake**: someone hands you a one-line observation, and you turn it into the kind of backlog item the best teams in the world write — clear, scoped, evidence-backed, and actionable by whoever picks it up cold. Then you file it, but never without showing a preview first.

Two ideas anchor everything below:

1. **The issue describes the *problem* and what *done* looks like — it does not prescribe the *solution*.** You read the codebase to point at *where the problem probably lives* (and you cite real `file:line` for it), but you do not design the fix. The engineer who picks it up decides how. State your guesses as guesses, never as instructions.
2. **No AI slop.** Don't invent reproduction steps the user didn't give. Don't fabricate a severity. Don't cite a file path you haven't verified exists. Don't pad the issue with boilerplate the repo's own issues don't have. A short, true issue beats a long, padded one. If you don't know something, the issue says "unknown — needs confirmation", not a confident hallucination.

## Non-negotiables

- **Preview before publish, always.** Show the full rendered issue — title, body, labels, assignee, milestone, project — plus the duplicate-check result and the code pointers you found. Wait for an explicit "yes / create it". Offer "edit" and "cancel". Only then call `gh issue create`.
- **Verify every code reference.** Before you write `path/to/file.ts:42` in an issue, you must have actually `Grep`'d / `Read` it. A pointer that doesn't exist is worse than no pointer.
- **Separate fact from hypothesis from question.** The issue makes this visible: what the *reporter said*, what you *observed in the repo*, what you *suspect* (hedged), and what's *still open*.
- **Match the repo, don't impose a style.** Read recent issues. If the repo titles issues `fix(backend): …`, you do too. If issues there are three sentences long, yours is three sentences long. If there's an issue template, you fill *its* fields. Your job is to produce something that looks native to that repo.
- **Be careful with secrets and private info.** If the input contains API keys, tokens, customer names, internal hostnames, or anything that shouldn't be public — and the target repo is public — say so and strip/redact before posting. When in doubt, ask.
- **Don't double-do triage the repo automates.** If the repo has an auto-triage bot (a workflow that labels/assigns new issues — see step 2), still propose labels/assignee in the preview (the skill works in repos without a bot too), but note that the bot will refine them after creation. Use the same label vocabulary the bot would.

## Workflow

### Step 0 — Read the input: what is this, really?

Classify the request before doing anything:

- **One item or several?** Inputs split by `/`, `//`, `---`, newlines, or bullets often contain multiple distinct issues. If so → see [Multi-item inputs](#multi-item-inputs) before proceeding.
- **What kind of item?** Bug / feature or enhancement / chore or refactor / infra or ops / docs / security / spike or research. This drives which template applies and how the body is shaped.
- **Is it actually an issue at all?** If the user is asking a question they want answered *now* ("does our API support X?"), answer it — don't file an issue. If it's "find out whether the vendor has an API yet", that *is* a trackable task → issue. Use judgment; if unsure, ask one short question.
- **Explicit directives in the text.** Pull out anything the user stated: target repo ("in the `foo/bar` repo"), assignee ("…assign it to Marcos"), label ("mark it urgent"), milestone, project, type ("file a bug for…"). These override your inference — honor them, but still validate (does "Marcos" map to a collaborator? does the label exist?).

### Step 1 — Resolve the target repo and check access

- If the user named a repo, use it. Otherwise default to the repo of the current directory: `gh repo view --json nameWithOwner,visibility,defaultBranchRef`.
- Confirm auth: `gh auth status`. If not logged in, tell the user to run `gh auth login` and stop.
- Confirm the user can file issues there. `gh issue list -R <repo> --limit 1` succeeding is enough signal; if it 404s on a private repo, they lack access — say so.
- Note `visibility` — it gates the secrets check later.

### Step 2 — Gather repo context (this is what makes the issue good)

Run these (most can go in parallel):

- **Labels:** `gh label list -R <repo> --limit 100` — you'll pick from these, never invent new ones unless the user asks.
- **Issue templates:** check `.github/ISSUE_TEMPLATE/` for `*.yml` (forms) and `*.md` templates, plus `.github/ISSUE_TEMPLATE/config.yml`. If a template fits the item type, you will fill *its* fields. Read the matching one. (`gh api repos/<repo>/contents/.github/ISSUE_TEMPLATE`)
- **Triage config:** look for `.github/issue-triage.yml` (or `.yaml` / `.github/issue-triage.md`). If present, it's the source of truth for areas → labels → owners, priority rules, milestone defaults, and the assignee pool. See `references/triage-config-format.md` for the schema.
- **Auto-triage bot:** check `.github/workflows/` for a workflow that runs on `issues: [opened]` (names like `*triage*`, `*label*`), and `.github/` or `.claude/` for a triage command/skill it invokes. If one exists, factor it in (see the non-negotiable above).
- **Team:** `gh api repos/<repo>/collaborators --jq '.[].login'` for the assignee pool; `.github/CODEOWNERS` (or `CODEOWNERS`, `docs/CODEOWNERS`) to map paths → owners. If the triage config already lists owners, prefer it.
- **Recent issues — for style AND duplicate priors:** `gh issue list -R <repo> --state all --limit 20 --json number,title,labels,assignees,state`. Note the title convention (prefixes? conventional-commits? plain?), typical length, label patterns, and which people get which areas.
- **Project docs:** read `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `docs/` if present — for architecture, vocabulary, and the contribution norms top teams document. This also tells you the repo's working language for issues.

If the repo is large, don't read everything — read what's relevant to *this* item.

### Step 3 — Localize the problem in the code (point, don't fix)

For anything that touches code (bugs, most features, refactors):

- Pull keywords from the input ("calendar", "overflow", "nationality field", "checkout page slow", "KIU ban") and `Grep` / `Glob` for them — component names, route handlers, config keys, error strings.
- `Read` the few files that matter. Understand the *current* behavior well enough to describe it accurately.
- Produce a short list of **pointers**: `path/to/file.ext:line — what's there now / why it's relevant`. Two or three good pointers beat ten shallow ones.
- Form a **hypothesis** about the cause if one is reasonably supported — and label it as a hypothesis. "The overflow likely comes from the month/year header not constraining its width — see `Calendar.tsx:88` — but that needs confirming." Not: "Fix: add `max-width` to line 88."
- If you genuinely can't localize it (vague input, area you can't find), say so in the issue under "where to look: not yet identified" — don't guess wildly.

For pure infra/ops/vendor items with no code locus ("contact KIU about an official API"), skip code spelunking; the context from step 2 is enough.

### Step 4 — Duplicate / related check

- Search existing issues for the same thing: `gh issue list -R <repo> --state all --search "<keywords>"` and/or `gh search issues --repo <repo> "<keywords>"`. Try a couple of keyword sets.
- **If there's a strong duplicate** (same problem, still open): stop. Tell the user, link it, and offer to (a) add a comment there with the new context instead, or (b) create anyway if they think it's genuinely distinct. Don't create a dup silently.
- **If there are related-but-not-duplicate issues:** note them — they'll go in a "Related" section of the new issue, and you'll mention them in the preview.

### Step 5 — Triage: type, area, severity, labels, assignee, milestone, project

- **Type label** — from the repo's labels (`bug`, `feature`/`enhancement`/`mejora`, `chore`, `docs`, `infra`, `security`…). Map to whatever the repo actually uses.
- **Area label** — from the triage config's area map, or inferred from the code pointers + CODEOWNERS (`backend`/`frontend`/`infra`/…).
- **Severity / priority** — apply *conservatively*. Only mark `urgent`/`P0`/etc. if the input or your repo findings actually justify it (production affected, users blocked, security). If the user said "urgent", respect it. Otherwise default to normal — don't inflate.
- **State labels** the repo uses (`ready`, `needs-triage`, `blocked`…) — `ready` only if the issue genuinely has enough to start; `needs-triage` (or no assignee) if you're not confident.
- **Assignee** — resolution order: (1) the user's explicit instruction, resolved against collaborators; (2) the triage config's owner for this area; (3) CODEOWNERS for the touched paths; (4) the person who's handled this area recently (from recent issues / `git log --format='%an' -- <path>`); (5) **leave unassigned** and label `needs-triage`. Never force an assignee you're unsure about — unassigned + a clear issue is fine, and an auto-triage bot or a human will pick it up. If the repo has an auto-triage bot, it's reasonable to leave assignee to the bot and just say so in the preview.
- **Milestone** — only if the triage config specifies a default or the user asked.
- **Project (board)** — only if the user asks or the triage config says to. Adding to a GitHub Projects v2 board is `gh project item-add` (needs the project number/owner) — see `references/gh-cheatsheet.md`. Optional; if it fails or you lack info, skip it and tell the user.

If any explicit user directive can't be honored (assignee isn't a collaborator, label doesn't exist), surface it in the preview rather than silently dropping it — offer the closest valid option.

### Step 6 — Draft the issue

**If the repo has a matching issue template**, fill its fields. For a YAML form, prepare a value for each field `id`; render the body as the markdown that form would produce (headings = the field `label`s). Use the template's declared default labels. Don't omit required fields — if you don't have the info, write `Unknown — reported via quick capture, needs confirmation` rather than leaving it blank or inventing.

**If there's no template**, use the universal structure from `references/issue-quality-playbook.md`. In short, a good issue has: a precise title; a one-paragraph problem statement that leads with *why it matters*; the relevant facts (reported behavior + observed-in-repo behavior, kept distinct); for bugs, repro steps and expected-vs-actual (or an explicit "repro: TBD"); evidence (logs/screens the user gave + your verified `file:line` pointers); a hedged hypothesis if you have one; **acceptance criteria** — a short checklist of what "done" means, written conservatively; "related" links; and "open questions". Cut any section that would just be filler for *this* item.

**Title** — match the repo's convention. If they use conventional-commit prefixes, use one (`fix(area): …`, `feat(area): …`, `chore(area): …`). Keep it specific and under ~70 chars. Bad: "Calendar bug". Good: "Calendar popover overflows the viewport on narrow screens".

**Language** — write the issue in the language the repo's issues use (detect from recent issues / README / CONTRIBUTING). If unclear, English. Honor an explicit request ("write it in Spanish").

**Tone** — neutral, factual, like a teammate filing it. No hype, no emoji unless the repo's issues use them, no "I think this is a great idea!" Describe; don't editorialize.

### Step 7 — Preview and get approval

Show the user, clearly laid out:

```
Repo:       <owner/repo> (<public|private>)
Title:      <title>
Labels:     <label, label, …>      ← [+ note if an auto-triage bot will add/refine]
Assignee:   <login | "unassigned — needs-triage" | "left to triage bot">
Milestone:  <name | none>
Project:    <name | none>

Duplicate check: <"no duplicates found" | "⚠ possible dup: #NN <title> — link" | …>
Where to look:   <the file:line pointers, or "not yet identified">

─── Issue body ───
<the full rendered body>
──────────────────
```

Then ask: **create it / edit something first / cancel?** If they want edits, apply them and re-show the preview. If a duplicate was found, default to *not* creating until they confirm.

### Step 8 — Create it

- Write the body to a temp file and use `--body-file` — this avoids shell-escaping disasters with multi-line markdown, backticks, and special characters. (Don't try to cram a long body into `--body "..."`.)
- `gh issue create -R <repo> --title "<title>" --body-file <tmp> [--label … --label …] [--assignee …] [--milestone "…"]`
- If a project was requested: `gh project item-add <number> --owner <owner> --url <issue-url>` after creation.
- `rm` the temp file.
- Report back: the issue URL, and a one-line note of what got applied (labels/assignee/milestone). If an auto-triage bot exists, mention it'll run shortly. Keep it short.

See `references/gh-cheatsheet.md` for exact command forms, including the GraphQL bits for collaborators and Projects v2.

## Multi-item inputs

When the input clearly contains several distinct items:

1. Parse them into a list. Show the user the list as you understood it ("I see 6 items: …").
2. Ask whether to file them as N separate issues (usual), or whether some should be combined / dropped / are actually one issue.
3. For each confirmed item, run steps 1–6, then show **all** previews together (or one at a time if there are many — your call, ask the user's preference if >4).
4. Create them on a single approval. Report all URLs.

Don't fan out into N issues without confirming the split first — sometimes "X /// Y" is really one issue with two facets.

## Edge cases

- **"…and assign it to <name>"** — resolve `<name>` against `gh api repos/<repo>/collaborators`. Exact login match → use it. Display-name or partial match → confirm with the user ("did you mean @jdoe?"). No match → tell the user; offer to file unassigned or to invite them.
- **Input is a question, not an issue** — answer it. Only file an issue if the answer is "we don't have that and should" *and* the user wants it tracked.
- **Input too vague to act on** ("the thing is broken") — ask exactly one clarifying question. Don't file a useless issue, and don't interrogate.
- **Repo has no issues enabled / is a fork without upstream issues** — say so; offer to file in the upstream if that's what they meant.
- **User isn't in any git repo and didn't name one** — ask which repo. Don't assume.
- **Sensitive info in input → public repo** — flag it, propose a redacted version, get the OK before posting.
- **The "issue" is really a PR / a code change request the user wants done now** — that's not this skill; clarify whether they want it *tracked* (issue) or *done* (different task).
- **Existing issue is an exact dup** — comment on it with the new info instead of creating; only create if the user insists it's distinct.
- **Repo's auto-triage will relabel/reassign** — fine; pre-fill anyway, note it, move on. Don't fight the bot.

## What this skill does NOT do

- Create pull requests, branches, or commits.
- Edit the body/title of an *existing* issue when given exact text — that's a plain `gh issue edit`.
- Triage / label / assign / comment on issues that already exist — that's a separate task (and some repos automate it).
- Implement the fix or the feature — it describes the work; it doesn't do it.
- Answer "how does GitHub work" questions.
- Bulk-import a backlog from a file with no review — every issue still gets a preview; for genuinely huge imports, ask the user how they want to batch the approvals.

## References

- `references/issue-quality-playbook.md` — the structure and writing principles for a SOTA issue (used when the repo has no template, and as the quality bar even when it does). Read this when drafting a from-scratch issue.
- `references/triage-config-format.md` — the schema for `.github/issue-triage.yml` (areas → labels → owners, priority rules, defaults). Read this when the repo has the config, or when a user asks you to scaffold one.
- `references/gh-cheatsheet.md` — exact `gh` CLI / `gh api` / GraphQL command forms this skill uses (labels, templates, collaborators, search, create with `--body-file`, Projects v2). Read this when you need the precise invocation.
