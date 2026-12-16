# AI Workflow Playbook

Plain-language documentation for **automating a recurring monthly process with AI**, without losing human control.

These write-ups come from breaking down a real kind of work (a monthly meeting packet and its follow-ups) and building small tools for parts of it. Everything here is a **generic version** with fictional examples, safe to reuse.

## What's inside

| Document | What it covers |
|----------|----------------|
| [Case study: automating a monthly packet](docs/case-study-monthly-packet.md) | The full walk-through: manual process, which steps to automate, what I built, what I learned |
| [SOP template](docs/sop-template.md) | A reusable Standard Operating Procedure template, filled in for the example process |
| [Human review checklist](docs/human-review-checklist.md) | A checklist for reviewing AI-drafted output before anyone sees it |
| [Local vs. cloud models](docs/local-vs-cloud-models.md) | How to choose between a local model (Ollama) and a cloud API (Claude) |

## Related projects

- [meeting-action-items](https://github.com/Chace02/meeting-action-items): turns a meeting transcript into action items and a draft follow-up email (Ollama or Claude API).
- [board-package-assembler](https://github.com/Chace02/board-package-assembler): merges PDFs into one bookmarked package in a fixed order.

## Principles used throughout

1. **Use plain code where rules are enough.** Use AI only where judgment on messy text is needed.
2. **A human approves anything that leaves the building.** AI drafts; people send.
3. **Fail loudly.** A clear error is better than a confident wrong answer.
4. **Document the process first.** If you can't write the steps down, you can't automate them.
5. **Measure before claiming results.**

## About

Written by Chace Davis. Background in IT support and operations; building practical AI workflows with Claude, Gemini and Ollama.

All examples use fictional data.
