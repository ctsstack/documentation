# ctsstack Folio

*Status: Windows release with a public download page. An independent AI reviewer checked its privacy claims against the code. First outside testers invited; development paused while I await feedback.*

## The problem

Someone has to hand a body of files to someone else, such as a successor, an auditor or an insurer, and cannot say what is in it. They will not upload the files anywhere, and they have no IT help.

## What it does

Folio catalogs a folder in place:
- one Markdown record per file, holding its metadata and the user's tags;
- change detection on rescan;
- a printable inventory with a spreadsheet, to hand to the other person.

It never opens file contents, never changes or moves a file, and makes no outside network connections. It runs from a zip on Windows, without admin rights.

## Key decisions and trade-offs

- **Every public claim was checked against the code** by an independent reviewer for the current releases, and the hash of the published download was matched to the one on the page.
- **Metadata only.** Not reading contents limits what Folio can know, but it makes the promise simple to keep and simple to verify.
- **Plain Markdown records.** The catalog stays readable without Folio.
- **Windows only, for now.** That excluded some testers, a cost I accepted.

## My role

Product owner: I set the scope and the privacy promise, ruled on each slice, and released it.
