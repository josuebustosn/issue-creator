# `.github/issue-triage.yml` — format

An **optional** repo-level config that tells `issue-creator` (and, if you wire it up, an auto-triage bot) how this repo wants issues shaped and routed: working language, title style, areas → labels → owners, special routing, defaults.

**If this file is absent, the skill still works** — it falls back to CODEOWNERS, the collaborator list, recent-issue patterns, and `git log` authorship, and when it can't confidently assign, it leaves the issue unassigned and lets a human (or a triage bot) pick it up. The config just makes the routing precise instead of inferred.

Put it at `.github/issue-triage.yml` (also accepted: `.github/issue-triage.yaml`). Every field is optional; sane defaults apply.

## Schema

```yaml
# Language the skill writes issues in for this repo. Default: detected from recent issues / README, else "en".
language: es                          # es | en | pt | fr | ...

# Title convention the skill matches. Default: detected from recent issues, else "plain".
title_style: conventional-commits     # conventional-commits → "fix(area): ...", "feat(area): ..."
                                      # bracketed            → "[Bug] ...", "[Feature] ..."
                                      # plain                → "Sentence-style descriptive title"

# OPTIONAL label-name map. Only needed if your label names aren't the obvious ones — the skill
# already matches bug→bug, feature→feature/enhancement, etc. heuristically. Omit any line whose
# label your repo doesn't have; the skill just won't apply that category.
labels:
  type:
    bug: bug
    feature: mejora                   # e.g. this repo calls features "mejora"
    chore: chore
    docs: docs
    infra: infra
    security: security
  state:
    ready: ready                      # applied when the issue genuinely has enough to start
    blocked: blocked
    needs_triage: needs-triage        # set "" or omit → skill leaves it unassigned instead
  priority:
    urgent: urgente                   # the name of your "top severity" label
                                      # (no entry for "normal" — normal = no priority label)

# Areas. For each: how to recognize it (paths + keywords), the label to apply, and who owns it.
# The skill matches an issue to an area via its code pointers (paths) and the input text (keywords).
areas:
  - name: backend
    label: backend
    paths: ["backend/**", "core/**", "scripts/**", "*.py"]
    keywords: ["KIU", "Sabre", "FastAPI", "quote engine", "rate limit", "payment", "Supabase", "psycopg2"]
    owners: [alfonso-handle, alejandro-handle]   # skill picks one (round-robins / load-balances)
  - name: frontend
    label: frontend
    paths: ["frontend/**", "apps/**", "packages/**", "*.tsx", "*.ts"]
    keywords: ["Next.js", "React", "Tailwind", "checkout", "search form", "calendar", "monorepo", "UI", "UX"]
    owners: [jose-handle]
  - name: infra
    label: infra
    paths: [".github/**", "Dockerfile*", "docker-compose*.yml", "**/Dockerfile"]
    keywords: ["Docker", "CI", "CD", "GitHub Actions", "deploy", "Railway", "Vercel", "workflow"]
    owners: [cto-handle]

# Routing that overrides area-based assignment for specific kinds of work.
# Matched by keyword (in the input text or issue body) or by label. First match wins.
special_routing:
  - login: cto-handle
    assign: true                      # true → make them the assignee; false → just @-mention them
    when:
      keywords: ["auto-revival", "auto-revive", "self-heal", "session pool", "quote_engine", "load balanc"]
      labels: []                      # e.g. ["security"] to route all security issues here
    note: "Owns the crown-jewel business logic — KIU scraper self-heal, the quote engine."
  # You can also use this to model "the CTO takes the riskiest UX calls":
  - login: cto-handle
    assign: true
    when:
      keywords: ["redesign", "checkout flow", "onboarding flow", "pricing display"]
    note: "High-stakes UX decisions."

# People to keep in the loop but never assign implementation work to.
non_implementers:
  - login: pmo-handle
    role: "PMO / QA"
    cc_when:                          # @-mention them in the issue (don't assign) when these match
      keywords: ["roadmap", "prioritization", "priorización", "QA", "test plan", "staging", "release", "milestone"]
    note: "Owns prioritization, QA, and staging verification. Tag, don't assign."

# Defaults.
defaults:
  state_label: ready                  # which state label to add when the issue is actionable ("" = none)
  milestone: ""                       # "" = don't set one unless the user asks; or e.g. "MVP v1.0"
  project: ""                         # "" = don't add to a project; or "owner/number", e.g. "acme/7"

# Does this repo have an auto-triage bot (a workflow on `issues: [opened]` that labels/assigns)?
# If true, the skill still proposes labels/assignee in the preview but notes the bot will refine them,
# and may leave the assignee to the bot if it's not confident.
auto_triage_bot: false
```

## How the skill uses it

- **language / title_style** — straight overrides for how the issue text is written.
- **labels** — translates the skill's abstract categories (`bug`, `feature`, `area:backend`, `urgent`, …) into this repo's actual label names. Without the map, the skill matches by common names; with it, no ambiguity.
- **areas** — the skill figures out which area an issue belongs to by intersecting (a) the `file:line` pointers it found during code localization with each area's `paths`, and (b) the input text with each area's `keywords`. The matched area contributes its `label` and an `owner` (picked from `owners` — the skill round-robins or balances by current open-issue load when it can see it).
- **special_routing** — checked before area-based assignment. If a `when` clause matches, that person becomes the assignee (`assign: true`) or gets @-mentioned (`assign: false`), and the `note` is worth surfacing in the preview so the user understands why.
- **non_implementers** — these people are never assigned as implementers. When a `cc_when` clause matches, they get an @-mention in the issue body (e.g., "cc @pmo-handle — prioritization") so they see it without owning the code.
- **defaults** — applied unless the user's instruction or the issue's nature says otherwise.
- **auto_triage_bot** — see the dedicated handling above.

## Precedence

When sources disagree, the skill resolves in this order (highest wins):

1. The user's explicit instruction in the request ("assign it to @x", "label it urgent", "milestone v2").
2. `special_routing` matches in this config.
3. The matched `area`'s `label` + `owners`.
4. `CODEOWNERS` for the touched paths.
5. Recent-issue patterns / `git log` authorship for the touched area.
6. Fallback: type+area labels only, **no assignee**, plus the `needs_triage` state label (or none) — let a human / the bot decide.

If an explicit user instruction can't be honored (the assignee isn't a collaborator, the label doesn't exist), the skill surfaces that in the preview and offers the nearest valid option rather than silently dropping it.

## Keeping a bot and the skill in sync

If your repo has an auto-triage bot (a GitHub Action that runs a triage prompt on new issues), point *both* the bot and this skill at this same file. That way the assignment rules — who owns what, who never gets code, the special routing — live in one place. When the team changes, you edit `.github/issue-triage.yml` and both stay correct. (See `examples/issue-triage.example.yml` in this repo for a filled-in starting point.)
