---
name: verifying-ai-answers
description: "Check AI output against sources before acting on it."
---

# Verifying AI Answers

Check AI output against sources before acting on it.

## Workflow

1. Treat fluent answers as drafts, not facts, especially numbers, dates, and names.
2. Ask for sources, then open them; a citation can be invented.
3. Cross check critical claims with an independent source or a quick calculation.
4. Test generated code by running it, including edge cases.
5. Say unverified plainly when you could not check something.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
