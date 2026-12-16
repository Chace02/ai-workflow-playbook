# Local vs. cloud models: how to choose

A **local model** runs on your own computer (for example, with [Ollama](https://ollama.com)). A **cloud model** runs on a provider's servers and you reach it through an API (for example, the Claude API).

## Quick comparison

| | Local model (Ollama) | Cloud model (Claude API) |
|---|---|---|
| **Privacy** | Data stays on your computer | Data is sent to the provider |
| **Cost** | No per-use charge; uses your hardware | Pay per use |
| **Quality** | Depends on the model size and your hardware; smaller models make more mistakes | Generally stronger on harder tasks |
| **Setup** | Install the app and download a model (a few GB) | Create an account and an API key |
| **Works offline** | Yes | No |
| **Speed** | Depends on your computer | Depends on the network and provider |

## How to decide

Start with the data, not the technology.

1. **Classify the data.**
   - *Public or fictional:* either option is fine.
   - *Internal:* check your organization's policy on sending data to third parties.
   - *Sensitive (personal, financial, legal):* prefer local, or get explicit approval for a cloud service.
2. **Match the model to the difficulty.** Extracting tasks from a transcript is a fairly easy job. Reasoning over long, complicated documents is harder and may need a stronger model.
3. **Test on your own task.** Run the same sample through each option and compare, as shown below.
4. **Keep a human in the loop** whichever you choose.

## Design for both

In my [meeting-action-items](https://github.com/Chace02/meeting-action-items) project, each model is one small function that takes a prompt and returns text. Switching between Ollama and Claude is one flag (`--backend`). That means:

- You can start local and move to cloud (or the reverse) without rewriting the tool.
- You can compare models on the same input.
- Tests use a fake model, so they run without either one.

## What my testing showed

On a fictional transcript with 7 real action items, a small local model (Llama 3.2, 3B) found all 7 after I tightened the prompt, but also added 2 wrong items. That is acceptable for a **draft that a person reviews**, and it is a reason not to automate sending. I have not yet compared it with larger local models or with Claude, and I won't claim which is better until I run that comparison.

## A simple hybrid approach

- Use a **local model** for first drafts of anything sensitive.
- Use a **cloud model** for non-sensitive work that needs more accuracy.
- Always run the same **review checklist** on the result.
