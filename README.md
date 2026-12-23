# bug-bounty

An open-ended Agent Skill for authorized bug finding and fixing. It helps an AI agent understand a task, inspect the supplied target, validate real findings, explain impact, and fix confirmed issues when the user explicitly authorizes changes. Security vulnerabilities are included, but the review is not limited to security.

It is designed for codebases, APIs, services, configurations, infrastructure, and other technical targets. It can investigate functional, logic, data, integration, UI, performance, reliability, compatibility, configuration, and security bugs. The user describes the work in ordinary language; the skill does not require a fixed list of vulnerability keywords or command modes.

## What it does

The skill gives the agent a repeatable bug-review process:

1. Understand the target and the requested investigation.
2. Confirm authorization, scope, environment, and safety limits.
3. Map relevant user flows, integrations, data flows, and security boundaries.
4. Investigate the implementation and evidence instead of guessing from a checklist.
5. Validate suspected issues with the smallest safe test or code-level proof.
6. Separate facts, assumptions, and unknowns and reject weak false positives.
7. Report findings with status, evidence, impact, remediation, and limitations.
8. Apply and test fixes only when changes are explicitly authorized.

It is intentionally open-ended. A C++ parser, a Python service, a GraphQL API, a Kubernetes configuration, a payment workflow, and a legacy codebase may require completely different checks. The target and evidence determine what the agent investigates.

## Why use it instead of a one-line prompt?

“Find bugs in this code” does not define how the agent should handle scope, evidence, false positives, active testing, fixes, or reporting. The result can become a generic checklist or a list of theoretical risks.

This skill supplies that missing operating process without pretending that a finite category list can cover every technology or vulnerability. It improves consistency and honesty; it does not guarantee that every bug will be found or replace a professional security assessment.

## Installation

The skill is a directory containing `SKILL.md`. Install it using the skill mechanism supported by your agent host:

1. Download or clone this repository.
2. Copy the repository directory, or its contents as required by the host, into the host's supported skills directory.
3. Keep `SKILL.md` at the location where the host discovers skills.
4. Restart or reload the host if it caches skills.
5. Invoke the skill using the host's normal skill syntax.

This repository uses plain Markdown and YAML frontmatter. It has no runtime dependencies, package manager, API key, browser, shell script, MCP server, or network requirement.

### Terminal installation

Clone the repository with Git:

```bash
git clone https://github.com/jahjadaoud44-collab/bug-bounty.git
cd bug-bounty
```

The skill is the `SKILL.md` file in this directory. Copy the complete `bug-bounty` directory into the skill directory used by your AI application, then reload that application if needed. The exact destination and invocation command depend on the application.

## Host compatibility

The skill is intended for instruction-based agent hosts such as Claude Code, Codex, Grok Build, and similar tools. Installation paths and invocation syntax are controlled by each host and may differ. Do not assume that a path or command from one host works on another.

The repository itself does not install or register the skill automatically.

## Usage

Invoke `bug-bounty` using the host's normal syntax, then describe the task normally. For example:

```text
/bug-bounty

Review this C++ parser for security bugs and fix confirmed issues in the repository.
```

```text
/bug-bounty

Inspect this API for unauthorized data access, injection, and unsafe URL fetching. Do not make changes yet.
```

```text
/bug-bounty

Audit this Kubernetes configuration for security issues and propose a remediation plan.
```

The request can mention any language, framework, protocol, component, vulnerability concern, file, endpoint, or desired outcome. No category needs to be registered in advance. If authorization, scope, or the requested action is unclear, the agent should ask instead of guessing.

## Safety boundary

Use the skill only on systems, code, accounts, and data that are explicitly authorized for assessment.

The skill does not authorize:

- access to unrelated systems or accounts;
- use of discovered credentials or secrets;
- data exfiltration;
- persistence, malware, or phishing;
- destructive changes;
- denial-of-service or unbounded load testing;
- changes to production data without explicit authorization.

Performance investigations default to code, configuration, architecture, and existing telemetry review. Active testing must remain within the approved scope and use the minimum safe impact.

## Reporting behavior

The agent should distinguish among:

- `Confirmed` — an authorized, reproducible security boundary failure with evidence;
- `Potential` — a credible issue that lacks safe proof;
- `Not Reproduced` — tested but not observed under recorded conditions;
- `Not Vulnerable in Tested Conditions` — the tested boundary behaved securely within the stated limits.

It should never invent requests, screenshots, test results, fixes, severity vectors, or platform integrations.

## Repository contents

| File | Purpose |
|---|---|
| `SKILL.md` | The complete skill instructions. |
| `CONTRIBUTING.md` | Contribution rules for keeping the skill open-ended and safe. |
| `SECURITY.md` | Reporting guidance for problems in this repository. |
| `LICENSE` | MIT license. |

## License

This project is licensed under the MIT License. You may use, copy, modify, publish, and redistribute it, including in commercial products, provided that the license notice is preserved. The MIT License does **not** require asking for permission before commercial use.

That permissive license is intentional because it maximizes compatibility, reuse, downloads, forks, and adoption. If you require a non-commercial-only license or want commercial users to ask permission first, do not use MIT; replace it with a separately reviewed custom license before publishing. A non-commercial restriction is less compatible with common open-source tooling and will usually reduce adoption.
