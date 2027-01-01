# AI-maintained CRM

*Status: self-hosted Dolibarr in daily use. AI sessions log meetings and interactions, and perform email tasks as directed.*

## The problem

Contact and meeting records are only useful when they are current, and keeping them current is repetitive work that gets skipped.

## What I set up

Dolibarr, an open-source ERP and CRM, running on my own services platform as the business system of record for ctsstack LLC. AI sessions keep it current under rules I wrote.

- **What the AI sessions do.** They log each meeting and interaction I report. Any other change requires my direction each time.
- **How they work.** They search for an existing record before adding one, and read back what they saved.
- **What stops them.** They never delete a record and never handle a password or a key. They work only in a session I have signed in to.
- **A read-only board.** A separate page shows the pipeline and open items. It reads the CRM through a dedicated read-only user.

## Key decisions and trade-offs

- **A third-party application, declared as one.** It is not wrapped to look like one of my own services. Its versions are pinned, and its data is confined to its own storage.
- **Not the newest release.** I chose the last patch of the previous major version over a release that was five days old. A first release of an ERP is not where business records go.
- **A restore that was tested.** The backup was restored in a drill before the system carried real records.
- **Secrets stay in a password manager.** They are supplied when the system starts and are never written to a file. A missing secret stops the start; it is not replaced with an empty value.
- **Reasoning stays out.** The CRM holds operational records. Rationale and decision history remain in my notes.

## My role

I set the rules for what AI sessions may create or change, and I run the system.
