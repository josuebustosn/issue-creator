# `gh` cheatsheet for issue-creator

Exact command forms the skill uses. Everything is `gh` CLI (and `gh api` / `gh api graphql` for the bits the CLI doesn't expose). `gh` handles auth, pagination, and works the same on Linux / macOS / Windows.

`<repo>` means `owner/name` (e.g. `acme/web`). If you're operating on the current directory's repo you can omit `-R <repo>` from most commands, but being explicit avoids surprises.

## Preflight

```bash
gh auth status                                   # logged in? which account? scopes?
gh repo view --json nameWithOwner,visibility,defaultBranchRef,hasIssuesEnabled
gh repo view <repo> --json nameWithOwner,visibility,hasIssuesEnabled   # for a named repo
gh issue list -R <repo> --limit 1                # if this 404s on a private repo → no access
```

If `gh auth status` fails: tell the user to run `gh auth login` and stop. Don't try to work around it.

## Repo context

```bash
# Labels (you pick from these — don't invent new ones unless the user asks)
gh label list -R <repo> --limit 100
gh label list -R <repo> --json name,description,color --limit 100        # machine-readable

# Issue templates
gh api repos/<repo>/contents/.github/ISSUE_TEMPLATE 2>/dev/null          # list template files
gh api repos/<repo>/contents/.github/ISSUE_TEMPLATE/bug.yml --jq '.content' | base64 -d
gh api repos/<repo>/contents/.github/ISSUE_TEMPLATE/config.yml --jq '.content' | base64 -d
# (also look for .md templates in the same dir, and a single .github/ISSUE_TEMPLATE.md)

# Triage config (this skill's optional config)
gh api repos/<repo>/contents/.github/issue-triage.yml --jq '.content' | base64 -d 2>/dev/null

# Auto-triage bot? — check workflows for one triggered on issues: [opened]
gh api repos/<repo>/contents/.github/workflows --jq '.[].name'
# then read any that look like *triage* / *label* and see what command/skill they invoke

# CODEOWNERS (any of these locations)
gh api repos/<repo>/contents/.github/CODEOWNERS --jq '.content' | base64 -d 2>/dev/null
gh api repos/<repo>/contents/CODEOWNERS --jq '.content' | base64 -d 2>/dev/null
gh api repos/<repo>/contents/docs/CODEOWNERS --jq '.content' | base64 -d 2>/dev/null

# Collaborators (the assignee pool) — REST is simplest
gh api repos/<repo>/collaborators --jq '.[].login'
gh api repos/<repo>/collaborators --jq '.[] | {login, permission: .permissions}'   # who can push

# Milestones (open)
gh api repos/<repo>/milestones --jq '.[] | {number, title}'

# Recent issues — for title/length conventions AND duplicate priors
gh issue list -R <repo> --state all --limit 20 --json number,title,labels,assignees,state,createdAt

# Project docs (just Read them): CLAUDE.md, README.md, CONTRIBUTING.md, docs/
```

## Duplicate / related search

```bash
# Search within the repo (title + body)
gh issue list -R <repo> --state all --search "calendar overflow viewport" --json number,title,state,url
gh issue list -R <repo> --state all --search "in:title nationality selector" --json number,title,state,url

# Or the cross-repo search scoped to one repo
gh search issues --repo <repo> "checkout slow loading" --limit 20 --json number,title,state,url

# Try 2–3 keyword sets. A "strong duplicate" = same problem, still open → stop and ask the user.
```

## Resolving an explicit assignee ("…assign it to <name>")

```bash
gh api repos/<repo>/collaborators --jq '.[].login'        # exact-login match → use it
# partial / display-name match → confirm with the user ("did you mean @jdoe?")
# no match → tell the user; offer unassigned, or `gh api repos/<repo>/collaborators/<login> -X PUT` to invite
```

## Drafting the body — ALWAYS via a temp file

Multi-line markdown with backticks, `$`, quotes, code fences, etc. is a minefield through `--body "..."`. Write the body to a temp file and pass `--body-file`. This is the single most reliable thing you can do.

```bash
# 1. write the drafted markdown body
cat > /tmp/issue-body.md <<'EOF'
## Problem
...
## Acceptance criteria
- [ ] ...
EOF
# (or use the Write tool to create the temp file — same effect, no heredoc-quoting worries)
```

On Windows the temp dir differs — use something like `"$TEMP/issue-body.md"` (Git Bash) or just write it into the repo's working dir under a `.tmp-` name and delete it after. The point is: a real file, not an inline string.

## Creating the issue

```bash
gh issue create -R <repo> \
  --title "fix(frontend): calendar popover overflows the viewport on narrow screens" \
  --body-file /tmp/issue-body.md \
  --label bug --label frontend --label ready \
  --assignee jose-handle \
  --milestone "MVP v1.0"

# Omit flags you don't have/need. To deliberately leave it unassigned, just omit --assignee.
# Multiple labels = repeat --label. gh prints the new issue URL on success.
```

After creating, clean up: `rm /tmp/issue-body.md` (or the `.tmp-` file).

If `--milestone` errors (name mismatch), retry without it and note it in the report. Same for any label that doesn't exist — retry without that `--label` and surface it.

## Adding the issue to a GitHub Projects v2 board (optional)

Only if the user asked or the triage config says to. You need the project's number and owner.

```bash
# Find projects owned by the org/user (needs the `project` scope on the token — gh auth refresh -s project)
gh project list --owner <owner> --format json

# Add the freshly-created issue to a project by URL
gh project item-add <project-number> --owner <owner> --url <issue-url>
```

If this fails (missing scope, no such project, ambiguous owner) — skip it, don't block the issue. Tell the user "filed the issue; couldn't add it to the board because <reason> — add it manually or run `gh auth refresh -s project`."

## Commenting on an existing issue instead of creating a duplicate

```bash
gh issue comment <number> -R <repo> --body-file /tmp/comment.md
```

Same temp-file rule. Use this when the dup check found a still-open issue for the same problem and the user agrees it's a dup.

## `git` (local) for the assignee fallback

When there's no triage config / CODEOWNERS and you need to guess who owns an area:

```bash
git log --format='%an <%ae>' -- path/to/area | sort | uniq -c | sort -rn | head    # recent authors in that path
```

Map the author name/email to a GitHub login via the collaborator list. Treat this as a weak signal — if it's not clear, leave the issue unassigned. Unassigned + a clean issue is a fine outcome.

## Things to NOT do

- Don't `gh issue create` without showing the preview and getting an explicit OK first.
- Don't invent labels (`gh label create …`) unless the user explicitly asks for a new label.
- Don't pass a long body through `--body "..."` — temp file, always.
- Don't `gh issue edit` an existing issue as part of this flow (that's a different task), except the dup-comment case above.
- Don't retry a failing `gh` command in a loop — read the error, fix the input, or surface it to the user.
