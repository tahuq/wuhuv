# wuhuv design notes

These design notes explain why wuhuv keeps its nosniff sort report sorted, small and free of runtime dependencies.

Goal: nosniff sort for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers sniff content and may ignore a declared type unless nosniff is set, so this case is handled explicitly.
