---
name: few-shot-examples
description: "Teach the pattern with examples instead of longer explanations."
---

# Few Shot Examples

Teach the pattern with examples instead of longer explanations.

## Workflow

1. Pick two to four examples that cover the common cases and one edge case.
2. Keep examples consistent in format so the model copies the format, not noise.
3. Use realistic data in examples, not placeholder lorem ipsum.
4. Order examples from typical to tricky.
5. Remove examples that contradict your written instructions.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
