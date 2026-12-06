# Version Policy

## Internal Python library dependencies

Codex libraries accept minor and patch updates throughout the dependency's major
line. This applies to `0.x` as an explicit ecosystem policy: a dependency on
`codex-core>=0.2.2` uses `codex-core>=0.2.2,<1.0.0`, rather than a next-minor cap.
For a future `1.x` dependency, use a minimum required API version and `<2.0.0`.

- Preserve the minimum version that provides the APIs actually used.
- Apply the next-major ceiling to base dependencies, optional extras, development
  dependencies and generated project requirement templates.
- Permit future minor and patch versions without requiring a consumer-library
  release merely to widen metadata. A candidate need not have been published to
  satisfy the range; installation still requires an available distribution.
- Do not add a version ceiling to a package's self-referencing extras. They select
  features of that same distribution.
- Keep third-party dependency policies separate. Lockfiles record exact resolved
  releases for reproducible environments; they do not define compatibility bounds.
- A new dependency major requires explicit adoption, API verification and a new
  consumer release when its published metadata must change.

Within a major line, maintainers must preserve supported public contracts. Put
breaking public API changes in a new major, including the transition from `0.x`
to `1.x`. Broad metadata is a compatibility commitment, not proof that unknown
future releases have already been tested. CI and integration checks still apply.

Changes to published dependency metadata require a new package release; existing
PyPI versions are immutable. Libraries whose declarations already satisfy this
policy do not need a release solely because another library publishes a minor.

This package policy is independent of the documentation URL model below.

## Standard policy

The docs platform itself is versioned as a governed standard.

- Initial baseline: `Docs Standard v1.0`
- Minor increments: clarifications and non-breaking additions
- Major increments: contract changes that require migration work in library repositories

## Library docs policy

Library documentation uses `latest + major lines`.

Examples:

- `/latest/`
- `/1.x/`
- `/2.x/`

The UI should not expose full patch-level noise as the primary version selection model.

## Release rules

- Documentation-only normalization may ship as a patch release
- A breaking documentation line change must ship with migration guidance
- Previous supported major lines remain accessible for the support window

## Canonical behavior

- `latest` points to the most recent supported stable line
- Major-line pages remain stable and predictable
- Migration guides are required when a new major line changes user paths or concepts
