# Governance

This document describes how decisions are made in the [AidOps](https://github.com/aidops) organization.

## Scope

AidOps maintains a shared vocabulary and tooling for humanitarian operations. Governance covers:

- The content of the schema (concepts, properties, vocabularies, profiles).
- The build pipeline and published artifacts.
- The public website at [schema.aidops.org](https://schema.aidops.org).
- The set of repositories in the AidOps GitHub organization.

Questions about specific deployments of AidOps in individual agencies are out of scope for this governance.

## Current model

AidOps is an early-stage project. Today it is maintained by a small core team, with contributions welcomed from any interested practitioner, engineer, or researcher.

### Roles

- **Maintainers**: people with write access to one or more repositories. Maintainers review pull requests, triage issues, cut releases, and keep the published site in sync with the repositories.
- **Contributors**: anyone who opens an issue, submits a pull request, or participates in discussions.
- **Adopters**: organizations that use AidOps definitions in their systems. Adopter feedback carries significant weight in prioritization.

The list of current maintainers is visible on GitHub as the members of the [AidOps](https://github.com/aidops) organization with the maintainer role.

### Decision making

For day-to-day work, maintainers make decisions through lazy consensus: a proposal (issue or pull request) is adopted if no maintainer objects within a reasonable review period.

For larger or contested decisions, maintainers seek rough consensus and document the decision in a short architecture decision record (ADR) in the affected repository.

Examples of decisions that warrant an ADR:

- Adding or removing a top-level concept category.
- Breaking changes to published vocabularies or artifacts.
- Changes to namespace, URI structure, or licensing.
- Changes to governance itself.

## Relationship to PublicSchema

AidOps depends on [PublicSchema](https://publicschema.org) for universal concepts (Person, Household, Profile, Instrument, ScoringEvent). That dependency is explicit and version-pinned.

- Changes that apply across public service delivery broadly (not only humanitarian use) should be proposed to PublicSchema.
- Changes that are specific to humanitarian assessment and operations belong in AidOps.
- When a concept or property starts in AidOps and proves useful beyond humanitarian work, maintainers may propose promoting it to PublicSchema.

## Stability and versioning

Published vocabulary items have a `maturity` field:

- **draft**: subject to change, signals early exploration.
- **candidate**: stable in shape, may still be refined based on adopter feedback.
- **normative**: stable, backward-compatible changes only, breaking changes require a major version bump and an ADR.

## Evolution of this document

AidOps governance will evolve as the community grows. Expected next steps, roughly in order:

1. Publish a public list of adopters and the concepts they use.
2. Formalize the schema proposal workflow (template, review milestones).
3. Establish an advisory group with representation from humanitarian agencies and technical implementers.
4. Adopt a more formal consensus-seeking process for normative-status items.

Proposed changes to this document follow the same process as other governance decisions: a pull request, discussion, and an ADR recording the rationale.
