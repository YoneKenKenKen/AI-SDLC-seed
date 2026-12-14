<!--
Charter template. Create the project's charter at the Charter path in
AGENTS.md's Document paths table (default: docs/charter.md) — preferably
with the fill-out-charter skill — and fill it in. Don't edit this template
in place.

WHAT A PROJECT CHARTER IS FOR
The charter is the single current-truth source for a project's foundational
decisions and scope: vision, core product loop, resolved technical decisions,
tech stack, non-goals, and open questions. It answers "what's true right now,"
not "how did we get here."

Research notes (docs/research/) are where ideas get explored and decisions
get made — they hold the origin, the alternatives considered, the citations,
the false starts. Once a research note resolves something foundational, that
resolution bubbles up into the charter as a fact. The research note is not
deleted or rewritten to match — it stays as the historical record of how the
decision was reached.

The AI work log (docs/ai-work-log.md) holds a third kind of content: the
reasoning behind the AI-assisted work — why *this session's* change was made,
what alternatives the AI considered, what the AI got wrong. That reasoning
never belongs in the charter or in a research note; the charter and research
notes state facts (product facts, design facts, technical facts), never
process rationale.

So, three layers, three jobs:
  - Research notes: origin, alternatives, citations, exploration — one
    project can have many of these, and the count should be expected to grow.
  - Charter (this template): current, single-source-of-truth state — one per
    project. Superseded facts are overwritten in the body sections above the
    Charter Log, but every meaningful change — to the charter's *content*
    (a fact changed) or its *structure* (a section was added/removed/
    reorganized) — gets one dated, fact-only entry in that log (see below,
    for why both kinds belong in the same place) — so the charter stays
    skimmable for "what's true now" while still keeping a topic-searchable
    trail of "what changed and when," without needing to dig through an
    unindexed chronological process log for it.
  - AI work log: process history — why an AI-assisted change happened,
    session to session.

THE PROJECT'S AGENTS.md (the AI rules file) SHOULD:
  - Point to the charter as the "what's true right now" source, not to a
    research note.
  - Not duplicate any fact that lives in the charter (tech stack is the most
    common offender — state it once, in the charter, and point to it).
  - Include an explicit instruction (not just a convention) telling any AI
    tool to update the charter's fact-only content, in the same session/PR,
    whenever a decision changes something foundational. Without a stated
    rule, this discipline decays — a research note quietly becomes the de
    facto charter again, sprawling and impossible to skim.

KNOWN LIMITATIONS OF THIS PATTERN (real tradeoffs, not solved by this template)
  - The Charter Log (below) records *that* something changed and *what* it
    changed to/from, one fact-only line per entry — it deliberately does not
    carry rationale (why, alternatives considered), which still lives only
    in the AI work log. So "what was it before" is answerable by reading the
    charter itself; "why did it change" still means going to the AI work log
    entry the Charter Log line points to. This also isn't enforced
    automatically — it depends on remembering to add the line when a
    foundational fact changes, same as the rest of this discipline.
  - No growth control: nothing in this pattern prevents the charter itself
    from eventually sprawling back into an unwieldy document, if every
    resolved decision from every research note gets appended forever with
    nothing ever pruned. Not solved here — revisit if/when it becomes a
    real problem for a given project.
  - Multi-contributor concurrency (two decisions resolving close together,
    both wanting to edit the charter) is not addressed by this template.
    Fine for a solo project; unresolved for anything larger.
  - Research notes carry a Status (In progress, Completed, Parked, Dropped,
    Superseded) but have no index, unlike tickets (which move to a
    `completed/` folder). This is a deliberate non-fix, not an oversight:
    research threads change and resolve in fits and starts, and for a small
    project dated, topic-named files read at a glance already provide enough
    legibility. Don't build an index in anticipation of scale; revisit only
    if a project's volume of research notes and/or number of contributors
    actually makes the current convention stop working.

Delete this comment block once the charter below is filled in for a real
project — it's instructions for building the charter, not part of it.
-->

# <Project Name> — Project Charter

**Status:** <Draft | Proposed | Approved> (<scope label, e.g. "v1 scope" or "MVP scope">) — <one line on how this charter came to exist: e.g. "captures the <date> charter session" or "formalizes decisions previously tracked in <doc>, which is now Superseded"— plus, if applicable, which document is now historical rather than authoritative>. If this charter and any research note disagree on current state, this charter wins; flag the conflict rather than picking one silently.

## Vision — why this exists

<What the product is, who it's for, what makes it different from existing alternatives, and — if relevant — what non-product goal (practice, portfolio, learning) also shapes scope. Keep this to a few sentences; the full thesis and its citations belong in a research note, not here.>

## Core product loop / MVP scope

<The actual first cut: the smallest real thing a user does end to end. Numbered steps if there's a loop; a short scope-boundary list if there isn't (what's excluded from v1 — accounts, sync, etc.).>

## Resolved decisions

<Any formula, algorithm, model choice, or design mechanic that's been decided and is stable enough to state as fact — with enough specificity (formula, citation, reference example) that a reader doesn't need to open a research note to know the current answer. Omit this section if nothing has been resolved yet.>

## Build phases / roadmap — status

| Phase | Description | Status |
|---|---|---|
| 1. | | Approved / In progress / Completed / Parked |

<Keep status terse — one status word from AGENTS.md's shared vocabulary, plus a phrase if needed. If AGENTS.md's Project-specific notes track detailed implementation status (file names, functions, etc.), point there for the detail instead of duplicating it here.>

## Tech stack

<State once, here. AGENTS.md should point to this section, not restate it.>

## Non-goals (explicit — not planned, not just deferred)

<Things ruled out on purpose, distinct from "Deferred" below.>

## Deferred (may return later, not built now)

<Real ideas, explicitly not in scope yet, distinct from ruled-out non-goals.>

## Open questions

<Unresolved items that block or shape a future decision. Note where each was raised (a research note, a review) if useful, but the reasoning behind it stays in that source — this list just names what's still open.>

## Parked ideas (not scoped, for future discussion)

<Ideas raised but not evaluated yet — lower confidence than "Deferred," which implies a real decision to defer.>

## Charter Log

<Add one dated, fact-only entry here every time this charter changes in a
foundational way — either its CONTENT (a fact in a body section changed) or
its STRUCTURE (a section was added, removed, renamed, or reorganized). Both
count as the same kind of thing here: a change to this project's one
charter document, worth a traceable record. State what changed, not why —
point to the AI work log entry that carries the actual rationale, for
either kind of change.

Why structural changes are tracked here too, unlike a ticket template: a
project has exactly one charter, so a change to its structure is part of
that project's own history, not a separate meta-concern. Contrast with the
ticket template, whose structure is shared across many tickets and evolves
independently of any single ticket's own record — that's why a ticket
template tracks its own structural-revision rationale separately, in the
template itself, rather than inside any individual ticket file. The charter
has no such split between "many instances" and "one shared structure" to
preserve — it's one document per project, so both kinds of change belong in
the same log, and stay fact-only rather than carrying inline rationale.

Skip trivial edits (wording/typo polish) — same "foundational" bar as the
rest of this discipline, not every keystroke.

Reverse-chronological — newest entry at the top, so the most recent change
is the first thing a reader sees — and never edit or delete a past entry,
only add new ones above it; this is the one place in the charter that is
append-only rather than overwritten in place.

Example (content change):
- **YYYY-MM-DD:** <State/field> changed from <old> to <new>. See `docs/ai-work-log.md`, YYYY-MM-DD entry "<entry title>" for rationale.

Example (structural change):
- **YYYY-MM-DD:** Added a "<Section Name>" section. See `docs/ai-work-log.md`, YYYY-MM-DD entry "<entry title>" for rationale.>
