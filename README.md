# Tom Knopp · ctsstack

I design and run AI-assisted work with the rules set first: what an AI may see, how its output is checked, and who decides. Then I choose or build tools that keep to those rules, including models that run on local hardware. Before this, I spent decades in enterprise and federal solution design and technical pre-sales.

Most of my repositories are private. These pages describe what is in them: the problem each one addresses, how it is built, the decisions behind it, and its honest state. AI coding agents wrote most of the recent code to my specifications. I make the rulings and the merges, and an independent AI reviewer checks the work, before merge for anything other people use.

## Selected work

| Project | What it shows | State |
|---|---|---|
| [Coordination method for AI-assisted work](projects/coordination-method.md) | Running several AI agents on one body of work without losing control of decisions | Demonstrated; in daily use |
| [Governed document admission (CTS-Lite and Forge)](projects/governed-admission.md) | Proving what entered a record set, unaltered, and detecting tampering later | Demonstrated; prototype |
| [Evaluating a local model](projects/evaluation.md) | Testing whether a local model can do a real job before trusting it with one | Demonstrated, one test |
| [DCS, Document Context Search](projects/dcs.md) | A released local search tool that returns ranked passages in context, used beyond my own work | Released |
| [ctsstack Folio](projects/folio.md) | A shipped product whose privacy claims were checked against its code | Released, pilot-ready; development paused |
| [CTS governance](projects/governance.md) | Rules kept as a versioned corpus, where storage does not make information governed | In use |
| [Sieve](projects/sieve.md) | Explainable, reproducible triage of a document corpus, where a model may propose and only a person confirms | Prototype |
| [Runtime and CWT](projects/runtime-and-cwt.md) | A clean layer between tools and Windows, and a tool that restores a working context | Prototype |
| [Services platform and Time Audit](projects/services-platform.md) | A private services platform with a contract, invariants and a reference record service | Prototype; running daily, single operator |
| [Daily edition](projects/daily-edition.md) | A local model making editorial judgments against a written brief, with code checking every fact | In use; personal tool |

Each page gives its date and maturity: **demonstrated** (a run is on record), **prototype** (runs on my workstation), **released** or **in use**.

## Other repositories

- **CPSF (private service fabric):** the architecture documents behind the services platform. They cover the target architecture, an as-built assessment, architecture decision records, a gap and risk register, and an implementation plan.
- **WEN:** a floating launcher and control surface for Windows, built in 2025. It is parked, and the runtime layer above was designed to serve it.
- **Visualizations:** a concept visualization built from a declarative specification, validated first, into a self-contained web page; the build stops rather than produce a broken page.
- **Site:** the public website, [ctsstack.com](https://www.ctsstack.com).
