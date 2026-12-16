# qupec-list-format design notes

These design notes explain why qupec-list-format keeps its list format report sorted, small and free of runtime dependencies.

Goal: list format for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Fallback chains decide what a user sees when a translation is missing, so this case is handled explicitly.
