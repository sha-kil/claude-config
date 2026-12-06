# Good practices

Generic habits for writing code in any project. A project's own rules (architecture, layers, style) come first.

- **Store each fact once.** Don't add a field whose value can be worked out from other data, because the two can drift
  apart. Export a function that works it out instead, and keep it in the module that owns the knowledge it needs.
- **Reuse code**. Don't duplicate codes. Re-use any existing code whenver possible.
- **Add meaningful tests**. Only add tests that matters. Make sure we cover the important path. Don't add tests just for
  the sake of adding coverage.
- **Try using real coponent first before mocking**. If its cheap to use real thing, then don't use mock in tests.
- **Use American English spelling** everywhere: code, comments, docs, file names and commit messages (color, center,
  canceled, normalize, practice as a noun).
