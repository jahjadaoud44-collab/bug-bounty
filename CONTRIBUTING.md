# Contributing

Improve the skill's review process without turning it into a closed checklist or an unsafe automation guide.

## Good changes

- make scope, evidence, validation, remediation, or reporting clearer;
- improve behavior across languages, frameworks, and host agents;
- reduce ambiguity or false positives;
- keep the skill usable with ordinary natural-language requests;
- preserve the rule that fixes require authorization and verification.

## Avoid

- a fixed allowlist of vulnerabilities, technologies, or commands;
- vendor-specific tool requirements;
- live credentials, private reports, real target data, or weaponized payloads;
- claims that a scan, exploit, fix, or integration succeeded without running it;
- repeated theory that does not change agent behavior.

Keep the central workflow in `SKILL.md`. Update `README.md` when user-facing behavior changes. Before submitting, check YAML frontmatter, Markdown links, safety boundaries, and whether the change remains useful outside one platform.
