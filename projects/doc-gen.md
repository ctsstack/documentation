# Doc Gen: Markdown in, PDF out

*Status: private web service in use since October 2026, including from a phone.*

## The problem

My notes are in Markdown. The documents I hand to other people have to be PDFs that look the same every time, and I want to produce one from whichever device I am holding.

## What I built

A FastAPI service that turns a Markdown note into a formatted PDF. A named style, which I call a register, decides the look.

- **Two ways in.** I can paste or upload Markdown, or pick a note from a folder the service can read. A filter finds a note among several thousand by part of its name, which is what a phone requires.
- **The pipeline.** The title and document facts are read from the note's header. Obsidian callouts and links are converted. Pandoc produces HTML, and WeasyPrint lays out the pages, with running heads and page numbers.
- **The result is returned, not stored.** The PDF comes back in the response and is not kept.

## Key decisions and trade-offs

- **It holds no state.** There is nothing to back up and nothing to move.
- **Read-only toward my notes.** The folders are mounted read-only. My notes are synchronized across several devices, and a second writer would put them at risk.
- **A requested path is treated as hostile.** The service resolves every path and refuses any that leaves its folder, and it reads Markdown files only.
- **Fonts are installed on purpose.** A missing font does not raise an error; the PDF is issued with a substitute, looking wrong, and no one is told. The fonts each register names are built into the service.
- **Honest about what is provisional.** The presentation standard behind the registers is not yet settled, and the page says so in a banner.

## My role

Product owner and operator. AI coding agents wrote the code to my specifications.
