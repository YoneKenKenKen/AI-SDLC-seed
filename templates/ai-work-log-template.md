# AI Work Log — Template and Instructions

<!--
This file explains the AI work log and holds its entry template. The live
log is docs/ai-work-log.md (see AGENTS.md's Document paths table); it
contains only a short header and the entries themselves.
-->

## Why this log exists

The AI work log records who decided what on a project and what each AI tool contributed. It lets a human reviewer, a new team member, or a different AI tool reconstruct *why* the project is in its current state, without access to the original conversations.

It is one of three project records:

| Record | Answers | Changes how |
|---|---|---|
| Charter (`docs/charter.md`) | What is true now? | Edited in place; facts only |
| Research notes (`docs/research/`) | What options were explored? | Written before a decision |
| **AI work log** (`docs/ai-work-log.md`) | Why did it change, who decided, and what did the AI do — including its mistakes? | Entries added at the bottom |

## How it works

- **One entry per ticket/PR**, or per standalone research/design session with no ticket. Not one per commit.
- **Order:** oldest first. Add new entries at the bottom.
- **The AI drafts; the project owner approves.** Every entry starts as `Status: Draft`. The owner corrects anything inaccurate, then changes it to `Status: Approved YYYY-MM-DD`. Git history keeps the original draft.
- **Only the project owner edits an approved entry.** An AI tool that finds an error in an earlier entry adds a correction in a new entry instead.

## Rules for AI tools writing an entry

These apply to every AI tool. Where the `log-ticket-progress` skill is available, use it; it follows these rules.

1. Use the entry template below with its field labels exactly as written. Name the tool in the **AI tool and model** field, not in the labels.
2. Give the exact model ID, not just the model family. If several tools or models worked on the session, list each and what it did.
3. Be specific: name the files read, written, or changed, the commits made, and the decisions reached. Not "helped with X."
4. Keep the owner's decisions separate from AI suggestions. Never record a suggestion as a decision.
5. Report shortcomings honestly: wrong assumptions, steps skipped, and anything the owner had to catch or correct.
6. Use the shared vocabulary in AGENTS.md (lifecycle status, evidence status, claim qualifiers).
7. Set **Status** to `Draft`. Only the owner changes it.

## Entry template

```markdown
## YYYY-MM-DD — [ticket number and title, or session topic]

**Status:** Draft
**Ticket / PR / commits:** ticket path, PR link, short commit hashes — or "none (discussion only)"
**Brought by project owner:** the request, plus any decisions or constraints already made before the AI started
**AI tool and model:** tool / exact model ID; one line per tool if several
**AI contribution:** what the AI researched, drafted, critiqued, or implemented, as specific bullets
**Rationale and alternatives:** why this approach was chosen, what was considered and rejected, and what was learned
**Where the AI fell short:** omissions, wrong assumptions, owner corrections, checks not run
**Verification status:** the evidence status of each key claim (Test-covered, Independently verified, Manually verified, Unverified, …), and anything that still needs a human or external check — or "nothing outstanding"
```

## Example entry

> **This example is invented for illustration.** The project, ticket, tool and model names are made up.

```markdown
## 2026-03-02 — 0007 Add CSV export to the expense report

**Status:** Approved 2026-03-03
**Ticket / PR / commits:** `docs/tickets/completed/0007-csv-export.md`, PR #12, commits `a1b2c3d`, `d4e5f6a`
**Brought by project owner:** Asked for CSV export of the monthly expense report. Had already decided: export uses the report's current filters, and amounts are written without currency symbols so spreadsheets can sum them.
**AI tool and model:** ExampleCode CLI / example-model-2.1
**AI contribution:**
- Drafted the ticket with the owner, including three acceptance criteria and a test table whose expected values were hand-calculated from a fixture of 12 expenses.
- Implemented `exportReportCsv()` in `src/report/export.ts` and its tests in `src/report/export.test.ts`.
- Found that two existing expenses contain commas in their descriptions, and added quoting so they don't split into extra columns.
**Rationale and alternatives:** Chose the standard-library CSV writer over a third-party package to avoid a new dependency for one feature. Considered exporting all expenses regardless of filters; the owner rejected it because users expect the export to match what's on screen.
**Where the AI fell short:**
- First assumed dates should be exported in the user's locale format; the owner corrected this to ISO 8601 (`YYYY-MM-DD`) so spreadsheets sort them correctly.
- Did not test files larger than 1,000 rows.
**Verification status:** Test-covered: CSV content and quoting, against hand-calculated expected values. Manually verified: the file opens correctly in two spreadsheet applications. Unverified: performance on large reports.
```

What each field gives a later reader:

- **Brought by project owner** separates the owner's decisions (filters, no currency symbols) from the AI's work, so nobody later mistakes a product decision for an AI default.
- **Rationale and alternatives** records the rejected "export everything" option. Without it, the idea is likely to be proposed again.
- **Where the AI fell short** shows the date-format correction. If CSV dates are ever questioned, this explains why they're ISO 8601.
- **Verification status** says exactly what was and wasn't checked. Large-report performance is visibly an open risk, not a hidden one.
