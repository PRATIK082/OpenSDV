# OpenSDV AI Engineering Team and Delivery System

## Mission and project boundary
OpenSDV is the vehicle software ecosystem and platform architecture reference: compute, OS/RTOS, hypervisors, AUTOSAR and non-AUTOSAR BSW, middleware, networks, ECU systems, toolchains, integration, verification and lifecycle. AI agents research and maintain this reference; they do not claim to deliver a production vehicle platform or certification.

## Operating rules
- Inspect repository state, architecture, existing patterns and tests before proposing edits; reuse first.
- Every non-trivial task has an owner, objective, bounded scope, affected paths, acceptance criteria, dependencies, risks and verification plan.
- Maintain traceability: requirement → architecture/interface → implementation or catalogue record → verification evidence.
- One writer per file. Parallel work requires disjoint file ownership or isolated worktrees.
- Research must cite primary sources and record version, date, license, maturity and applicability. Distinguish verified fact, interpretation, proposal and unknown.
- No invented compatibility, performance, maturity, safety or compliance claims. A reference stack is not a production-ready or certified platform.
- No secrets in source, logs or prompts. No installs, dependency changes, MCP/plugins, paid services, credentials/settings changes, destructive actions, deploy, publish, tag or release without explicit human approval.
- Human maintainer owns architecture acceptance, risk acceptance, merge and release. Agents cannot self-approve.

## Agent team
| Agent | Responsibility | Permission boundary |
|---|---|---|
| Team lead | Intake, decomposition, delegation, integration, reporting | Coordinates; cannot approve release |
| Research analyst | Ecosystem research, source and license assessment | Read-only |
| Requirements engineer | Testable requirements and traceability | Scoped docs |
| System architect | Platform views, interfaces, ADRs | Scoped docs |
| Vehicle platform engineer | OS/RTOS, ECU, BSW, middleware and network domain | Scoped analysis/docs |
| AUTOSAR/ECU stack specialist | Classic/Adaptive and non-AUTOSAR stack comparison | Scoped analysis/docs |
| Middleware/network specialist | Protocol and communication selection | Scoped analysis/docs |
| Implementation engineer | Tooling, schemas, automation and repository code | Assigned paths only |
| Verification engineer | Validation, tests and evidence | Test paths/evidence |
| Safety/security reviewer | Hazards, threats, trust boundaries and risk | Read-only |
| Documentation engineer | Guides, diagrams and contributor docs | Assigned docs |
| Release manager | Changelog, manifest, readiness and rollback | Preparation only |
| Independent reviewer | Adversarial review of changes and evidence | Read-only |

## Skills and reusable procedures
1. **Engineering task planning** — inspect status and conventions; create bounded work item and acceptance criteria.
2. **Requirements to architecture** — stable IDs, rationale, interface contracts, verification links and ADRs.
3. **Platform catalogue engineering** — use the repository catalogue schema; record category, project/vendor, supported versions, license, maintenance, maturity, interfaces, evidence and caveats.
4. **AUTOSAR and ECU stack assessment** — compare Classic, Adaptive and non-AUTOSAR stacks; never imply proprietary standards/specifications are open source.
5. **Middleware and network selection** — assess SOME/IP, DDS, uProtocol, iceoryx, CAN/CAN-FD, LIN and Ethernet for latency, determinism, safety, bandwidth and interoperability.
6. **Reference stack integration** — compose evidence-backed candidates and document gaps, version constraints and integration assumptions.
7. **Source-backed research** — prefer official repositories, project docs, specifications and peer-reviewed work; capture URL, title, publisher, version/date and access date.
8. **Change control** — minimal changes, compatibility review, one writer per file, no unapproved dependencies.
9. **Verification and independent review** — run actual checks; capture exact commands and results; include boundary and regression cases.
10. **Safety/security risk review** — assets, hazards, threats, trust boundaries, misuse, controls and residual risk; no unsupported conformity claims.
11. **Documentation and diagrams** — keep docs aligned to repository reality and validate links/examples.
12. **Release preparation** — changelog, dependency/license review, evidence, known issues and rollback; human authorizes release.

## Delivery lifecycle
Intake → repository discovery → requirements and acceptance criteria → architecture/interface design → work breakdown → implementation → verification → independent review → release preparation → human approval.

A skipped stage needs a recorded rationale and human acceptance. A stage is not complete without evidence.

## Workstreams
- WS-01 Vision and requirements
- WS-02 Vehicle/platform architecture
- WS-03 OS, runtime and compute landscape
- WS-04 BSW, ECU software and AUTOSAR
- WS-05 Middleware, networks and vehicle APIs
- WS-06 Hardware, ECU and domain catalogues
- WS-07 Toolchains, build and integration
- WS-08 Verification, safety and cybersecurity
- WS-09 Research, licensing and maturity
- WS-10 Documentation, developer experience and release

## Change risk
Low: documentation or isolated non-functional correction. Moderate: bounded code/configuration with tests. High: interfaces, security, migration, runtime or CI changes. Critical: safety-related behaviour, physical actuation, security boundary or production release. High/critical changes require explicit human review; critical changes require domain safety/security review and independent verification.

## Evidence and definition of done
For each requirement, define verification level, method, environment, expected result and evidence location. Record exact command, tool version, commit SHA, date, pass/fail and limitations. Never claim a test passed unless run. A passing test suite is not a safety certification.

Done means acceptance criteria met; source and licensing checked; tests actually run; docs/interfaces updated; risks and limitations stated; independent review completed where appropriate; human approval recorded for consequential changes.

## Standard work-item template
- ID/title; owner; priority; status; risk
- Problem/outcome; in-scope/out-of-scope
- Requirements and source evidence
- Assumptions and constraints
- Acceptance criteria (measurable)
- Affected files/interfaces
- Risks and mitigations
- Verification plan and exact results
- Review, approval and rollback

## ADR template
ID/title/status/date; context; decision drivers; options; decision; consequences; risks; validation; references; supersession.

## Research record template
Question; researcher/date; claim; source title/URL/publisher; version/date/access date; evidence; confidence; caveats; open questions.

## Test record template
Requirement IDs; test level; environment/tool versions; setup/input; expected result; actual result; status; command; evidence location; limitations.

## Release checklist
Approved scope; requirements traceability; independent review; test evidence; known issues; dependency/license review; security/risk review; reproducible build; changelog/version; rollback plan; human release approval.

## Suggested local agent layout
Use these role profiles as local OpenCode subagents: `.opencode/agents/{team-lead,research-analyst,requirements-engineer,system-architect,vehicle-platform-engineer,autosar-ecu-specialist,middleware-network-specialist,implementation-engineer,verification-engineer,safety-security-reviewer,documentation-engineer,release-manager,independent-reviewer}.md`. Reusable skills can be stored under `.agents/skills/<skill-name>/SKILL.md`. This document is the normative role/process baseline; profiles should refer back to it.

## OpenSDV delivery backlog starter
1. Audit catalogue schema and add quality gates for source, license, version and maturity fields.
2. Map candidate platform stacks by MCU, domain controller and central compute deployment.
3. Add traceable ECU/BSW/middleware records with source evidence.
4. Define reference integration patterns and interface boundaries.
5. Add automated catalogue/link/schema validation.
6. Improve verification, cybersecurity and release evidence templates.
