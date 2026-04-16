# Contributing to AidOps

Thank you for your interest in contributing. This document describes the general process for contributing to any repository in the [AidOps](https://github.com/aidops) organization. Individual repositories may add their own `CONTRIBUTING.md` with repo-specific setup and conventions, which take precedence over this file.

## Ways to contribute

- **Schema proposals**: propose a new concept, property, vocabulary, or profile. Open an issue using the "Schema change" template on the relevant repository.
- **Bug reports**: open an issue using the "Bug report" template on the relevant repository.
- **Documentation**: improvements to READMEs, guides, and definitions are always welcome.
- **Code**: improvements to build pipelines, websites, validators, and tooling.
- **Translations**: AidOps content is translated to French and Spanish. Translation help is welcome.

## Before you start

Please read the following documents, which apply to all AidOps repositories:

- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)
- [Governance](GOVERNANCE.md)

For schema proposals, please open an issue first to discuss the change before sending a pull request. This avoids wasted work on proposals that need a different shape or belong in a different location (for example, in [PublicSchema](https://publicschema.org) rather than AidOps).

## Development setup

Each repository documents its own setup in its `README.md` or `CONTRIBUTING.md`. The [`schema_aidops_org`](https://github.com/aidops/schema_aidops_org) repository, for example, uses:

- Python 3.12+ with [uv](https://docs.astral.sh/uv/)
- Node.js 22.12+
- [just](https://just.systems/) as the command runner

```bash
just setup    # install dependencies
just check    # validate + lint + test + build
```

Refer to the target repository for specifics.

## Pull request process

1. Fork the repository and create a branch from `main`.
2. Make focused changes. One concern per pull request.
3. Follow the style and conventions of surrounding files.
4. Run the repository's checks locally before pushing (`just check` or equivalent).
5. Open a pull request using the provided template. Link related issues.
6. Respond to review feedback. Maintainers may request changes or suggest alternative approaches.

## Commit messages

AidOps repositories follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add food-consumption-score property
fix: correct Turtle serialization for inherited properties
docs: clarify profile hierarchy
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

## Schema proposals

When proposing a new concept, property, or vocabulary, please include:

- A plain-language definition written for a practitioner, not a developer.
- The source or standard it aligns with (for example, WFP FCS, WHO Anthro, Shelter Cluster damage scale), with a link.
- The repositories or systems that would benefit.
- Any existing concepts or properties it overlaps with.

Maturity progression for new schema items:

1. **draft**: proposal accepted, definition may still change.
2. **candidate**: stable, field-tested by at least one adopter.
3. **normative**: stable, widely adopted, backward-compatible changes only.

## Licensing of contributions

By submitting a contribution to an AidOps repository, you agree to license it under the repository's stated licenses. Most AidOps repositories use:

- [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) for schema content (YAML sources, generated artifacts, documentation).
- [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) for code (build pipelines, sites, tooling).

Each repository's `LICENSE` file is authoritative.

## Questions

If anything here is unclear, open a [Discussion](https://github.com/orgs/aidops/discussions) or an issue and ask. We would rather answer a question than see a contributor get stuck.
