# LLATTICE Commits

A commit message specification for LLATTICE repositories. Designed for
clarity, strict categorization, and email-based patch workflows.

Format

Every commit message must follow this structure:
```text
<type>(<scope>): <subject>

[optional body]
```

* `<type>`: Required. Defines the intent of the change (e.g., feat,
fix, dx).
* `(<scope>)`: Required. Identifies the affected domain or layer from the
allowed organization list.
* `<subject>`: Required. Short imperative summary in lowercase, without a
trailing period.
* `[body]`: Conditional. Required whenever the diff alone does not explain
why the change was necessary.

Quick Examples

```text
dx(editor): add .editorconfig file
```

```text
docs(readme): fix typo in mailing list address
```

```text
dx(editor): enforce lf line endings

Windows contributors were introducing CRLF line endings, causing
false-positive diffs across patch series.
```

Full Specification

The normative specification is maintained in reStructuredText:
* README.rst — Specification overview and structure
* types.rst — Allowed commit types
* scopes.rst — Mandatory scopes list
* body.rst — Guidelines on when to write a commit body
