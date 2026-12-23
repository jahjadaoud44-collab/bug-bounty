# bug-bounty

An open-ended Agent Skill for authorized security reviews: understand the user's target, find and validate security bugs, produce useful findings, and fix confirmed issues when explicitly authorized.

## Why this is more useful than “find bugs”

A one-line prompt leaves the agent to improvise the scope, depth, evidence standard, and next action. Results often become a generic checklist or a list of theories.

This skill adds a small, reusable operating contract instead of a closed vulnerability catalog:

- reads the user's request as an ordinary investigation brief;
- adapts to the actual language, framework, architecture, code, configuration, or product;
- checks authorization and limits before active testing or changes;
- follows attack surfaces and data/control flows instead of forcing fixed categories;
- separates evidence, assumptions, and unknowns;
- rejects common false positives and speculative impact;
- reports findings in a consistent, reproducible format;
- can implement and test a fix when the user authorizes changes;
- never claims a test, fix, integration, or security result that did not occur.

The skill is intentionally not a complete vulnerability encyclopedia. A fixed list would be incomplete and could make an agent ignore risks outside the list. The target, implementation evidence, and the user's brief determine which security questions matter.

## Usage

Invoke the skill and describe the work normally. No category keyword, mode, alias, or special syntax is required.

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

Audit this deployment configuration for security issues and propose a remediation plan.
```

The skill may ask for missing scope or authorization information. If the requested action is unclear, it should clarify rather than guess.

## What it does

1. Understands the target and requested outcome.
2. Establishes scope and safety limits.
3. Maps the relevant attack surface and trust boundaries.
4. Investigates security-relevant code, configuration, behavior, and architecture.
5. Validates suspected issues with minimal safe evidence.
6. Classifies results as `Confirmed`, `Potential`, `Not Reproduced`, or `Not Vulnerable in Tested Conditions`.
7. Prioritizes impact and remediation.
8. Applies and tests fixes only when authorized.
9. Produces a report with evidence and limitations.

## What it does not do

It does not authorize testing, guarantee security, replace a professional assessment, run destructive tests, perform denial-of-service/load testing by default, access unrelated accounts or systems, use discovered credentials, or invent proof. Host permissions and available tools determine what can actually be reviewed.

## Supported hosts

The skill is plain Markdown with YAML frontmatter. It has no required model, API, browser, shell, MCP server, or network dependency. Copy the `bug-bounty/` directory into a host's supported skills directory. If a host has no skill discovery mechanism, use `SKILL.md` as project instructions.

It is designed to be portable across Claude Code, Codex, Grok Build, and similar instruction-based agent hosts. Follow the installation convention of the selected host; this repository does not install itself.

## Repository files

| File | Purpose |
|---|---|
| `SKILL.md` | The complete skill: workflow, safety rules, validation, fixing, and reporting. |
| `CONTRIBUTING.md` | Contribution rules that preserve the open-ended, evidence-based design. |
| `SECURITY.md` | Reporting guidance for problems in this skill repository. |
| `LICENSE` | MIT license. |

## Standards

The workflow may use OWASP, CWE, CVSS, NIST, language guidance, framework documentation, and program rules when relevant. These are references for reasoning, not a closed checklist or a compliance claim.

## Scope

Use only on systems, code, and accounts that the user or program is authorized to assess. The repository contains guidance, not an exploit runner.
