# Unidle issue audit notes

Repository: https://github.com/iscexpo-dev/unidle  
Audit date: 2026-12-11  
Source of truth: live GitHub issue search and inspected repository files.

## Backlog snapshot
- 42 open issues were returned by the repository-scoped issue search.
- The backlog includes P0 execution/dashboard/wizard security, P1 runtime/distribution/Depth Tree/verification work, P2 integrations and benchmarking, and P3 dashboard/docs/engineering-quality work.
- Recent roadmap decomposition generated issue ranges #20-#61. Existing issues #1 and #12 also remain open; older issues #13-#19 cover separate security, runtime, and roadmap work.
- `TODO.md` identifies v2.2.0 as the current baseline and Unidle 3.0 as the target.
- `package.json` currently declares Node.js >=16 and a zero-dependency test script. Do not silently apply the older `CONTRIBUTING.md` Node 16 policy or change it without resolving the active runtime roadmap issue #15.

## Priority recommendation
1. **#13 Make wizard command execution explicitly opt-in**: `SECURITY.md` currently states that wizard preview executes entered `CHECK:` commands immediately and bypasses approval. This is a direct execution trust-boundary concern and should be addressed before convenience work.
2. **#14 Harden dashboard access, origin validation, and non-loopback exposure**: the current `SECURITY.md` documents no authentication/origin isolation and warns that browser pages can fetch loopback dashboard data.
3. **#20 Harden execution, approvals, and evidence security**, already decomposed into:
   - #34 Audit execution environment and approval invalidation
   - #35 Redact and preserve evidence safety
4. Continue with P1 runtime/distribution and Depth Tree contracts, then P2/P3.

## #20 analysis
Parent goal: preserve execution approval, shell/environment, lock recovery, executable visibility, and evidence confidentiality.

Child #34: audit shell resolution and inherited environment, approval invalidation, concurrency/lock behavior, interrupted execution recovery.  
Child #35: improve script/executable visibility in CHECK records and prevent secret leakage in evidence, with regression tests.

Suggested sequencing: inspect and complete #34 first because approval/environment identity and lock correctness underpin trustworthy evidence; then #35. Keep #13 and #14 visible as independent P0 issues rather than assuming #20 covers them.

## Important repository facts inspected
- `SECURITY.md` documents that `CHECK:` runs with the invoking user's permissions and inherited environment.
- Approval binds ledger, gate, command, expectation, CWD, shell, timeout, limits, platform, and PATH. The docs also warn that approval does not snapshot invoked scripts or dependencies.
- `SECURITY.md` explicitly documents the wizard preview execution bypass.
- `SECURITY.md` explicitly documents dashboard exposure risks and absence of auth/encryption/origin isolation.
- `package.json` currently reports version 2.2.0, `private: true`, and Node >=16.
- `CONTRIBUTING.md` says zero runtime dependencies, portability, fail-closed behavior, and exact evidence are project constraints.

## Write access limitation
The GitHub integration rejected branch creation with HTTP 403 `Resource not accessible by integration`. No repository files, issues, labels, or branches were changed by this audit. Apply the included files locally or grant the connected GitHub integration write access before asking an agent to commit them.
