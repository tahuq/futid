# futid design notes

These design notes explain why futid keeps its grandfathered lint report sorted, small and free of runtime dependencies.

Goal: grandfathered lint for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
