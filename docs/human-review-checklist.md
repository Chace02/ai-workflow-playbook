# Human review checklist for AI-drafted output

AI can draft quickly, but it can also be confidently wrong. Use this checklist **before anything AI-drafted is sent, filed or acted on.**

## 1. Facts

- [ ] Every name is spelled correctly and belongs to a real participant
- [ ] Every date, time and number matches the source document
- [ ] Nothing was **invented**: each statement can be found in the source
- [ ] Nothing important was **left out**: skim the source for anything missing

## 2. Ownership and commitments

- [ ] Each task is assigned to the person who actually agreed to it
- [ ] Requests made *of* others are not listed as tasks *for* the requester
- [ ] Ideas that were postponed or rejected are not listed as tasks
- [ ] Deadlines are as stated in the source, not guessed

## 3. Tone and wording

- [ ] The tone fits the audience
- [ ] Nothing sounds like a promise the sender has not made
- [ ] No unexplained jargon

## 4. Privacy and safety

- [ ] No sensitive information is included that the audience should not see
- [ ] The recipients are correct (check To, Cc and Bcc)
- [ ] If a cloud AI was used, the content was allowed to leave the building

## 5. Approval

- [ ] A person read the **whole** draft, not just the top
- [ ] A person, not the tool, pressed send

## Common AI mistakes to look for

| Mistake | Example |
|---------|---------|
| Wrong owner | "Jordan will send comments" when Jordan asked others to send comments to them |
| Misread request | A manager asks "Can you have that ready by Friday?" and the tool assigns the task to the manager |
| Duplicates | The same task listed twice with slightly different wording |
| Invented detail | A due date that was never said |
| Missed small tasks | A quick "I'll send the invite" left out |

The first two rows are real mistakes I saw in testing a small local model on a fictional transcript.

## Make review easy

- Show the draft **next to its source** so facts can be checked quickly.
- Keep AI output in a **draft state** until approved.
- Keep a short log of corrections. Repeated mistakes show where the prompt or process needs fixing.
