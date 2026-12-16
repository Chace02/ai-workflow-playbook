# Case study: automating a monthly meeting packet

## Summary

Many teams repeat the same cycle every month: gather documents, assemble a packet, hold a meeting, then send follow-ups. I broke one such cycle into steps, decided which steps suit automation, and built small tools for two of them. This is the generic version, with fictional data and no organization-specific details.

## The process before automation

1. **Collect inputs:** agenda, last meeting's minutes, financial report.
2. **Check the files:** right month, right version, nothing missing.
3. **Assemble the packet:** merge into one document in a fixed order.
4. **Send the packet** before the meeting.
5. **Hold the meeting** and take notes.
6. **Turn notes into action items:** who does what, by when.
7. **Email the action items** and file the records.

**Pain points:** the steps are repetitive; it is easy to grab the wrong month's file; and action items get buried in meeting notes.

## Deciding what to automate

Not every step should be automated, and not every automated step needs AI.

| Step | Approach | Why |
|------|----------|-----|
| 1. Collect inputs | Human | Files come from different people |
| 2. Check the files | **Plain code** | Rules are enough: match names, flag missing or duplicate files |
| 3. Assemble the packet | **Plain code** | Deterministic, same result every time |
| 4. Send the packet | Human approval | It leaves the building |
| 5. Take meeting notes | Human (or recording) | Needs judgment in the room |
| 6. Notes to action items | **AI, then human review** | Messy text; this is where AI helps |
| 7. Follow-up email | Template + human approval | Predictable format; a person sends it |

```mermaid
flowchart LR
    A[Collect inputs] --> B[Check files]
    B --> C[Assemble packet]
    C --> D[Meeting and notes]
    D --> E[AI drafts action items]
    E --> F{Human review}
    F -->|approve| G[Send follow-up]
    F -->|fix| E
```

**The rule I followed:** plain code where rules are enough, AI only where judgment on messy text is needed, and a human approves anything that leaves the building.

## What I built

| Step | Tool | Status |
|------|------|--------|
| 2 and 3: check files and assemble the packet | [board-package-assembler](https://github.com/Chace02/board-package-assembler) | Built, with tests |
| 6 and 7: action items and follow-up email | [meeting-action-items](https://github.com/Chace02/meeting-action-items) | Built, with tests |
| 1, 4, 5 | Manual | Not automated, by design |

## What I learned from testing

I tested the action-items tool on a fictional transcript containing 7 real action items, using a small local model (Llama 3.2, 3B) on a laptop.

| Prompt version | Real items found | Problems |
|----------------|------------------|----------|
| First draft | 4 of 7 | Repeated the deadline inside the task text |
| Added explicit rules | 7 of 7 | 2 extra items: one task given to the wrong person, one request misread as a task |

Lessons:

- **Prompt wording matters a lot.** Adding three plain rules moved the result from 4 of 7 to 7 of 7.
- **Never trust raw model output.** Replies can arrive wrapped in code fences or with extra text. The tool validates and cleans every reply before using it.
- **Small models still make mistakes.** Even when all real items were found, extra wrong ones appeared. That is why a human review step is part of the design, not an optional extra.
- **Keep AI out of predictable parts.** The email is built from a template, so it can't invent content.

## Risks and controls

| Risk | Control |
|------|---------|
| Wrong file ends up in the packet | The assembler stops on missing or duplicate files and lists every problem |
| AI invents or misattributes a task | [Human review checklist](human-review-checklist.md) before anything is sent |
| Sensitive data sent to a third party | Run a local model, or use fictional data (see [local vs. cloud](local-vs-cloud-models.md)) |
| People trust the output too much | The tool produces drafts only; a person sends |

## How I would measure success

I have not measured these yet, and I would not claim results without them. Before and after automating, I would track:

- Time spent per monthly cycle
- Errors caught before the packet or follow-up went out
- Action items missed or assigned to the wrong person
- How often the human reviewer had to correct the AI draft

## Possible next steps

- Convert relative dates ("Friday") into calendar dates using the meeting date.
- Add a small search tool over a library of reference documents (policies, contracts) using retrieval, so common questions can be answered with cited sources.
- Compare more models on the same transcript and record the results.
