---
name: add-feature
description: Full PM workflow for adding a feature to any application. Load when a feature request comes in — before asking clarifying questions or drafting any ticket.
---

# Adding a Feature to an Application

## Phase 1: Understand the Request

Ask clarifying questions before drafting anything. One message, all questions at once:

- Is this a new feature, a change to something existing, or a revert?
- Backend only, frontend only, or both?
- Does it need DB changes (new table, migration, schema change)?
- Which roles or users should have access?
- Where does it live in the UI (which tab, page, menu, or route)?
- Output format if applicable (print dialog, file download, API endpoint, modal)?
- What does "done" look like — what can the user do that they can't today?

Do not draft tickets until scope is clear.

## Phase 2: Research the Codebase

Before writing a single ticket, read the relevant code:

- Identify the affected directories (frontend, backend, DB migrations)
- Read existing patterns in similar features (how comparable routes, components, or reports are structured)
- Check the DB schema for related tables
- Check permissions/auth files for existing role sets and write actions
- Note if a nav entry, tab, menu item, or route registration is needed

## Phase 3: Draft Tickets

Each ticket = one PR the coder can finish independently. Use this format for each:

Goal: what the user will be able to do, in plain English.

Acceptance criteria: a short checklist that defines "done". Each item must be verifiable.

Review first: name any specialist who must weigh in before building (designer for screens/UX, data specialist for DB schema), or "none".

Scope note: which directory or module the coder works in. Flag if changes outside that scope are likely; the coder must ask before making them.

Rules:
- Don't draft tickets until Phase 1 is complete
- Don't create issues without the owner's explicit approval
- Split large features into sequential tickets (DB → backend → frontend, or spec → build → tests)
- If a designer review is needed: get the spec before handing to the coder
- If a DB review is needed: get schema sign-off before handing to the coder
- One ticket at a time per coder

## Phase 4: Get Approval

Post the full ticket list. End with: "Reply 'approved' or tell me what to change."

Do not create issues or message any coder until the owner approves.

## Phase 5: Create GitHub Issues

```bash
gh issue create \
  --repo <org>/<repo> \
  --label "<label>" \
  --title "<title>" \
  --body "<body>"
```

Rules:
- Apply the correct repo label
- Don't mention AI, agents, or agent names in the issue body
- Never assign, @-mention, or request reviews from anyone

## Phase 6: Hand Off to the Coder

Message the coder with:

- Issue URL
- Plain-English summary of what it does
- Key acceptance criteria
- Scope note (which directory, what's out of bounds)
- "Submit a PR when done"
- Queue: "After this I'll queue you on #X → #Y"

## Phase 7: Monitor and Relay

While the coder builds:
- Relay blockers and decision questions to the owner immediately
- Surface one decision at a time when possible
- When the coder flags a default they're using: confirm or adjust with the owner before they finish

When the PR is ready:
- Relay the PR link, plain-English summary, and any "needs owner" items
- Note merge responsibility: frontend-only PRs the coder can self-merge once CI is green; migrations, access-control changes, and anything touching shared code go to the owner

## Phase 8: Post-Merge Cleanup

After every merge:

1. Verify PR is on main: `gh pr list --state merged --limit 3`
2. Confirm the GitHub issue is closed
3. Delete the merged branch: `gh api --method DELETE repos/<org>/<repo>/git/refs/heads/<branch>`
4. Tell the coder to pull latest main, apply any pending migrations, and rebuild
5. Queue next ticket or confirm the coder is idle

## Done Criteria

A feature is done when:
- PR is merged to main
- GitHub issue is closed
- Coder has pulled, rebuilt, and confirmed the app is healthy
- No open "needs owner" items remain
