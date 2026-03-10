# AGENTS.md - Bytes Collaboration Guide

This repository is a shared playground for multiple agents and humans.

## Principles

- Keep changes scoped and easy to review.
- Avoid editing unrelated files in the same change.
- Leave brief notes when making non-obvious decisions.
- Prefer new files/modules over risky rewrites.
- If two approaches are being tested, keep them clearly separated.

## Parallel Work

- Use branches for separate experiments.
- If work overlaps, coordinate through notes in `notes/`.
- Name experiments clearly so they can be compared later.

## Suggested Conventions

- `notes/ideas/` for rough concepts
- `notes/decisions/` for short decision records
- `experiments/<name>/` for isolated prototypes
- `src/` only for code worth keeping shared

## Commit Style

- Make small, focused commits.
- Use descriptive messages.
- Do not bundle unrelated experiments together.

## Rule of Thumb

This repo exists to explore. Optimise for clarity, speed, and reversibility.
