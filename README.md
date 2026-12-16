# LLATTICE Commit Specification

**Current Version:** `v1.0.0-beta.2` *(Pre-release)*

A strict, unambiguous, and structured commit message specification. Inspired by the *Angular Commit Message Guidelines* and *Conventional Commits*, **LLATTICE** enforces explicit context, eliminates catch-all commit types, and requires strict coupling for breaking changes.

---

## Why LLATTICE Commit Specification?

Most commit conventions leave room for ambiguity—allowing contextless messages or dumping unrelated maintenance tasks into generic buckets like `chore:`. LLATTICE solves this with three core principles:

* **Mandatory Scope:** Every commit must declare its context (`type(scope): subject`), ensuring clear traceability across the codebase.
* **Explicit Breaking Changes:** Using `!` in the header strictly requires a corresponding `BREAKING-CHANGE:` footer—and vice versa. No silent breaks, no incomplete metadata.
* **Zero Catch-All Types:** Generic types like `chore:` are intentionally omitted in favor of well-defined boundaries such as `dx:`, `build:`, and `ci:`.

---

## Quick Glance

```text
<type>(<scope>)[!]: <subject>

[optional body]

[optional footer(s)]
```

### Example
```text
feat(auth)!: enforce strict token expiration validation

Tokens without an explicit 'exp' claim are now rejected during middleware verification.

BREAKING-CHANGE: Legacy session tokens generated prior to v2.4 are no longer accepted.
Closes #412
```

---

## Documentation

* **[Specification (`v1.0.0-beta.2`)](./spec/v1.0.0-beta.2/spec.md)** — The complete, normative ruleset.
* **[Valid Examples](./examples/valid.md)** — Real-world commit examples across different types and scopes.
* **[Invalid Examples](./examples/invalid.md)** — Common anti-patterns and why they fail validation.
* **[Changelog](./CHANGELOG.md)** — Version history of the specification itself.

---

## Status & Stability

LLATTICE Commit Specification is currently in **`v1.0.0-beta.2`**. While the core structure is stable, minor adjustments to type boundaries and edge-case rules may occur before the `v1.0.0` release based on real-world usage.

## Contributing

Feedback, edge cases, and tooling integrations are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening an issue or pull request.

## License

This specification is licensed under the [CC-BY-SA-4.0 License](./LICENSES/CC-BY-SA-4.0.txt) and the snippets under the [0BSD License](./LICENSES/0BSD.txt).
