---
name: evaluating-prompt-quality
description: "Measure whether a prompt change actually helped."
---

# Evaluating Prompt Quality

Measure whether a prompt change actually helped.

## Workflow

1. Keep a small set of test inputs with known good outputs.
2. Change one thing at a time and rerun the same tests.
3. Score correctness, format, and completeness separately.
4. Watch for regressions on edge cases, not only average quality.
5. Record prompt versions with dates so improvements stay traceable.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
