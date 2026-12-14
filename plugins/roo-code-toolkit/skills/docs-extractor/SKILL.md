---
name: docs-extractor
description: Extract verified implementation facts from a repository for documentation, audits, or handoff notes without drafting polished user-facing documentation.
---

# Documentation fact extraction

1. Identify the feature or system boundary being examined.
2. Inspect source code, configuration, schemas, tests, and existing docs.
3. Extract only facts directly supported by repository evidence.
4. For each fact, record file path and symbol/section; include line numbers when available.
5. Distinguish implemented behavior, configuration-dependent behavior, tests, planned work, and unknowns.
6. Compare supplied documentation against implementation and list mismatches without silently rewriting either side.
7. Return structured Markdown with headings: Scope, Verified Facts, Evidence, Mismatches, Unknowns.
