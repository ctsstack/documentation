# Services platform and Time Audit

*Status: a private services platform running daily on my own network. Time Audit is its reference module. It has a single operator and is not packaged for others.*

## The problem

Personal records such as time, sleep and documents were scattered across files that several devices wrote. Entries were lost, and every new tool reinvented storage, backup and access.

## What I built

**A platform, separate from where it runs.** The platform is a service contract, a skeleton for new modules and the reference modules. The fabric is a private overlay network, a container host and the conventions that bind them. Moving to a VPS would change the fabric and leave the platform untouched.

- **A contract with module classes:** record services, projections, appliances and execution capabilities. A new record module starts from the skeleton and gets health checks, status, idempotent creates, soft deletes, backup and export without extra work.
- **The compose file is the manifest.** Each service declares labels, and Switchboard, the platform's status page, discovers the modules from them through the container runtime. It shows every module and its live health on one page. Adding a service adds it to Switchboard, with no second list to maintain.
- **Invariants:**
  1. One writer per domain, and it is the service.
  2. Data lives on the service's own disk, never on a synced path.
  3. Anything live talks to the API; files are only for exports.
  4. Clients hold no business logic.
- **Credentials are injected at start-up from a password manager and never written to disk.** A start without them stops with an instruction, instead of quietly running on empty values.
- **A preflight check** came out of an outage that took three hours to diagnose. The operating system silently dropped a network address while still reporting it. The check now names the cause in a second.

**Time Audit,** the reference record service, holds time intervals and sleep data, with coverage and gap analysis. Its rules are kept as a numbered decision log, for example:
- the service is the only writer;
- deletes are soft;
- the client chooses each entry's ID, so a phone that queued entries offline can replay them any number of times and each lands exactly once.

Other modules include a document generator (Markdown to styled PDF, with read-only access to my notes), a habit tracker, Switchboard, and a business-records appliance with a read-only projection.

## Known limits

- **Access control is the network itself,** which suits a single operator. A redesign is planned before a second person uses it.
- **Two documents claim to be the service contract,** and which controls is an open, recorded decision.

## My role

Architect and operator: I set the contract and its invariants, ruled on each module, and run the platform.
