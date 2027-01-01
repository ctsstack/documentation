# Daily Edition: a local model as an editor

*Status: in use for my own education since December 2026. It is scheduled to run nightly. Runs on my workstation. Personal tool.*

## The problem

There is far more AI material on video than one person can watch, and much of it is sensational or selling something. Recommendation feeds reward attention, not usefulness.

## What I built

A job that, once a day, replaces one private YouTube playlist with at most five videos, about an hour of viewing. A local language model chooses them, judging each against an editor brief I wrote: useful information per minute.

The run has six steps, and it writes to YouTube only at the last one:

1. **Collect** recent uploads from my subscriptions and from channels I name, plus search results for one "outside" place.
2. **Prefilter in code:** age, length, no live streams, nothing picked before.
3. **Triage** by title and description, only when the list is long.
4. **Assess** each shortlisted video from its transcript, or from its title and description when there is none.
5. **Select** the edition in one model call, then **validate it in code:** known video IDs only, caps enforced, durations re-read.
6. **Write** the playlist, its description and the records.

## The controls I keep

The model proposes; the lists and labels are mine.

- **Graded trust in channels.** A channel can be followed without a subscription, trusted enough to skip the title screening, or excluded outright. A trusted channel still has to earn each place; the model decides.
- **Must-include.** A video I name goes into the next edition whatever its score. It is still assessed and labelled, and it takes one of the five places.
- **One outside place.** At most one pick may come from search and not from my usual sources. That is the room left for discovery.
- **Feedback labels.** I mark picks worthwhile, redundant, too shallow, misleading or wrong subject. Recent labels go into the next selection. A channel that collects bad labels is flagged to the model, not silently dropped.
- **Vetting before following.** A separate command reports on a channel: what its videos ask the viewer to buy or join, how much real work they show, and how well they fit the brief. It is evidence, not a verdict, and it never edits the configuration.

## How it fails

Every failure has a name and a stated result. The job marks a missed or partial edition on the playlist itself, and records in its log any case where even that is refused.

- **Model down or output unusable:** the playlist keeps yesterday's videos, and its first line says today did not run.
- **Quota would not cover the write:** nothing is touched. The job checks before it starts writing.
- **A write stops part way:** the description opens with "INCOMPLETE EDITION".
- **No transcript available:** the edition says it was judged from titles only. The code sets that label, never the model.
- **Weak material:** fewer videos, or none, with the reason.

The first live run showed two of these. Transcript requests were refused from my network, and the edition declared itself title-only; the run then picked one video and said why the others were left out.

## Key decisions and trade-offs

- **Code states the facts; the model makes the judgment.** Durations, IDs, and the basis of each judgment are set by code. The model's selection is checked before anything is written.
- **A local model by default.** It is a 14-billion-parameter open model on a consumer graphics card. The job starts the model for the run and stops it afterwards. Any server that speaks the common chat-completions interface can replace it. A cloud model can be configured as a fallback; it is off by default, and the job never switches to it by itself.
- **A written brief is the standard.** The brief is a page of plain prose that I own and can change. The prompts and the code serve it.
- **Credentials stay out of the code.** They sit in a password-manager vault of their own, read through a read-only service account, with a single token in the operating system's credential store.
- **Tested without the network.** The test suite runs against stand-in YouTube and model servers. A dry run reads the real account and changes nothing.

## Where the pattern applies

The tool is small. The pattern is general: a written brief as the standard, code for facts and limits, a model for judgment, validation before any write, and labelled feedback from the reader.

The same shape fits any stream too large to read in full: research papers, contract or job leads, regulatory notices, a shared inbox. I have built it for video only.

## My role

I set the requirements, wrote the editor brief and ruled on the design. AI coding agents built it.
