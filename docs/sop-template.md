# SOP template

A Standard Operating Procedure (SOP) writes a repeatable process down so anyone can follow it the same way. **Writing the SOP first is how you find which steps can be automated.**

Copy the template below. An example, filled in for a monthly meeting packet, follows it.

## Template

```
# SOP: [Process name]

Owner:            [Who is responsible]
Frequency:        [Monthly / weekly / per event]
Last reviewed:    [Date]

## Purpose
[One or two sentences: what this process produces and why.]

## Inputs
- [Each file, form or piece of information needed, and who provides it]

## Tools
- [Software, scripts or templates used]

## Steps
1. [Action. Say who does it.]
2. ...

## Checks before finishing
- [ ] [Something that must be true before the process counts as done]

## Exceptions
- If [problem], then [what to do].

## Records
[Where outputs are filed and for how long.]

## Revision history
| Date | Change | By |
|------|--------|----|
```

## Example: monthly meeting packet

```
# SOP: Monthly meeting packet

Owner:            Operations coordinator
Frequency:        Monthly, 5 business days before the meeting
Last reviewed:    [Date]

## Purpose
Produce one complete packet for the meeting, and send follow-up
action items within one business day after it.

## Inputs
- Agenda (from the chair)
- Prior meeting minutes (approved version)
- Financial report for the month (from the treasurer)

## Tools
- board-package-assembler (merges the PDFs)
- meeting-action-items (drafts action items from the transcript)

## Steps
1. Save this month's three PDFs in one folder. Make sure each file
   name contains its keyword (agenda, minutes, financial).
2. Run the assembler. Fix any problems it reports.
3. Open the merged PDF and check page order and bookmarks.
4. Send the packet to attendees. (Human approval.)
5. After the meeting, run the action-items tool on the transcript.
6. Review the draft with the Human Review Checklist. Fix mistakes.
7. Send the follow-up email. (Human approval.)

## Checks before finishing
- [ ] The packet contains the right month's documents
- [ ] Every action item has an owner and a due date, or "Not specified"
- [ ] No item is assigned to the wrong person
- [ ] The follow-up email went only to the intended recipients

## Exceptions
- If a document is late, hold the packet and tell the chair.
- If the tool reports duplicates, delete the older file and rerun.

## Records
Save the final packet, the transcript and the sent email in the
meeting's folder.
```

## Tips for good SOPs

- **One action per step**, starting with a verb.
- **Name who does it** when more than one person is involved.
- **Write down the checks**, not just the steps. Checks catch the mistakes.
- **Mark approval points** so nobody sends something unreviewed.
- **Test it:** ask someone who has never done the process to follow it. Every question they ask is a gap.
