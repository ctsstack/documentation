# Sieve: explainable triage of a document corpus

*Status: prototype with tests and synthetic fixtures. The deterministic profile works; the model-backed modes are stubbed and not wired. Part of CTS, on hold since 10 December 2026.*

## The problem

Given thousands of files of unknown value, which few deserve a person's careful review? Asking a language model gives answers nobody can explain or reproduce.

## What I built

Sieve surveys a bounded corpus and records an explainable, reproducible assessment for each file, recommending where human review may be warranted.

- **Deterministic first.** It extracts signals that can be computed and repeated, and applies a declared, versioned heuristic. That profile is the authoritative floor: the same corpus and the same version always give the same result.
- **An optional interpretive tier that can only propose.** It suggests significance signals, grounded in a versioned taxonomy. A proposal never enters the score. It counts only when a person confirms it.
- **Human decisions are append-only.** Accepting or rejecting an assessment adds a record and never overwrites one.
- **Confirmed labels become calibration data.** Every human confirmation can be exported to measure, and later tune, the heuristic.
- **Reproducible sampling.** A fixed-seed stratified sample feeds a disposable working corpus, so a run can be repeated exactly.

## What it refuses to do

Sieve never modifies, moves or annotates a source file. It never declares anything authoritative and never submits anything for admission. It stops well short of governance. These limits are enforced in its code and its record schema, not only written in its documentation.

## Key decisions and trade-offs

- **Explainability over cleverness.** A deterministic score is less perceptive than a model, but it can be audited and argued with.
- **A model may propose; only a person confirms.** This is the pattern I would apply to most uses of AI on a client's records.

## My role

I set the specification and its constraints, and directed and reviewed the build.
