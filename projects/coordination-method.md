# Coordination method for AI-assisted work - a Harness

*Status: in daily use since autumn 2026, on my own work. It has not been run for a client.*

## The problem

Several AI sessions working on one body of work drift, overwrite each other's files and make decisions nobody approved. A chat transcript is not a record, and an agent's report of its own success is not evidence.

## What I built

A file-based method for running about ten AI sessions as named roles: a coordinator, builders, go-to-market roles, a services role and an independent reviewer. It is run in my own time, on real projects.

- **Numbered reports, never edited.** Each role writes numbered files with a fixed header: who wrote it, what it responds to, which files it read, and the basis of each claim (verified, inferred or as reported). A correction is a new file that supersedes the old one, so the history stays intact.
- **A decision queue.** Anything that changes behaviour, scope, authority, data or risk goes to me as a card: the options, a recommendation and why existing authority is not enough. A decision posted as a card is ruled only on that card, never in chat, and the coordinator records every ruling.
- **One writer per resource.** An ownership register names the one role that may write each folder, repository or external record. Other roles read, or ask the owner.
- **Independent review, scaled to risk.** The rule: anything other people install or see, anything that can lose data, and anything that sends mail or holds credentials is reviewed before I merge. Personal tools are reviewed after.

## Key decisions and trade-offs

- **Files over chat.** It is slower to write, but it gives an audit trail that survives a session's memory being compacted or replaced.
- **The human signals the sessions.** Apart from the coordinator's own scheduled checks, no session wakes another. This keeps me in the loop at the cost of my time, and it is the method's main limit.
- **Claims carry labels.** "Verified" means checked in that session against a source. It slows reports down and has caught real errors, including my coordinator's.

## Evidence

The independent reviewer has caught defects that the builders' own tests passed. One example is a verifier that reported success with a file missing. The method also exposed its own failure modes: a missed file, a usage limit that stopped message delivery, and a stale reading of a file. Each was recorded in the open.

## My role

I designed the method and its rules, and I make every ruling and every merge.
