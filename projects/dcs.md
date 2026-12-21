# DCS: Document Context Search

*State: released as a Windows installer at version 1.3, and used by people other than me.*

## The problem

File search tells you which file contains a word. It does not tell you why that file matters. The answer is in the surrounding text, so you open files one at a time to find it. And many people will not send their documents to a cloud service to search them.

## What it does

DCS searches inside PDF, Word, OpenDocument, text and Markdown files on a Windows PC. It returns passages, not just file names.

- **Passages in context,** with the amount of surrounding text adjustable. A double-click opens the file at the place the match was found.
- **Ranked by BM25** at the passage level, so a passage that genuinely concerns the term outranks one that merely repeats it.
- **A cache that knows when it is stale.** It is keyed to a signature of every eligible file's path, modification time and size, so any addition, deletion, rename or edit is detected.
- **Results export** to Markdown, plain text, HTML or PDF.
- **Delivered as a per-user Windows installer** that needs no administrator rights, with a portable build as well. Licensed AGPL-3.0.

## Key decisions and trade-offs

- **Local only.** There is no network code; nothing leaves the machine. The cost is that no hosted model can help with the search.
- **Keyword first, deliberately.** Exact word and phrase search with BM25 is explainable and fast. Semantic and AI modes are in the interface, disabled and marked as planned, until they are justified.
- **A judged query set** is the gate any future ranking change must pass: queries graded against a corpus.
- **Known limits, stated in the product:** Windows only, and text-based PDFs only (no OCR yet).

## My role

Product owner: I set the scope and the local-only rule, and released it. AI coding agents built it under my direction.
