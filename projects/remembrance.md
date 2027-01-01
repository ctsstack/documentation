# Remembrance: a prayer list as a deck of cards

*Status: live web app I use daily, with a small group of testers. Group sharing in development.*

## The problem

A prayer list kept as a document grows until it is no longer read. Requests are prayed for unevenly, and updates and answers are lost.

## What it does

A phone-first web app that turns the list into cards and deals them one at a time.

- **Cards** for a person, a household or a circumstance, each with one or more requests.
- **A log** of when each card was prayed for, with notes, updates and answers.
- **Two orders:** shuffled, or the card prayed for longest ago first.
- **On the phone only.** Each tester's list is kept on their own phone, in the browser's storage. There is no account, and the list is not sent to me. A backup goes only where its owner sends it.

## Key decisions and trade-offs

- **History may be erased, not rewritten.** Log entries are append-only. A note can be deleted whole, and a prayed time cannot be altered. In my own copy the database enforces this below the application.
- **One page, two stores.** My copy keeps its list on my server. The public copy is the same page, marked to keep the list on the device, and requires no server.
- **Unknown dates stay unknown.** The app does not invent a date it was not given.
- **Visits are counted; lists are not read.** The public page counts visits. It sends nothing from a list.
- **Not built yet:** working offline, and group sharing.

## My role

Creator and operator: I conceived it, specified it, directed the build, and run and support it. AI coding agents wrote the code to my specifications.
