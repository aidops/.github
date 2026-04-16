<p align="center">
  <a href="https://schema.aidops.org">
    <img src="https://schema.aidops.org/images/social-preview.png" alt="AidOps, shared definitions for humanitarian aid" width="640">
  </a>
</p>

<h1 align="center">AidOps</h1>

<p align="center">
  <strong>Shared definitions and operational tooling for humanitarian aid.</strong><br>
  <a href="https://schema.aidops.org">schema.aidops.org</a>
</p>

---

## What is AidOps?

AidOps is an open initiative to align how humanitarian and social-protection organizations describe the people they serve, the assessments they run, and the outcomes they record.

Humanitarian programs collect remarkably similar data (food security, anthropometry, shelter damage, livelihoods) yet model it differently in every system. The cost is paid by the people at the end of the line: duplicated assessments, lost history, slow referrals across agencies.

AidOps provides:

- **A shared vocabulary** of concepts, properties, and controlled values, grounded in established standards (WFP, FAO, WHO, FANTA, Shelter Cluster, IOM DTM).
- **Assessment profiles** that bundle item-level instrument responses with canonical scoring outputs.
- **Open, machine-readable artifacts** (JSON, CSV, XLSX, JSON-LD, Turtle, SHACL) that systems can adopt incrementally.

It is built on [PublicSchema](https://publicschema.org), which supplies the universal core (Person, Household, Profile, Instrument, ScoringEvent). AidOps extends that core with humanitarian-specific profiles, properties, and vocabularies.

## Repositories

| Repo | Purpose |
|---|---|
| [`schema_aidops_org`](https://github.com/aidops/schema_aidops_org) | Vocabulary sources (YAML), build pipeline, and the schema.aidops.org website. |

More repositories will be added as the ecosystem grows (integration libraries, validators, reference data tooling).

## Who is this for?

- **Humanitarian practitioners** looking for canonical definitions of the assessments they already run.
- **Data and integration engineers** who build, maintain, or connect assessment systems.
- **Researchers** working on indicators, measurement, and interoperability.
- **Program designers** coordinating multi-agency responses.

## Get involved

- Browse the schema at [schema.aidops.org](https://schema.aidops.org).
- Read the [contribution guide](https://github.com/aidops/.github/blob/main/CONTRIBUTING.md).
- Open an issue on the relevant repo to propose a new profile, property, or vocabulary.
- Report vulnerabilities following our [security policy](https://github.com/aidops/.github/blob/main/SECURITY.md).

## License

- Schema content (vocabularies, profiles, generated artifacts): [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
- Code (build pipelines, sites, tooling): [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)

See each repository for specifics.
