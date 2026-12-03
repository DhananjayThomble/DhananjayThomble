# Agentic engineering — structured AI-assisted software delivery

[Public project runbook](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/docs/AGENTIC-DEV.md)

## Problem

AI-generated code alone is not a delivery process. Engineering teams need clear task boundaries, review independence, automated tests, reproducible workflows and human oversight.

## Approach

SnapURL's public engineering documentation describes a role-based AI development system using Claude Code and Kiro CLI, with GitHub issues and pull requests as coordination mechanisms.

```mermaid
flowchart TD
  H[Human direction] --> M[Manager: triage and decomposition]
  M --> D[Developer: scoped implementation]
  D --> P[Pull request]
  P --> R[Independent reviewer]
  P --> C[CI quality gates]
  Q[QA / UX / security roles] --> F[Findings for triage]
  F --> M
  R --> G[Review and merge decision]
  C --> G
```

Conceptual workflow; roles may be run manually, and the scheduled QA lab is historical.

## Engineering practices

- Role-specific instructions for manager, developer, reviewer, cloud, QA, UX and security tasks.
- Scoped issue-to-branch development with isolated Git worktrees and passing checks.
- Shared engineering guidance across tools and independent model-based reviews.
- Evidence-oriented quality assurance using browser tests, accessibility checks and security scanning.
- Cloud automation and CI/CD integrated into the engineering workflow.

## Status and limitations

The scheduled QA lab was retired, as explicitly stated in the public runbook. The role definitions and documented workflow remain useful examples of how to structure AI-assisted engineering. AI review does not replace accountable human review, security validation or acceptance testing. No productivity uplift, defect reduction or current unattended operation is claimed.

## Client relevance

AI-assisted development workflow setup, GitHub issue-to-PR automation, role-based agent design, code-review workflows, automated quality gates and engineering process consulting.

## Evidence

- [Agentic development runbook](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/docs/AGENTIC-DEV.md)
- [SnapURL contribution guide](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/CONTRIBUTING.md)
- [Verification workflow](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/.github/workflows/verify.yml)

[Back to portfolio](README.md)
