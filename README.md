# BAML Syntax Highlighting for Orca

TextMate syntax highlighting and editor configuration (comments, brackets, auto-closing pairs) for [BAML](https://github.com/BoundaryML/baml) (`.baml`) files in [Orca](https://onorca.dev).

## Install

Using the Orca CLI:

```sh
orca plugin install BoundaryML/orca-baml-plugin
```

Or in Orca: **Settings → Plugins → Install from GitHub** and enter `BoundaryML/orca-baml-plugin`.

Because this is a data-only syntax plugin (`execution: "data"`), it installs and enables without requiring code execution permissions.

## License

Apache-2.0

---

This repository is a **read-only mirror**, generated from [`typescript2/pkg-grammar`](https://github.com/BoundaryML/baml/tree/main/typescript2/pkg-grammar) in the BAML monorepo by its `sync-grammar-mirror` workflow. Do not edit files or open pull requests here — changes land automatically when the grammar changes upstream. Report issues in [BoundaryML/baml](https://github.com/BoundaryML/baml/issues).
