<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 Samuel Marques de Oliveira Neto <gnufoxd@disroot.org>
-->

# LLATTICE Commit Specification `v1.0.0-beta.2`

> **Status:** `Pre-release / Beta` — This specification is currently in active validation. Incompatible changes may occur prior to the stable `v1.0.0` release.

---

## 1. Introduction

The **LLATTICE Commit Specification** is a strict, deterministic convention for structuring Git commit messages. Derived from the *Angular Commit Message Guidelines* and *Conventional Commits*, it is designed to eliminate taxonomic ambiguity, enforce contextual traceability through mandatory scopes, and ensure explicit signaling for breaking changes.

### 1.1. Universal Compliance
If a project or repository adopts the LLATTICE Commit Specification, **all** contributors (including maintainers, external contributors, and automated bots) **MUST** adhere to these rules without exception.

### 1.2. Semantic Versioning Integration
[Semantic Versioning 2.0.0 (SemVer)](https://semver.org "Semantic Versioning 2.0.0") **MAY** be used alongside this specification and is **STRONGLY RECOMMENDED**. When paired with SemVer, `fix` commits correlate to `PATCH` releases, `feat` commits correlate to `MINOR` releases, and any commit introducing a breaking change (`!` + `BREAKING-CHANGE:`) correlates to a `MAJOR` release.

---

## 2. Conformance & Key Words

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**", "**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be interpreted as described in [RFC 2119](https://ietf.org "RFC 2119").

---

## 3. Syntax & Structure

Every commit message **MUST** adhere to the following structural layout:

<!--
SPDX-SnippetBegin
SPDX-License-Identifier: 0BSD
SPDX-SnippetCopyrightText: 2026 LLATTICE Contributors
-->
```text
<type>(<scope>)[!]: <description>

[body]

[footer(s)]
```
<!-- SPDX-SnippetEnd -->

### 3.1. Structural Components
1. **Header (REQUIRED):** A single line containing `<type>`, `(<scope>)`, an optional `!`, a colon `:`, a single space, and `<description>`.
2. **Body (CONDITIONAL):** Separated from the header by exactly one blank line.
3. **Footer(s) (CONDITIONAL / OPTIONAL):** Separated from the body (or header, if no body is present) by exactly one blank line.

---

## 4. Specification Elements

### 4.1. Type (`<type>`) — REQUIRED
The `<type>` **MUST** be lowercase and **MUST** be selected exclusively from the following closed taxonomy:

| Type | Purpose | Negative Boundary (What it is NOT) |
| :--- | :--- | :--- |
| **`feat`** | **MUST** be used when a commit adds a new feature that affects the end user or consumer of the application or library. | Internal developer tooling (use `dx`). |
| **`fix`** | **MUST** be used when a commit patches a bug or unintended behavior that affects the end user or consumer of the application or library. | Fixes to CI pipelines (`ci`), build scripts (`build`), or tests (`test`). |
| **`perf`** | Improves runtime performance (latency, memory, throughput) without altering external behavior. | General code cleanup without measurable performance gains (use `refactor`). |
| **`refactor`** | Restructures production code without fixing a bug or adding a feature. | Formatting-only changes (use `style`) or test refactoring (use `test`). |
| **`test`** | Adds, updates, or refactors automated tests, mocks, or fixtures. | Changes to production logic required to make code testable (use `refactor`). |
| **`style`** | Purely cosmetic or formatting changes (whitespace, semicolons, import sorting) that do not affect code execution or AST. | Changes that alter code structure or logic (use `refactor`). |
| **`docs`** | Changes exclusively to documentation (READMEs, API docs, inline comments, guides). | Changes to contributor templates or issue forms (use `dx`). |
| **`build`** | Changes to the build system, bundling, packaging, or **production/runtime dependencies**. | Development-only dependencies or local linters (use `dx`). |
| **`ci`** | Changes to Continuous Integration/Deployment pipelines and remote automation (e.g., GitHub Actions, GitLab CI). | Scripts or hooks executed strictly locally by developers (use `dx`). |
| **`dx`** | Improvements to Developer Experience: linters, formatters, git hooks, devcontainers, local scripts, and **dev-only dependencies**. | Remote CI workflows (use `ci`) or production build tooling (use `build`). |
| **`ops`** | Operational, infrastructure, or deployment configuration outside application source code (e.g., Terraform, Kubernetes manifests). | Application runtime code (`feat`/`fix`) or CI pipeline definitions (`ci`). |
| **`revert`** | Reverts a previous commit. **MUST** reference the reverted commit hash(es) in the body or footer. | Partial manual rollbacks that introduce new logic (use `fix` or `refactor`). |
| **`legal`**| Changes to repository licensing, copyright headers, REUSE compliance, CLAs, or legal notices. | General project documentation or guides (use docs). |

### 4.2. Scope (`<scope>`) — REQUIRED
* A scope **MUST** be provided immediately after `<type>` with no whitespace.
* A scope **MUST** consist of a noun (or noun-based path) describing a section of the codebase enclosed in parentheses `(...)` (e.g., `fix(parser)`, `fix(drivers/uart)`).
* The scope **MUST NOT** be empty (e.g., `feat(): ...` is invalid).
* Scopes **MUST** be lowercase and **SHOULD** use `kebab-case` (or `/` for hierarchical paths) for multi-word identifiers.
* For repository-wide changes that do not map to a specific module, projects **SHOULD** use explicit global noun scopes such as `(repo)` or `(core)`.

### 4.3. Breaking Change Indicator (`!`) — CONDITIONAL
* An exclamation mark `!` **MAY** be placed immediately after the closing parenthesis of `<scope>` and before the colon `:` (e.g., `feat(api)!: ...`).
* The `!` indicator **MUST** be used if and only if the commit introduces a breaking change.

### 4.4. Description (`<description>`) — REQUIRED
* A description **MUST** exist immediately after the single space following `:` (e.g., `fix(drivers/uart): flush tx buffer properly before disabling peripheral`).
* **MUST** be written strictly in the **imperative mood** (e.g., *"add"*, *"fix"*, *"remove"* — not *"added"*, *"fixes"*, or *"removing"*).
* **MUST NOT** contain any uppercase characters (`A-Z`). Even proper nouns, acronyms, or identifiers **MUST** be written in lowercase (e.g., `add oauth2 support`, not `add OAuth2 support`).
* **MUST NOT** end with a period (`.`).
* **SHOULD** be 50 characters or fewer, and the entire header line **MUST NOT** exceed 72 characters.

### 4.5. Body — CONDITIONAL
* When present, the body **MUST** begin after one blank line following the description.
* **Requirement by Change Magnitude:** The author **MUST** include a body explaining the detailed *motivation* for the change depending on the magnitude of the change.
  * **Metric Prohibition:** Change magnitude **MUST NOT** be measured in raw metrics such as line count or character count; it **MUST** be evaluated by semantic complexity and architectural impact.
  * **Exceptions:** The body **MAY** be omitted for clear, self-explanatory changes, such as fixing typos or correcting erroneous constants/numbers in code that were already accurately documented (or vice versa). Automated tools (linters) **MAY** omit semantic magnitude checks; enforcement of this requirement is delegated to human code review or repository-specific policies.
* **Grammatical Mood:** The body **SHOULD** be written in the **imperative mood** when describing the changes applied, while the **indicative mood** **MAY** be used when explaining background context or problem symptoms.
* **Structure:** The body is free-form and **MAY** consist of an unlimited number of paragraphs separated by a single blank line (newline).
* Lines **SHOULD** be wrapped at 72 characters.

### 4.6. Footer(s) — CONDITIONAL / OPTIONAL
* One or more footers **MAY** be provided, beginning one blank line after the body (or after the description, if the body is omitted).
* **Syntax:** Each footer **MUST** consist of a word token, followed by the separator `:<space>` (`: `), followed by a string value (inspired by the *git trailer* convention).
* **Hyphenation:** A footer token **MUST** use `-` in place of whitespace (e.g., `Acked-by`, `BREAKING-CHANGE`). This unambiguously distinguishes the footer section from a multi-paragraph body.
* **Capitalization:** Standard footer tokens (such as `Fixes:`, `Signed-off-by:`, `Reviewed-by:`, `Acked-by:`, `NACKed-by:`) **MUST** start with an uppercase letter (Sentence-case), **except** `BREAKING-CHANGE:` which **MUST** be all uppercase, or tokens whose external specification dictates otherwise.
* **Multi-line Footers:** A footer value **MAY** span multiple lines. Every continuation line **MUST** begin with a single horizontal tab character (`\t`, `0x09`).
* **Breaking Change Footer (`BREAKING-CHANGE:`):**
  * When describing the new behavior or removal, the author **MUST** use the **present indicative mood** (e.g., *"The `user_id` field no longer exists"*).
  * When instructing consumers on how to adapt to the change, the author **MUST** use the **imperative mood** (e.g., *"Use `id` instead"*).

---

## 5. Validation, Atomicity & Governance Rules

Implementations, linters, and contributors validating LLATTICE commits **MUST** enforce the following rules:

1. **Strict Breaking Change Coupling:**
   * If `!` is present in the header, the footer **MUST** contain a `BREAKING-CHANGE: <description>` entry.
   * If a `BREAKING-CHANGE:` footer is present, the header **MUST** include `!` immediately after `(<scope>)`.
   * A breaking change **MAY** be introduced with any `<type>`.
2. **Strict Atomicity (Single-Type Rule):**
   * Each commit **MUST** represent a single logical change matching exactly one `<type>`.
   * If staged changes satisfy more than one `<type>` (e.g., introducing a `feat` alongside `ci` or `dx` updates), the author **MUST** revert/unstage and split the work into separate atomic commits.
3. **History Correction (`git rebase -i`):**
   * For unpushed commits or isolated feature branches prior to merge, `git rebase -i` **MUST** be used to amend commits that violate this specification rather than creating follow-up fixup commits. History rewriting **MUST NOT** be forced onto shared/protected branches (e.g., `main`).
4. **Extensibility & Scope Governance via Configuration (`.llattice.toml`):**
   * Projects **MAY** define a `.llattice.toml` file in the repository root to manage `<scope>` governance and extend `<type>` definitions.
   * **Global Scopes (`[global.scopes]`):** Define scopes shared across the repository. Each entry **MUST** specify `purpose`, `negative_boundary`, and a boolean `applies_to_all`:
     * If `applies_to_all = true`, the scope is valid for all types unless explicitly excluded via `disallowed_scopes`.
     * If `applies_to_all = false`, the scope **MUST NOT** be used unless explicitly listed in a type's `allowed_scopes`.
   * **Type Configuration (`[types.<type>]`):** Projects **MAY** configure existing types or define custom types (which **MUST** include `purpose` and `negative_boundary`). Types **MAY** declare `allowed_scopes` and `disallowed_scopes` arrays to filter `[global.scopes]`.
   * **Type-Exclusive Scopes (`[types.<type>.scopes]`):** Scopes declared under a specific type's `.scopes` table apply exclusively to that `<type>` and **MUST** define `purpose` and `negative_boundary`.
5. **Revert Traceability:**
   * Commits of type `revert` **MUST** reference the SHA hash(es) of the reverted commit(s) in the body or footer (e.g., `Refs: a1b2c3d`).

---

## 6. Design Rationale
* **Why was `chore:` removed?** Generic catch-all types obscure repository history and break automated changelog clarity. Splitting maintenance tasks into `dx`, `build`, `ci`, and `ops` guarantees unambiguous intent.
* **Why forbid all uppercase letters and periods in `<description>`?** Allowing exceptions for proper nouns or acronyms creates subjective edge cases. Strictly lowercase descriptions without trailing punctuation keep headers uniform and trivially verifiable by linters.
* **Why couple `!` and `BREAKING-CHANGE:`?** Requiring both ensures that breaking changes are immediately visible in `git log --oneline` scans while guaranteeing actionable migration instructions in the footer.
* **Why hyphenate footer tokens (`BREAKING-CHANGE:`)?** Standardizing on hyphenated tokens (`<token>: <value>`) maintains strict compatibility with *git trailer* parsers and prevents multi-paragraph commit bodies from being misparsed as footers.
* **Why require a single tab (`\t`) for multi-line footers?** Avoid counting spaces manually and ensure each continuation level is represented by a singly byte (`0x09`)

---

## 7. Specification Versioning

This specification adheres to [Semantic Versioning 2.0.0](https://semver.org):
* **MAJOR**: Incompatible changes to commit syntax, removal/renaming of existing types, or stricter validation rules that invalidate previously compliant commits.
* **MINOR**: Addition of new types, optional footer tokens, or clarifications that remain backward-compatible.
* **PATCH**: Typographical fixes, wording improvements, or additional examples that do not alter normative rules.
