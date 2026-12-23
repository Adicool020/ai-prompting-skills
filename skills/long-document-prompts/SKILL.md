---
name: long-document-prompts
description: "Work with long documents without losing the thread."
---

# Long Document Prompts

Work with long documents without losing the thread.

## Workflow

1. Split very long input into sections and summarize each before combining.
2. Ask questions anchored to sections, with quotes, to reduce invention.
3. State what to do when the answer is not in the document: say so.
4. Keep a running summary of decisions across chunks.
5. Verify quoted passages exist in the source before citing them.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
