# Letmeout

This Typst package targets both paged documents and HTML. Keep the core
exports in `lib.typ` and optional helpers in `letmeout-extras.typ`. Preserve
native paged output when adding HTML behavior.

For export work read the [HTML semantics](docs/html-semantics.md). Run
`python3 tests/check.py` and follow the [browser and release checks](CONTRIBUTING.md)
for the affected fixtures. Generated samples belong in `tests/output/`.
