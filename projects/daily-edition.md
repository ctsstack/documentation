# Daily edition: a local model as an editor

*State: built in December 2026 and in use for my own learning. Runs on my workstation. Personal tool.*

## The problem

There is far more AI material on video than one person can watch, and much of it is sensational or selling something. Recommendation feeds reward attention, not usefulness.

## What I built

A job that, once a day, replaces one private YouTube playlist with at most five videos. A local language model chooses them, judging each against an editor brief I wrote: useful information per minute.

The run has six steps, and it writes to YouTube only at the last one:

1. **Collect** recent uploads from my subscriptions and from chosen channels.
2. **Prefilter in code:** age, length, no live streams, nothing picked before.
3. **Triage** by title and description, only when the list is long.
4. **Assess** each shortlisted video from its transcript, or from its title and description when there is none.
5. **Select** the edition in one model call, then **validate it in code:** known video IDs only, caps enforced, durations re-read.
6. **Write** the playlist, its description and the records.

If anything fails before the last step, yesterday's edition stays in place, and the log names the fix.

## Key decisions and trade-offs

- **Code states the facts; the model makes the judgment.** Durations, IDs, and whether a judgment rests on a transcript or only on a title are set by code, never by the model. The model's selection is checked before anything is written.
- **A local model by default.** It is a 14-billion-parameter open model on a consumer graphics card. A cloud model can be configured as a fallback, but it is off by default, and the job never switches to it by itself.
- **My feedback steers it.** I label picks (worthwhile, redundant, too shallow, misleading, wrong subject), and recent labels go into the next selection. A channel that collects bad labels is flagged to the model, not silently excluded.
- **Evidence, not verdicts.** A vetting command reports on a channel before I follow it: how its videos ask the viewer to buy or join something, how much real work they show, and how well they fit the brief. It never changes the configuration itself.
- **Credentials stay out of the code.** They sit in a password-manager vault, read through a read-only service account, with a single token in the operating system's credential store. A dry run reads everything and changes nothing.

## My role

I set the requirements, wrote the editor brief and ruled on the design. AI coding agents built it.
