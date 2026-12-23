---
name: structured-output-prompts
description: "Get machine readable output you can actually parse."
---

# Structured Output Prompts

Get machine readable output you can actually parse.

## Workflow

1. Specify the exact schema: field names, types, and allowed values.
2. Ask for JSON only, with no prose around it, when a parser will read it.
3. Provide one short example of valid output in the exact shape.
4. Validate parsed output in code; never trust shape without checking.
5. Plan a fallback for malformed output instead of crashing.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, passwords, seed phrases, or other people's private data into an AI prompt; treat prompts as data that leaves your machine.
- Document what was actually done, with dates and versions, so results stay reproducible.
