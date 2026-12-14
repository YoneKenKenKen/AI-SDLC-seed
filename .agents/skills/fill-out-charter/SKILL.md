---
name: fill-out-charter
description: Create a project's charter from the charter template, then draft its content together with the project owner. Use when the user says "let's write the charter" or "start the charter for X", when a new project's setup reaches the charter step, or when an existing project that already uses tickets and a work log has no charter and needs one distilled from earlier research. Does not apply to editing an existing charter later — that is normal charter upkeep under AGENTS.md workflow item 8.
---

Paths below use the names in AGENTS.md's **Document paths** table.

## Why this exists

A charter defines a project's identity, so it is a decision, not a form to fill in. This practice therefore has a firm rule: **the AI does not write a charter's content from scratch when there is no earlier, owner-approved material to distill it from.** This skill does the part the rule still allows: it puts the right *structure* in front of the owner (and any AI helping them) quickly, then supports drafting without ever writing project-specific facts unprompted.

The new charter is a **trimmed skeleton plus a pointer**, not a full copy of the template. The template opens with a long instructional comment that is useful orientation for an AI but likely overwhelming as the first thing a person sees before writing their own content. That choice is an **Assumption**, not a validated finding; revisit it if real newcomer feedback says otherwise.

## Step 1 — Create the charter file (mechanical; do this first)

1. **Target path:** the Charter path from AGENTS.md's Document paths table.
2. **Never overwrite an existing charter.** If the file exists, go to Step 2 with its existing content; don't touch the file.
3. **Read the charter template** at the path in the Document paths table. If it is missing, stop and tell the user. Never reconstruct the template from memory.
4. **Produce the trimmed skeleton:**
   - Keep the H1 title line and the `**Status:**` line as they are; the owner edits both.
   - Keep every section heading and its bracketed placeholder text, unchanged, from below the template's instructional comment.
   - Replace the whole instructional comment (from `<!--` to its closing `-->`) with this pointer:
     ```markdown
     <!--
     Skeleton created from templates/charter-template.md. For the reasoning
     behind its structure (the three-layer documentation model, the Charter
     Log, and known limitations), read that template; this copy doesn't
     repeat it. Delete this comment once the charter is filled in.
     -->
     ```
   - Write the result to the target path. Invoking this skill is the authorization to create this file, the same as `start-ticket` creating a ticket file; no separate approval is needed for this mechanical step.
5. Tell the user the skeleton was created from the template, and that the trimmed format is a recorded Assumption, not settled practice.

## Step 2 — Draft the content together (never alone)

First decide which case applies. Ask if it's unclear; don't guess.

- **Existing material to distill:** the project already uses tickets and a work log, and an owner-approved research note covers the charter's content. You may draft full section content from that material and present it **in the conversation** for the owner's review before anything is written to the file. Never write speculative content directly into the charter.
- **Nothing to distill** (a brand-new project, or restarting a legacy project that had no AI-assisted structure): there is no approved source. **Do not draft Vision, Core scope, Resolved decisions, or Non-goals yourself**, not even as a "just a suggestion" first pass. Ask clarifying questions, surface options and trade-offs, and challenge vague or circular answers, but the owner writes the content. Don't soften this into a "heavily flagged draft"; that middle ground was considered and rejected.

Once real content exists in a section, treat it like any other charter edit: the AI work log gets an entry, and later changes follow AGENTS.md workflow item 8.

## Constraints

- Never overwrite existing charter content, in Step 1 or Step 2.
- Never invent Resolved decisions, Tech stack, or Non-goals content when there is nothing to distill. Such content must trace to the owner's own words in the conversation or to an owner-approved research note.
- If the template can't be found, stop and say so. A skeleton reconstructed from memory defeats the purpose of starting from the template.
