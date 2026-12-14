---
name: adversarial-ticket-review
description: Use this skill whenever drafting, reviewing, or hardening a ticket, requirements doc, or technical spec before it moves to an "Approved" or "ready to implement" state — especially specs with a data model, a math/algorithm component, or cross-ticket dependencies. Governs how an AI reviews another AI's (or its own) spec text, and how findings get verified, logged, and resolved in the document itself rather than lost in chat. Triggers on requests like "review this ticket," "is this ready for implementation," "run this past another model," or "harden this spec."
---

# Adversarial Ticket & Requirement Review

A protocol for using multiple AI passes to find gaps in a ticket or spec, verify those gaps against the real codebase before acting on them, and leave a permanent, auditable trail of what was found, checked, adopted, rejected, and still decided by the user — not the AI.

This is not "have an AI proofread the ticket." It is a structured loop with six properties that make it trustworthy: findings are grounded against the actual code before being trusted, product judgment calls are escalated rather than resolved unilaterally, disagreement and rejection are logged (not just agreement), the ticket is interrogated on whether it's the right thing to build (not just whether it's internally consistent), every change is traceable to the finding that caused it, and **no edit lands in the ticket without the human explicitly approving that specific edit** — the AI's job in this loop is to find, verify, and propose; only the human decides what actually changes in the document.

## When to run this

Run it before a ticket moves to `Approved` / `Ready`, especially when any of these are true:
- The ticket introduces a new data model, function contract, or cross-ticket dependency
- There's non-trivial math, boundary conditions, or state transitions involved
- Multiple future tickets will build on this one's contracts
- A prior review already surfaced an unresolved question

Skip or lighten it for low-risk, pure-cosmetic, or single-file changes — this loop has real cost (multiple passes, verification time), and running it uniformly on everything dilutes its value. Calibrate the number of passes to the ticket's blast radius, not habit.

## The core loop

### 1. Draft the ticket/spec normally
Write the ticket as usual: summary, scope, technical spec, acceptance criteria, test cases.

### 2. Dispatch to reviewer(s)
Send the ticket to one or more AI reviewers — ideally from **different model providers/families**, not just different prompts to the same model. Model diversity catches different blind spots; asking the same model to "review your own work twice" tends to converge on the same gaps and miss the same ones.

This protocol is the heavyweight way of filling in the ticket template's `## Spec Review and Refinement Log` section — the same section a solo human+AI sounding-board session or a self-review also writes into, just with one pass instead of several and no formal verify-before-adopt step. Use the template's subsection names so every pass (light or adversarial) reads the same way. Each reviewer appends its own dated instance, not a separate document:

```markdown
### Spec Review and Refinement (YYYY-MM-DD)
#### Reviewer & Tool Identification
- **Process:** Adversarial review — <round description, e.g. "Rationale" or "Implementation Readiness">
- **Assistant / Tool:** <tool name>
- **Model:** <model name>

#### Findings and Recommendations
##### High-level summary
<one or two sentences on what this pass covered>

##### Issue 1: <short finding title>
- **Finding**: <what's wrong or ambiguous, with a concrete example or line reference>
- **Recommendation**: <what to change>
```

Number findings (`Issue 1`, `Issue 2`, ...); later passes reference them by number so provenance stays traceable. Leave `Rejected Findings Ledger` and `Accepted & Incorporated Refinements` for the resolution step (step 8, gated by the human sign-off in step 5) — findings recorded here are a record of what was raised, not what was decided.

### 3. Verify every finding before acting on it
This is the step most review loops skip, and it's the one that matters most. Before adopting *any* finding, the resolving AI must actually check it against ground truth — read the real source file, re-derive the math independently, grep for the dependency in question — not just trust the reviewer's prose. Findings from AI reviewers are themselves unverified claims until checked; treat a reviewer's confident tone as no more reliable than the ticket's own confident tone.

Record what was checked, in the resolution section (step 8), before recording what was decided.

### 4. Propose a classification for every finding — this is a proposal, not a decision

- **Propose: adopt directly** — the finding is a verified, non-overlapping gap and the fix has no product-judgment component (a math error, a missing spec block, a broken cross-reference, an unreachable test case). Draft the exact fix, but do not apply it yet — see step 5.
- **Propose: escalate to the user** — the finding is real, but resolving it requires a product or design decision, not just a correctness fix (e.g., "what should happen when X and Y conflict" has more than one defensible answer). Draft the actual options as distinct choices; do not silently pick the option that seems most reasonable.
- **Propose: reject** — verification showed the finding doesn't hold, is already handled elsewhere, or is out of this ticket's scope. Rejecting is not failure; it's evidence the verification step is real. **A pass that proposes adopting 100% of every finding across every round is a signal to check whether verification is actually happening, or whether findings are being rubber-stamped.**

None of these three labels authorizes touching the ticket file. They're the AI's recommendation going into step 5, nothing more — including the "adopt directly" bucket, even for a finding that looks obviously correct (a typo, an arithmetic slip). Confidence is not consent.

### 5. Get explicit human sign-off before any edit lands

This step is mandatory and cannot be skipped, batched into an earlier "looks good, proceeding" message, or inferred from the user having asked for the review in the first place. Asking for a review is not the same as pre-authorizing every finding it turns up.

Pick one of two modes — ask the user which they'd prefer if it's not already clear from how they framed the request:

- **Batch review**: Present every finding from this pass as a numbered list, each showing: the original finding, what was verified, the proposed classification, and — for anything proposed as "adopt directly" or "adopt with an escalation resolved" — the exact before/after text of the fix. Wait for the user to respond. They may approve the whole batch, approve some and reject/redirect others, or send it back for rework. Only write the items they approved; anything not explicitly approved stays unwritten, and gets logged as still-open or rejected rather than silently applied.
- **Interactive walkthrough**: Step through findings one at a time. For each one, explain what was found and what verification showed, then offer concrete options — e.g. "(a) adopt the fix as drafted, (b) adopt with this modification, (c) escalate — here are the two real choices, (d) reject because \<reason\>, (e) skip for now." Wait for the user's choice before moving to the next finding or writing anything.

In either mode: no edit to the ticket — not the scope/AC/test-case body, not the `Spec Review and Refinement` entry, not the ledger — happens before the corresponding approval is in hand. If the user goes quiet or gives a vague "sounds fine," treat that as *not* approval for anything you haven't shown them explicitly; ask again rather than assume.

### 6. Keep a Rejected Findings Ledger
Every review pass gets one, even if it's empty — filed under the same `#### Rejected Findings Ledger` subsection the ticket template defines. This is what makes "we checked and it was wrong" visible instead of silently dropped — and it's the clearest evidence, to a future reader, that the sign-off in step 5 involved real human judgment rather than reflexive agreement.

```markdown
#### Rejected Findings Ledger
| # | Finding (source, id) | Why rejected |
|---|---|---|
| R1 | Reviewer B #9 | Already handled by AC 4; the reviewer missed the existing input guard in the validation module |
| R2 | Reviewer A #2 | Out of scope for this ticket — belongs to ticket 0009 per that ticket's scope |
```

If a pass genuinely has zero rejections, say so explicitly rather than omitting the section — an omitted ledger reads as "we didn't check," a ledger that says "none this round" reads as "we checked and everything held."

### 7. Run a Design Interrogation Pass — last, and only when the user asks for it
Steps 2–6 catch internal contradictions ("Test Case 1 conflicts with AC 2") and codebase mismatches ("this dependency isn't installed"). They do **not** catch "this is internally consistent but it's the wrong thing to build." That requires a reviewer explicitly instructed to attack the premises, not just check the logic.

This pass is **not automatic**. Run the consistency passes (steps 2–6) to convergence first — a ticket whose internal contradictions haven't been resolved yet isn't a stable enough target for a premise challenge to land on. Only run the design interrogation pass when the user explicitly asks for one, and run it as the final pass after the ticket is otherwise consistency-hardened, not interleaved with the consistency rounds.

Prompt a reviewer (or the same reviewer in a distinct pass) with something like:

> Assume this spec is internally consistent. Your job is not to find contradictions — find out if it's the wrong design. Would a user actually want this behavior? Is there a simpler mechanism that gets the same outcome? Does this pattern generalize badly to the next three tickets that will build on it? What would you build instead if you weren't constrained to this ticket's existing framing?

Log it as its own dated `Spec Review and Refinement` instance, with its own findings numbering distinct from the consistency-review findings:

```markdown
### Spec Review and Refinement (YYYY-MM-DD)
#### Reviewer & Tool Identification
- **Process:** Design interrogation pass
- **Assistant / Tool:** <tool>
- **Model:** <model>

#### Findings and Recommendations
##### High-level summary
<what premise(s) this pass was asked to challenge>

##### Issue 1: <premise being challenged>
<why it's worth questioning, and what the alternative would look like>
```

Findings from this pass go through the same propose-classification → human-sign-off flow as any other (steps 4–5) — a challenged premise that survives the challenge with a good reason is a **rejected** finding for the ledger, not a discarded one. Fill `Rejected Findings Ledger` and `Accepted & Incorporated Refinements` in the same resolution step as any other pass (step 8), and only after the human has signed off per step 5.

### 8. Resolve with a verification-first writeup — only after step 5 sign-off
This step writes to the ticket file. It happens only after the human has approved the specific findings being written up, per step 5 — never as a way to fast-forward past that gate. When resolving a batch of findings (from consistency or design passes), fill in the remaining subsections of that pass's `Spec Review and Refinement` entry, in this order, recording what the human actually decided rather than what the AI would have picked:

```markdown
#### Rejected Findings Ledger
**What was verified before proposing changes:** <files actually read, math actually re-derived, dependencies actually grepped for — specific enough that someone could redo the check>

| # | Finding (source, id) | Why rejected |
|---|---|---|
| R1 | <source> #<n> | <reason, or "None this round"> |

#### Accepted & Incorporated Refinements
**Brought by user:** <what was asked, if this pass followed a user request>

- **Adopted directly (findings #, #, #):** <one line each or a shared reason, and what changed in the ticket>
- **Adopted with an explicit user decision (finding #):** <what was put to the user, and what they chose>

**Where this session could fall short:** <residual risk, explicitly — anything decided without full confidence, anything reaching beyond this ticket's own scope>

**Verification status:** <did tests/typecheck actually run, or is this a text-only pass>
```

### 9. Tag every changed clause with its source finding
In the ticket body itself (scope bullets, acceptance criteria, test cases), tag new or changed lines with which finding produced them, e.g. `(YYYY-MM-DD, added — Reviewer B finding #4)`. This is what lets a future reader (human or AI) trust the ticket without re-deriving everything: they can see a claim traces to a specific verified finding rather than to unattributed confidence.

## Rules

- **No edit to the ticket file without explicit human approval of that specific edit.** This is the one rule the rest of the loop exists to serve. Verifying a finding, classifying it, even drafting the exact fix text — none of that authorizes writing it. Only the human's approval in step 5 does, whether given in batch or one finding at a time in an interactive walkthrough. This applies uniformly: "obvious" fixes, math corrections, typo fixes, and design-interrogation findings all go through the same gate as escalated product decisions.
- **A reviewer's finding is a claim, not a fact**, until verified against the actual codebase/docs. Verify before proposing adoption, every time — no exceptions for findings that "sound right."
- **Product/design judgment calls go to the user as real choices, not a recommendation.** An AI resolving a review pass should never silently pick between two defensible product options, and should not present a single preferred option dressed up as a menu — surface the actual alternatives and the tradeoff, then record the user's choice as the resolution.
- **Log rejections as carefully as adoptions.** A ledger with zero entries every round for many rounds is worth questioning, not celebrating.
- **Run the design interrogation pass last, and only on explicit request.** It's not part of the default loop — trigger it yourself once consistency passes have converged, after which the ticket is a stable enough target for a premise challenge.
- **Diversify reviewer models**, not just reviewer prompts. Same-model self-review tends to share blind spots with itself.
- **Calibrate rigor to blast radius.** Not every ticket needs four review passes — reserve the full loop for specs with data models, math, or cross-ticket contracts; lighter tickets can skip straight to a single consistency pass or none at all. The human sign-off gate in step 5 is not something to calibrate away, even on a lightweight pass.
- **State verification status explicitly** at the end of every pass — whether tests/typecheck actually ran, or whether this was a text-only review of the spec.
