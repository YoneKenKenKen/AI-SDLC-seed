# AI-SDLC-seed

A starter kit for building software with AI coding assistants **without losing track of what was decided, by whom, and why** — with the record-keeping drafted by the AI, so it stays light enough for a team of one.

> **Status: v0.1, early and in progress.** The structure, rules, templates and skills are in place. Not yet done: testing across AI tools, worked examples, and the longer explanation of why the kit is designed this way. Expect changes. Feedback is welcome (see below).

## The problem

An AI assistant can produce a working app from a single prompt. What it doesn't produce is a project you can safely **maintain, change in small steps, test, or hand to another person**: nobody recorded the decisions, why they were made, or which parts the AI got wrong.

Large organizations adopted software development life cycle (SDLC) practices to help reduce these problems. Scoped tickets, test evidence, design records, review; these exist to manage many developers working over many years. But writing everything down is a real burden, and a solo developer or small team usually skips it.

This kit came from my own practice: keeping big-team discipline on solo projects. What makes it affordable is that AI tools draft the records — decisions, rationale, alternatives considered, and their own mistakes — while I make and approve every decision. I spend far less time writing things up and more time making decisions, and when I return to a project, I can pick up where I left off.

Good records serve three purposes:

- **Traceability:** what changed, who decided, and why
- **Context:** for the developer returning to the work after context switching
- **Onboarding:** for new team members, and for AI tools starting a fresh session

This kit is also my proposal for making AI governance a pillar of the SDLC. Until recently, we never had to ask whether a decision was made by a person or by an AI. We've all heard the excuse "well, the AI did it," and it's unacceptable. This kit keeps an explicit written record of what the human decided and what the AI contributed. 

## How it works

Three kinds of document, each with one job:

| Document | Answers | Where |
|---|---|---|
| **Charter** | What is true about this project right now? | `docs/charter.md` |
| **Research notes** | What options were explored before deciding? | `docs/research/` |
| **AI work log** | Why did it change, who decided, and what did the AI do — including its mistakes? | `docs/ai-work-log.md` |

Work happens in **tickets** (`docs/tickets/`), each with acceptance criteria and test cases written before the code.

The rules for AI tools live in [`AGENTS.md`](AGENTS.md), written to work with any assistant. [`CLAUDE.md`](CLAUDE.md) imports them for Claude Code. Repeatable procedures, such as starting a ticket or logging finished work, are **skills** in `.agents/skills/`.

## What's in the kit

```
AGENTS.md            Rules for any AI tool: workflow, document paths, shared vocabulary, skills index
CLAUDE.md            Claude Code entry point (imports AGENTS.md)
.agents/skills/      start-ticket, log-ticket-progress, fill-out-charter, adversarial-ticket-review
templates/           charter, ticket, research note, AI work log (with an example entry)
docs/                Empty project records: AI work log, tickets/, research/
examples/            Worked examples (coming soon)
```

## Trying it

1. Copy this repository as the starting point for a new project, then replace this README and `LICENSE` with your project's own.
2. Fill in the `<placeholders>` in `AGENTS.md`.
3. Ask your AI assistant to create the charter. It should follow the `fill-out-charter` skill, which helps you write it but does not write your project's vision and scope for you.
4. Ask for your first ticket. From then on, `AGENTS.md` describes the workflow.

## Feedback

This is a distillation of the practice I use on my personal projects, outside of work, and it doubles as a proposal. This worked for me. Does it work for you? It is not a finished method. Questions, criticism and suggestions are welcome, especially: where does this feel like too much process, and what breaks when more than one person uses it?

- **Questions, opinions, and how you adapted it:** [Discussions](https://github.com/YoneKenKenKen/AI-SDLC-seed/discussions)
- **Concrete problems** (a broken link, a skill that misfires): [Issues](https://github.com/YoneKenKenKen/AI-SDLC-seed/issues)

## Author

I'm Ken Yoneda, a program manager working on how AI-assisted development can make enterprise SDLC practices compact and lightweight, so any small project can adopt the practices of a big-budget team.

I'm also exploring what good AI adoption and governance looks like on larger teams.

I hope this helps you and your project!

Contact: [GitHub](https://github.com/YoneKenKenKen) · [LinkedIn](https://www.linkedin.com/in/akatombo/)

## License

[MIT](LICENSE)
