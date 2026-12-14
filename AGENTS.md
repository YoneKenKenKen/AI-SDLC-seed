# Project: <Project Name>

These are the working rules for any AI tool on this project. They are the
single source: `CLAUDE.md` and any other tool-specific file import or point
to this file rather than repeating it.

## Source of truth

Current foundational decisions and scope live in the **charter** (see
Document paths). Read it for what is true now. If this file and the charter
disagree, the charter wins; flag the conflict rather than silently choosing
one. Do not duplicate charter facts in this file.

## Document paths

Skills and templates refer to documents by the names in the first column.
To rename or move a document, change the file and its row here, nowhere
else.

| Document | Path | Made from |
|---|---|---|
| Charter | `docs/charter.md` | `templates/charter-template.md` |
| Research notes | `docs/research/YYYY-MM-DD-topic.md` | `templates/research-note-template.md` |
| Tickets | `docs/tickets/NNNN-short-title.md` | `templates/ticket-template.md` |
| Completed tickets | `docs/tickets/completed/` | (moved there unchanged) |
| AI work log | `docs/ai-work-log.md` | `templates/ai-work-log-template.md` |
| Skills (source) | `.agents/skills/<name>/SKILL.md` | — |

## Getting started

1. **Charter first.** Create the charter from its template, using the
   `fill-out-charter` skill where available. For a project with no prior
   AI-assisted structure to distill from, the AI does not write the
   charter's content; the owner does.
2. **Research, optionally.** Before a decision is settled into the charter,
   or before a feature is understood well enough to ticket, capture the
   discussion in a research note. Skip this when the work is already well
   understood.
3. **Ticket from a user story.** Once there is a clear unit of work, create
   a ticket with the `start-ticket` skill. From here the Workflow below
   applies.

## Workflow — a deliberate practice, not a formality

1. **Ticket first.** Before implementation, create a ticket with acceptance
   criteria and required test cases. Do not start code from a vague request.
2. **Tests before or alongside implementation, not after.** A function is
   not done until it has a passing test against a known-correct value: a
   cited external source, hand calculation, or published reference table —
   not a value produced by rerunning the implementation under test.
3. **No direct-to-main for code and behavior changes.** Use a branch and PR
   per ticket, even for solo work. Documentation-only updates (tickets, this
   file, the charter, research notes, the AI work log) may be committed
   directly to main.
4. **Real review, not rubber-stamping.** Explain a proposed diff and its
   purpose in plain language before acceptance; optimize for line-by-line
   reviewability, not speed. Persistent documents move through three modes:
   **explore** (discussion only), **draft-in-chat** (an uncommitted draft),
   and **commit** (create or modify a named file only after explicit
   authorization that names the document and path).
5. **AI does not own prioritization.** It may propose sequencing within a
   ticket, but the project owner decides what is in scope, parked, or built
   next.
6. **Log the work.** Draft an entry in the AI work log at the end of every
   ticket/PR or standalone research/design session; the `log-ticket-progress`
   skill covers the mechanics. The rationale for a change in the project's
   state — why it happened, alternatives considered, what was learned —
   belongs in the AI work log, not in this file or the charter.
7. **Attribute reviews.** A reviewed ticket or document includes a
   `Reviewer & Tool Identification` subsection naming the actual tool and
   exact model used.
8. **Keep the charter current.** When a foundational decision changes —
   scope, tech stack, a resolved technical or design decision, a non-goal —
   update the charter's fact-only body and add a Charter Log entry (newest
   first) in the same session or PR. The research note and AI work log keep
   the reasoning.
9. **Use the shared vocabulary consistently.**
   - **Lifecycle status:**

     | Status | Meaning |
     |---|---|
     | Draft | Being written |
     | Proposed | Ready; waiting for the owner's decision |
     | Approved | Owner agreed |
     | In progress | Work under way |
     | Completed | Finished; record what came out in an `Outcome:` field |
     | Parked | Paused; may return |
     | Dropped | Stopped; won't return; reason in `Outcome:` |
     | Superseded | Replaced by something newer; link to it |

     | Document | Main path | Side exits |
     |---|---|---|
     | Ticket | Draft → Proposed → Approved → In progress → Completed | Parked, Dropped, Superseded |
     | Charter | Draft → Proposed → Approved | Superseded |
     | Research note | In progress → Completed | Parked, Dropped, Superseded |
     | AI work log entry | Draft → Approved | — |

     Research notes skip approval: the owner approves the ticket or charter
     change that comes out of them. Proposed may be skipped when there is no
     handoff (the owner wrote it, or reviews it in the same session).
   - **Evidence status:** Research-supported, Test-covered, Independently
     verified, Manually verified, Unverified.
   - **Claim qualifiers:** Assumption, Open question, Known limitation,
     Inference.

## Skills

Skills are step-by-step procedures for recurring tasks. The single source is
`.agents/skills/`. When a situation in the table below comes up, read that
skill's `SKILL.md` and follow it, whether or not the user names the skill.

| Skill | Use when | File |
|---|---|---|
| `start-ticket` | New work is requested and no ticket exists for it yet | `.agents/skills/start-ticket/SKILL.md` |
| `log-ticket-progress` | A ticket/PR closes, or a standalone research/design session ends | `.agents/skills/log-ticket-progress/SKILL.md` |
| `fill-out-charter` | A project needs its charter created | `.agents/skills/fill-out-charter/SKILL.md` |
| `adversarial-ticket-review` | A ticket or spec needs hardening before it is Approved | `.agents/skills/adversarial-ticket-review/SKILL.md` |

**Tool-specific skill folders.** If your tool loads skills from its own
folder (for example `.claude/skills/` for Claude Code), copy each skill
folder from `.agents/skills/` there **unchanged**. Never edit the copy:
change `.agents/skills/` and copy again. Generated folders are listed in
`.gitignore`, so git holds one copy only.

## Out of scope — do not build ahead

See the charter's Non-goals and Deferred sections.

## Project-specific notes

<Anything this project needs that the sections above don't cover: build and
test commands, repository layout, current implementation status. Keep facts
that belong in the charter out of here.>
