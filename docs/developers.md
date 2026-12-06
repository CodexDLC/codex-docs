# Developer References

This page is the quiet entrance to the internal documentation that lives in the repository. It is available for contributors, but it is not the main public landing experience.

## Standards

- [Overview](standards/index.md)
- [Information Architecture](standards/information-architecture.md)
- [Home Landing Standard](standards/home-landing-standard.md)
- [Library Landing Standard](standards/library-landing-standard.md)
- [README and PyPI Standard](standards/readme-pypi-standard.md)
- [API Reference Standard](standards/api-reference-standard.md)
- [Theme and Shell Standard](standards/theme-shell-standard.md)
- [Navigation Standard](standards/navigation-standard.md)
- [Cross-linking Standard](standards/cross-linking-standard.md)
- [Versioning Standard](standards/versioning-standard.md)
- [Internal Library Dependency Policy](ecosystem/version-policy.md#internal-python-library-dependencies)
- [Changelog and Roadmap Standard](standards/changelog-roadmap-standard.md)

## ADR

- [ADR-001 Docs Platform Model](adr/ADR-001-docs-platform-model.md)
- [ADR-002 Versioning Model](adr/ADR-002-versioning-model.md)
- [ADR-003 Domain and URL Strategy](adr/ADR-003-domain-url-strategy.md)
- [ADR-004 Library Ownership Model](adr/ADR-004-library-ownership-model.md)

## Templates

- [Library Landing](template-pages/library-landing.md)
- [README](template-pages/readme.md)
- [PyPI Description](template-pages/pypi-description.md)
- [Changelog](template-pages/changelog.md)
- [Migration Guide](template-pages/migration-guide.md)
- [Library Metadata](template-pages/library-metadata.md)

## Migration notes

- [Overview](migrations/index.md)
- [codex-core](migrations/codex-core.md)
- [codex-platform](migrations/codex-platform.md)
- [codex-ai](migrations/codex-ai.md)
- [codex-services](migrations/codex-services.md)
- [codex-django](migrations/codex-django.md)
- [codex-django-cli](migrations/codex-django-cli.md)
- [codex-bot](migrations/codex-bot.md)

## Agent workflow

When an agent is updating a library repository, the required reading order is:

1. [Docs Standard Overview](standards/index.md)
2. [Information Architecture](standards/information-architecture.md)
3. [Home Landing Standard](standards/home-landing-standard.md)
4. [Library Landing Standard](standards/library-landing-standard.md)
5. the migration file for the target library

The agent must not invent its own home-page model, language structure, or top-level navigation if those rules are already specified here.
