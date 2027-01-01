# Tom Knopp · ctsstack

I design and run AI-assisted work with the rules set first: what an AI may see, how its output is checked, and who decides. Then I choose or build tools that keep to those rules, including models that run on local hardware. Before this, I spent decades in enterprise and federal solution design and technical pre-sales.

Most of my repositories are private. These pages describe what is in them: the problem each one addresses, how it is built, the decisions behind it, and its honest state. AI coding agents wrote the code for these tools to my specifications. I made every ruling and every merge, and a separate, often adversarial, AI reviewer checks the work before any merge to a tool that others use.

A one-page summary of this work, with my background, is in the [portfolio](portfolio.md).

## Selected work

| Project | What it shows | Status |
|---|---|---|
| [Coordination method for AI-assisted work - a Harness](projects/coordination-method.md) | Running several AI agents on one body of work without losing control of decisions | In daily use since autumn 2026 |
| [CTS-Lite, governed document admission](projects/governed-admission.md) | Proving what entered a record set, unaltered, and detecting tampering later | Demonstration on my workstation, independently rechecked and reproduced |
| [Local-model classification test](projects/evaluation.md) | Testing whether a local model can do a real job before trusting it with one | One hand-run test on my own documents |
| [DCS - Document Context Search](projects/dcs.md) | A released local search tool that returns ranked passages in context, used beyond my own work | Released with a Windows installer; in use beyond my own work |
| [ctsstack Folio](projects/folio.md) | A shipped product whose privacy claims were checked against its code | Windows release with a public download page; development paused while I await feedback |
| [Daily Edition](projects/daily-edition.md) | A local model making editorial judgments against a written brief, with code checking every fact | In use for my own education since December 2026; scheduled to run nightly |
| [Switchboard](projects/switchboard.md) | One status page for every service, discovered from the services' own labels | In daily use as the status page of my services platform |
| [Doc Gen](projects/doc-gen.md) | Markdown notes turned into consistently formatted PDFs from any device | Private web service in use since October 2026 |
| [Remembrance](projects/remembrance.md) | A phone-first app that turns a prayer list into cards | Live web app I use daily, with a small group of testers |
| [AI-maintained CRM](projects/ai-maintained-crm.md) | Contact and meeting records that AI sessions maintain under written rules | Self-hosted Dolibarr in daily use |
| [CTS governance](projects/governance.md) | Rules kept as a versioned corpus, where storage does not make information governed | In use |
| [Sieve](projects/sieve.md) | Explainable, reproducible triage of a document corpus, where a model may propose and only a person confirms | Prototype |
| [Runtime and CWT](projects/runtime-and-cwt.md) | A clean layer between tools and Windows, and a tool that restores a working context | Prototype |
| [Services platform and Time Audit](projects/services-platform.md) | A private services platform with a contract, invariants and a reference record service | Prototype; running daily, single operator |

Each page gives its date and maturity: **demonstrated** (a run is on record), **prototype** (runs on my workstation), **released** or **in use**.

## Other repositories

- **CPSF (private service fabric):** the architecture documents behind the services platform. They cover the target architecture, an as-built assessment, architecture decision records, a gap and risk register, and an implementation plan.
- **WEN (Workspace Express Nexus):** a floating launcher and control surface for Windows, built in 2025; the runtime layer above was designed to serve it.
- **Visualizations:** a concept visualization built from a declarative specification, validated first, into a self-contained web page; the build stops rather than produce a broken page.
- **Site:** the public website, [ctsstack.com](https://www.ctsstack.com).
