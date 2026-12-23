---
name: iterative-refinement
description: "Improve output in rounds instead of one giant prompt."
---

# Iterative Refinement

Improve output in rounds instead of one giant prompt.

## Workflow

1. Start with a draft, then request specific changes one round at a time.
2. Point at the exact part to change and say what good looks like.
3. Keep what works by telling the model what not to change.
4. Restart fresh when the conversation has drifted into confusion.
5. Save the prompt version that worked so the result is reproducible.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
