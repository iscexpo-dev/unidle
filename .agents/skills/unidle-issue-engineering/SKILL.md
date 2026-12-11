---
name: unidle-issue-engineering
description: Analyze GitHub issues, inspect repository reality, identify parent and child work, create testable issue breakdowns, prioritize dependencies, and implement one verified issue at a time. Use when asked to review a repository roadmap, analyze or decompose issues, create sub-issues, select the next task, or implement GitHub issue work.
---

# Issue Engineering

Turn an issue backlog into verified, incremental repository changes. Follow the repository's `AGENTS.md`, `CONTRIBUTING.md`, and `SECURITY.md`.

## 1. Establish the facts
- Confirm repository owner/name and default branch.
- Inspect working tree, recent commits, open pull requests, relevant labels and milestones.
- Read the full issue body and comments. Follow parent, child, duplicate, blocked-by, and related links.
- Inspect actual implementation and tests before deciding work is missing.
- Separate verified facts, hypotheses, and decisions requiring maintainer input.
- Do not assume an issue is valid merely because it remains open.

## 2. Analyze the issue
Produce:
1. Intent: user or maintainer outcome.
2. Current state: implementation, tests, docs, and known gaps.
3. Gap: exact behavior not yet satisfied.
4. Risk: security, data integrity, compatibility, performance, and migration risks.
5. Dependencies: prerequisites and blocking work.
6. Recommendation: implement, split, clarify, defer, duplicate, or close (recommend only; do not mutate issue state without authorization).

Use evidence from paths, symbols, tests, commits, and linked issues. Never invent code locations or test results.

## 3. Decide whether to create sub-issues
Create children only for independently deliverable and verifiable work, or where ownership/sequencing must be explicit. Do not split a small fix into administrative tasks.

Each child must have one outcome, bounded scope, owned paths, dependencies, acceptance criteria, and tests. Avoid overlapping ownership when parallel work is planned. Keep integration and end-to-end verification in the parent or a dedicated integration issue. Search open and closed issues for duplicates first.

If native GitHub sub-issue relationships are unavailable, include `Parent: #N` in each child and link children from the parent checklist. Preserve existing issue numbers and metadata.

## 4. Prioritize
1. P0: security, data loss, approval bypass, false completion, release-blocking defects.
2. P1: core correctness, contracts, installation, runtime compatibility, reliability.
3. P2: integrations and reproducible research.
4. P3: visualization, documentation polish, convenience.

Within a priority, choose work that is unblocked, reduces risk, and enables other issues.

## 5. Plan implementation
Before editing, record issue and acceptance criteria, expected files, implementation sequence, regression tests, validation commands, and compatibility concerns.

For multi-part work, use a small Depth Tree: root outcome, branches for independent engineering boundaries, leaves for bounded implementation/test tasks. Do not create artificial depth. Assign disjoint ownership before parallel work.

## 6. Implement one issue at a time
- Create a dedicated branch from the current default branch.
- Read complete target files and nearby tests.
- Make the smallest complete change satisfying acceptance criteria.
- Add a regression test that fails before the fix.
- Preserve public interfaces unless explicitly changing them.
- Update documentation and changelog where appropriate.
- Do not modify unrelated issues or files.
- Do not close the issue or merge automatically.

## 7. Verify
Run, in order:
1. Syntax, formatting, and static checks relevant to changed files.
2. Focused regression tests.
3. Related integration tests.
4. Full project suite when feasible.
5. Security and portability checks for affected boundaries.

Inspect output and exit codes. If a command cannot run, say so. Never report inferred test success.

## 8. Review and hand off
Review acceptance coverage, unintended changes, execution/approval behavior, secret/path leakage, platform assumptions, negative tests, docs, and changelog. Return the implementation report defined in `AGENTS.md`. Leave issue state unchanged unless explicitly asked.
