# Governed document admission (CTS-Lite and Forge)

*State: prototype on my workstation, independently rechecked and reproduced. Never installed elsewhere. Part of CTS, on hold since 10 December 2026; the demonstration has been paused since 14 November 2026.*

## The problem

When documents feed an AI system, nobody can later say which version went in, whether it was altered since, or what produced the metadata attached to it.

## What I built

A pipeline that turns files into governed records:

1. **Capture:** a file is copied to durable storage, with a record of how it was acquired.
2. **Admission:** it is given a permanent identity and a content hash, checked, and recorded in a ledger.
3. **Delivery:** a copy goes to a working folder, and a receipt goes to a separate evidence store.
4. **Verification:** a read-only check reports any record that was altered or is missing, and repairs nothing.

Metadata comes from a model running on the same machine. The exact model is recorded with every result, and model output is labelled as such, never trusted as fact.

## Key decisions and trade-offs

- **Verification never repairs.** A silent repair hides tampering. Reporting it puts the decision with a person.
- **Records and working copies are kept apart,** so editing a working copy cannot change the record.
- **A local model, recorded per result.** Slower than a hosted model, but nothing leaves the machine, and every result can be traced to what produced it.

## Evidence

An independent reviewer rechecked a demonstration run. The run was then reproduced from templates on the same machine. A deliberate tamper test named the altered and missing items and repaired nothing.

## My role

Architect: I set the requirements and authorized each run. The internal governance design is not described here.
