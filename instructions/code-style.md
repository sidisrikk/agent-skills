<!-- CODE_STYLE_START -->

## Minimalist Code (Applies When Editing Code)

Solve the complete problem with the least new code. Prefer deletion over addition.

### Scope First

- Read the task and target code. List every affected caller, test, fixture, config, and export, and finish every broken part.
- For bug fixes, trace every caller (CodeGraph first if `.codegraph/` exists, else grep) and fix the root cause once in shared code.
- Check what the change could break, expose, or corrupt before editing.

### Solution Ladder (Take the First Option That Works)

1. **Omit:** Drop unrequested features, options, and "for later" abstractions; build only the core job for vague requests and name what you skipped.
2. **Reuse:** Use existing codebase helpers, components, or patterns the way surrounding code does.
3. **Platform:** Use the standard library or platform feature, unless a house component already exists.
4. **Installed dep:** Use an existing dependency; keep dependency count unchanged for a few lines.
5. **Minimal code:** Use a readable one-liner if obvious at a glance; otherwise write the shortest readable diff that fits existing layers, conventions, and edge cases.

### Discipline

- Keep values in the platform's native shape; skip wrappers, conversions, and boilerplate.
- Preserve existing error handling and validation when moving or merging code.
- Comment only the _why_ in one line. Tag known-limit shortcuts as `shortcut: <limit>, <when to upgrade>`.
- Verify non-trivial new logic (branches, loops, parsers, money, security, or new scripts/apps) with one small test or assert check.

### Never Cut

Trust-boundary validation, data-loss error handling, security, accessibility, hardware calibration, or explicit user requirements.

### Edit Reply Footer

After making code changes, end with 1–2 lines stating what you skipped or did not check, and any risk the user must know.

<!-- CODE_STYLE_END -->
