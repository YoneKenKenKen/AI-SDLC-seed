---
name: start-ticket
description: Create a new ticket before any implementation begins on a feature, fix, or scope item that doesn't have one yet (AGENTS.md workflow item 1). Use when the user asks to build, add, or implement something with no existing ticket, or says "write a ticket for X", "start a new ticket", or "what's the next ticket number". Does not apply once a ticket already exists for the work in progress, or for closing one out — use log-ticket-progress for that.
---

## Why this exists

AGENTS.md workflow item 1 is a hard gate: no implementation from a vague request; a ticket comes first. This skill exists to **reliably catch that moment** before code is written, and to get the mechanical parts of the ticket right without re-deriving rules already written in the ticket template.

The ticket's content (user story, scope boundaries, acceptance criteria, test values) is collaborative by design: AGENTS.md workflow item 5 says the AI does not own prioritization. Draft it with the user in the conversation; don't hand authorship to a background process that can't ask them anything.

Paths below use the names in AGENTS.md's **Document paths** table.

## Mechanical steps (do these precisely)

1. **Next ticket number:** look at the file names in the Tickets folder and the Completed tickets folder. Take the highest four-digit number `NNNN` and add one. Start at `0001` if none exist. Never reuse a number, even one whose ticket was later deleted.
2. **File name:** `NNNN-short-title.md` in the Tickets folder, with a short kebab-case title describing the work.
3. **Copy the full structure of the ticket template** — every section, not a trimmed version. Its guardrails catch real, recurring problems; don't strip them for looking like boilerplate. In particular keep:
   - the out-of-scope cross-check checkbox
   - the anti-circularity note on test reference values
   - the Verification Checklist
   - the Spec Review and Refinement Log
4. **Status:** set `Draft` while the ticket is being written and `Proposed` once it is ready for the owner's decision. Only the owner moves it to `Approved`. If the owner wrote the ticket with you in this session and confirms scope, it may go straight from `Draft` to `Approved`.

## Collaborative steps (don't guess these alone)

- **In Scope / Out of Scope:** draft from what the user has actually said. If they haven't set boundaries, ask instead of inventing them.
- **Out-of-scope cross-check:** check the request against the charter's Non-goals and Deferred sections. Flag it if the request touches any entry, rather than silently scoping it in. If the charter doesn't exist yet or those sections are empty placeholders, say so and ask; don't treat an empty list as "nothing is out of scope."
- **Research note mapping / roadmap phase:** confirm these against the actual research notes and the charter's roadmap. Don't fill them in with a plausible-looking guess. If no such document exists yet, leave the field blank.
- **Acceptance criteria / required test cases:** draft candidates, but say clearly that reference values still need an independent source (a published method, an official reference, a hand calculation) before the ticket can be Approved.

## Constraints

- This skill sets up structure, not decisions; it never replaces writing the ticket with the user.
- Never start implementation code as part of this skill, even if the scope seems obvious.
- Never renumber or overwrite an existing ticket file.
