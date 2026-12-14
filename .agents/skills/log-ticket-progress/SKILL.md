---
name: log-ticket-progress
description: Draft or update an entry in the AI work log at the close of a ticket/PR, or at the end of a standalone research/design session that doesn't map to a ticket (AGENTS.md workflow item 6). Use when the user says "log this", "close out this ticket", or "wrap up the session", when a ticket's Status becomes Completed, or when a PR merges. Does not apply to routine commits mid-ticket — one entry per ticket/PR, not a changelog.
---

Paths below use the names in AGENTS.md's **Document paths** table.

## When this applies

- A ticket/PR ends: its ticket is marked `Completed`, the PR merges, or the user asks to log, close out, or wrap up.
- A standalone research or design session ends without a ticket.
- Not for routine commits mid-ticket, or merely because a file changed.

## Gather the inputs

- The ticket file and its current `Status` (in the Tickets folder, or the Completed tickets folder if already moved).
- `git log --oneline <merge-base>..HEAD` and `git diff --stat <merge-base>..HEAD` for the branch being closed out.
- The entry format and rules in the AI work log template. Follow that format exactly; don't invent a new one.
- The end of the AI work log: if an entry for this ticket/PR or session already exists (for example, a draft written mid-session), update it in place instead of adding a duplicate.

This is read-heavy summarizing. If your tool can delegate work to a subagent or background task, do so with a self-contained prompt covering the inputs above, and run it on the same model as the main session. The "Where the AI fell short" field needs real self-critique, and smaller models tend to under-report their own mistakes. Otherwise, do it inline.

## Draft the entry

- Use the template's field labels exactly. Name the tool and exact model ID in the **AI tool and model** field.
- Set **Status: Draft**. Only the owner changes it to Approved.
- **Where the AI fell short** must be genuinely self-critical. Draw on what the user corrected mid-session, not just what shipped cleanly.
- If an adversarial review happened in this ticket (AGENTS.md workflow item 7), don't repeat its `Reviewer & Tool Identification` subsection; note that one exists and where.

## Check whether other documents are now out of date

Check whether the charter (its scope, roadmap status, or resolved decisions) or any research note's status is now out of date given what this ticket delivered. If so, draft the specific **fact-only** edits. Reasoning never goes in those documents; it stays in the log entry.

## Apply and show the result

1. Add the entry at the bottom of the AI work log (or update it in place). Never rewrite other entries.
2. Apply any fact-only status edits to the charter or research notes.
3. Show the user the resulting diff. Entries are drafts until the owner approves them, so there's no need to ask permission before drafting, but don't hide the diff either.

## Constraints

- Only touch the AI work log, and fact-only status lines in the charter or research notes. Never ticket files or code.
- One entry per ticket/PR or session.
