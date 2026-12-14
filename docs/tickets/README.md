# Tickets

A ticket is the record of one bounded change being planned, reviewed, implemented and verified. It does not replace the charter, which says what is true about the whole project now.

## Files

- **Name:** `NNNN-short-title.md`, numbered in sequence; never reuse a number. The `start-ticket` skill creates tickets from [`templates/ticket-template.md`](../../templates/ticket-template.md).
- **Archive:** when a ticket is Completed and merged, move its file unchanged to `completed/`. Don't rename it, and don't rewrite completed tickets to make later documentation tidier. If an older ticket needs context, add it in the current document and link back.

## Status

Draft → Proposed → Approved → In progress → Completed, or Parked, Dropped or Superseded. Only the project owner approves. Record what came out of the ticket, or why it was dropped, in its `Outcome:` field.

## Required evidence

A complete ticket makes it possible to find:

- The user problem and functional intent.
- In-scope work, deferred work, and any scope conflicts.
- The relevant charter, research note or earlier ticket.
- The implementation decision or function/component specification, with its rationale.
- Acceptance criteria and test cases.
- Independent sources or hand calculations for test reference values, where they apply.
- The verification performed, known limitations, and remaining risks.

## Rules that apply here

Commits and branches, who decides what, and what the AI may do on its own are defined once in [`AGENTS.md`](../../AGENTS.md) (Workflow, items 1–5). Code changes for a ticket go through a branch and PR; the ticket file itself is documentation and may be committed directly to main.
