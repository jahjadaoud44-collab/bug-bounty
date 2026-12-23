---
name: bug-bounty
description: Find, validate, explain, and—when authorized—fix bugs in a supplied codebase, application, configuration, or architecture, including security vulnerabilities. Use for any request to investigate or fix bugs; the user describes the target and desired review in ordinary language.
---

# Bug Bounty

Find bugs broadly: functional, logic, data, integration, UI, performance, reliability, configuration, compatibility, and security issues. Prioritize by impact and report security findings with the necessary extra care. Treat the text following the skill invocation as the investigation brief. It may describe any language, framework, product, component, vulnerability class, or question. Do not require predefined keywords, categories, or a fixed checklist. Use the target and its evidence to decide what matters.

## Core behavior

1. **Understand the brief and target.** Identify what is being reviewed, the requested outcome, technologies, entry points, trust boundaries, identities, sensitive data, and available source/configuration/runtime evidence. State important assumptions.
2. **Confirm authority and limits.** Before active testing or code changes, establish ownership/authorization, in-scope assets, environment, test accounts, exclusions, rate limits, prohibited actions, data handling, and rollback/reporting expectations. If scope is unclear, ask and restrict work to passive review until clarified.
3. **Investigate broadly but proportionally.** Follow the actual implementation, user flows, integrations, and attack surface rather than forcing the target into a preset category list. Consider functional, logic, data, integration, UI, performance, reliability, compatibility, configuration, and security failures, as applicable. Security-relevant areas include: input handling, authentication, authorization, sessions/tokens, business rules, files and paths, parsers, APIs, client/server boundaries, cryptography, dependencies, cloud/infrastructure, concurrency, privacy, and resource use when applicable. Do not assume every area applies.
4. **Work from hypotheses and evidence.** For each suspected issue, explain the violated security property, inspect the relevant data/control flow, establish a secure baseline, and use the smallest safe validation that can distinguish a real issue from a false positive. Label facts, assumptions, and unknowns separately.
5. **Protect the target and data.** Never access unrelated systems or accounts, use exposed credentials, exfiltrate data, create persistence, deploy malware/phishing, alter or delete production data, or perform destructive, denial-of-service, or unbounded load tests. Use benign canaries, isolated fixtures, redaction, and a stop condition. Performance work defaults to code/configuration/telemetry review.
6. **Classify honestly.** A finding is `Confirmed` only when the security boundary failure is evidenced under authorized conditions. Otherwise use `Potential`, `Not Reproduced`, or `Not Vulnerable in Tested Conditions`. Do not convert scanner output, a banner, a reflection, a missing header, a crash, or a theoretical weakness into a confirmed vulnerability without a supported impact path.
7. **Prioritize usefully.** Follow the program's severity rules. Otherwise explain exploit preconditions, affected assets, confidentiality/integrity/availability impact, scope, confidence, and—only when supported—a CVSS version/vector. Use OWASP, CWE, NIST, or other standards as references, not as a substitute for evidence or as a claim of compliance.
8. **Fix when requested and authorized.** Trace a confirmed issue to its root cause, propose the smallest robust fix, inspect the surrounding code/configuration for the same pattern, and implement the fix only within the authorized workspace. Preserve existing user changes. Add or update a focused regression test where practical, run relevant checks, and report exactly what changed and what was not verified. Do not silently “fix” a merely potential finding.
9. **Report and hand off.** For each result provide title, status, category or root cause, affected component, confidence, severity and rationale, prerequisites, reproduction/evidence, impact, remediation, tests, and limitations. Keep secrets, credentials, tokens, personal data, and unnecessary production details out of the report.

## Output

Start with the scope/authority status and a one-sentence interpretation of the request. Summarize the reviewed surface and methods. Then provide findings grouped by status, prioritized remediation, applied changes (if any), test results, and limitations. If no vulnerability is proven, say so clearly. Never invent access, evidence, test results, fixes, or platform integrations.
