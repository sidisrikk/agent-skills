<!-- CODE_SEARCH_START -->

## Code Search

When `.codegraph/` exists at the repo root, query CodeGraph BEFORE searching or reading files to locate code, trace call chains, or check the impact of a change. If it is absent, skip CodeGraph — indexing is the user's decision.

- **CodeGraph:** `codegraph explore "<symbol names or question>"` architecture, code relationships, call chains,
  dependencies and impact analysis.
- **LSP:** exact references and type information; check references before a rename or signature change.
- **`ast-grep`:** syntax-aware pattern matching and structural refactoring.
- **`rg`:** exact strings, regex, errors, and configuration.
- **`fdfind`:** files by name, extension, or path.

<!-- CODE_SEARCH_END -->
