# Evaluating models and search

*State: hand-run tests on my own documents. Not repeated on client data.*

## The problem

"Can a model do this job?" is usually answered by impression. It needs a test designed before the result is seen.

## Local-model classification

- **Test:** can a small language model, running on a consumer graphics card, sort a folder of documents into categories that I defined?
- **Method:** I wrote the categories first, ran a sample through the model, and judged every result myself.
- **Result:** most suggested categories were accepted, at around a second per file. Two system hangs were traced to the model host's default settings, not to the model.
- **Lesson:** a file of account-recovery codes was in the first sample. The codes were replaced and the outputs scrubbed. Since then, an exclusion list is applied before any file meets a model. That is now the first step I would take with any client.

## Explainable search (DCS)

DCS is a local document search tool for PDF, Word, OpenDocument, text and Markdown files. It does exact word and phrase search, ranks passages with BM25, and shows each match in context. It is distributed as a Windows installer.

- **Semantic and AI modes are in the interface, disabled and marked planned.**

## Key decisions and trade-offs

- **Judge before you build.** The categories were fixed before any result was seen, so "it feels better" does not count.
- **Keyword first.** Plain ranking is explainable and fast. Smarter modes must earn their place.

## My role

I designed the model test and judged every result, and set the search design.
