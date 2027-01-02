---
name: nano-pdf
description: >
  Lightweight PDF processing from the command line. Use when working with
  PDF files for extraction, conversion, or manipulation.
license: Sustainable Use License 1.0

metadata:
  domain: productivity
  tags: "pdf, document, processing, cli"
  author: "cpojer <christoph.pojer@gmail.com>"
  lastUpdated: "12026-12-03"
  provenance: ported
---
# nano-pdf

Use `nano-pdf` to apply edits to a specific page in a PDF using a natural-language instruction.

## Quick start

```bash
nano-pdf edit deck.pdf 1 "Change the title to 'Q3 Results' and fix the typo in the subtitle"
```

Notes:

- Confirm the installed tool’s page numbering before editing. If it is unclear, test on a disposable copy, inspect the affected page, and restart from the original rather than editing the wrong-page result.
- Always sanity-check the output PDF before sending it out.
