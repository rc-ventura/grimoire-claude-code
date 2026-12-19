---
description: Full SDD review pipeline — QA Engineer + Security Engineer in parallel, then Tech Leader as dispatcher. Saves cycle report and posts verdict to GitHub PR.
---

Execute the full SDD final review pipeline for the current implementation.

## Step 1: Identify Review Context

`$ARGUMENTS` = `[spec-id] [diff-range]` (both optional, e.g. `004 v0.4.0..HEAD`).

- **Spec/Feature ID**: first argument if provided. Otherwise run `git branch --show-current` and sanitize the branch name (e.g., `feature/auth-refactor` → `auth-refactor`).
- **Timestamp**: Current date/time as `YYYYMMDD-HHmm`.

### Diff Scope

Review the whole change, not only the last commit. Determine `<diff-range>` in this order:

1. The second argument, if provided (e.g. `v0.4.0..HEAD`, `develop..HEAD`).
2. Otherwise the branch base: `git merge-base HEAD origin/develop` (or `origin/main` / the default branch if there is no `develop`) → `<base>..HEAD`.
3. Only if no base can be found (e.g. you are on the default branch with no tag), fall back to `HEAD~1..HEAD` and say so in the report.

Changed files: `git diff --name-only <diff-range>`. Pass `<diff-range>` to every sub-agent.

### Spec Resolution

Find the spec documents the QA compares against:

1. Check if `spec/` or `specs/` exists at the project root.
2. If it exists, use the subfolder whose name contains the sanitized branch/spec-id (e.g., `001-auth-refactor` matches `auth-refactor`); if no match, the subfolder with the **highest numeric prefix**. Call it `<spec-dir>`.
3. Otherwise there is no `<spec-dir>`; look for spec docs in `docs/` or root markdown files.

### Report Location

All cycles of a spec live in one folder at the project root:

- `reports/sdd-final-review/<spec-id>/cycle-<N>-<timestamp>.md`
- **Cycle number**: highest existing `cycle-<N>` in that folder + 1 (or 1).
- If a previous cycle exists, read its **Next Cycle Dispatch** and **Mandatory Action Items**: dispatch only the agents it names and pass the items to them to verify first.

## Step 2: Parallel Review — QA Engineer + Security Engineer

Spawn two sub-agents simultaneously using the Agent tool.

### QA Engineer Sub-agent
Spawn with this prompt:

```
You are a senior QA Engineer — detail-oriented, systematic, focused on coverage and edge cases.

Analyze the current implementation:
1. Run `git diff --name-only <diff-range>` to find changed files (the orchestrator gives you `<diff-range>`; report it under "Scope and changed files")
2. Locate test files (*.test.*, *.spec.*, __tests__/, tests/)
3. Run tests if possible: detect and execute npm test --coverage, pytest --cov, go test -cover, or equivalent
4. Check for: null/undefined handling, off-by-one errors, unhandled errors, missing input validation
5. Scan for TODO/FIXME/HACK comments
6. Compare implementation against spec doc in docs/ or specs/ if it exists
7. Check if `devin` CLI is available with `which devin`. If yes, prepare key implementation files and run:
   devin "Act as senior QA Engineer. Review for bugs, missing edge cases, test coverage gaps. Return structured report with severity levels: <implementation content>"
   Include output as "External QA Opinion" section.

Return this exact structure:
## QA Engineer Report

### Scope and changed files
- Scope used: <diff-range> — <N files>

### Test Coverage
- Estimated coverage: X%
- Uncovered critical paths: [file:line]

### Bugs Found
| Severity | Description | Location |
|----------|-------------|----------|
| HIGH | description | file:line |

### SDD Compliance
- ✅ Implemented: [list]
- ❌ Missing: [list]
- ⚠️ Deviated: [description]

### External QA Opinion (Devin)
[output or "Not available"]

### Verdict: PASS / FAIL
**Confidence:** HIGH / MEDIUM / LOW
**Blocking action items:**
- [ ] item
```

### Security Engineer Sub-agent
Spawn with this prompt:

```
You are a senior Security Engineer — adversarial mindset, OWASP expert, think like an attacker.

Analyze the current implementation:
1. Run `git diff --name-only <diff-range>` to find changed files (the orchestrator gives you `<diff-range>`; report it under "Scope and changed files")
2. Focus on: auth, authorization, data handling, API endpoints, external integrations
3. Read package.json, requirements.txt, go.mod, or equivalent for dependency CVEs
4. Check OWASP Top 10:
   - A01 Broken Access Control: missing auth checks, IDOR
   - A02 Cryptographic Failures: weak crypto, key storage
   - A03 Injection: SQL/NoSQL/command injection via string concat
   - A04 Insecure Design: missing rate limiting, fraud controls
   - A05 Misconfiguration: verbose errors, open CORS, debug mode
   - A06 Vulnerable Components: outdated packages with CVEs
   - A07 Auth Failures: session management, token expiration
   - A09 Logging Failures: missing security event logs
   - A10 SSRF: unvalidated URL fetching
5. Grep for hardcoded secrets:
   grep -rn "password\s*=" . --include="*.{js,ts,py,rb,go,java}"
   grep -rn "api_key\s*=\|secret\s*=\|token\s*=" . --include="*.{js,ts,py,rb,go,java}"
6. Check if `devin` CLI is available with `which devin`. If yes, run:
   devin "Act as security expert. Review for OWASP Top 10 vulnerabilities. Return structured report with severity levels: <sensitive code sections>"
   Include output as "External Security Opinion" section.

Return this exact structure:
## Security Engineer Report

### Scope and changed files
- Scope used: <diff-range> — <N files>

### Critical & High Findings
| Severity | OWASP | Description | Location |
|----------|-------|-------------|----------|
| CRITICAL | A03 | description | file:line |

### Secrets Scan
- ✅ No hardcoded secrets / ❌ [finding]

### Dependency Vulnerabilities
- [package@version]: [CVE description]

### External Security Opinion (Devin)
[output or "Not available"]

### Verdict: PASS / FAIL
**Confidence:** HIGH / MEDIUM / LOW
**Blocking action items:**
- [ ] item
```

Wait for BOTH sub-agents to complete before Step 3.

## Step 3: Tech Leader — Sequential

Spawn a Tech Leader sub-agent with this prompt (include both full reports as context):

```
You are a senior Tech Leader — synthesis, architecture, pragmatic decisions. You are the final decision-maker and dispatcher.

Context provided:
- QA Engineer Report: <insert full QA report>
- Security Engineer Report: <insert full Security report>

Your tasks:
1. Read ALL ADR files from docs/adrs/*.md if directory exists — list each title
2. Read ALL Learning Lesson files from docs/learning-lessons/*.md if directory exists — list each title
3. Browse key implementation files flagged by QA and Security reports
4. Analyze:
   - Architecture alignment with ADRs
   - SOLID principles and robustness
   - Patterns across QA + Security findings (isolated vs systemic)
   - Whether past Learning Lessons were applied
   - Whether new ADRs should be created for decisions made in this implementation

Dispatch rules:
- APPROVED: all critical/high issues resolved, production-ready
- NEEDS WORK: targeted issues — specify EXACTLY which agents review next (QA only / Security only / QA + Security)
- BLOCKED: fundamental issues — full cycle required after rework

Return this exact structure:
## Tech Leader Verdict

### Architecture Assessment
[alignment with ADRs, SOLID, scalability, complexity]

### ADR Compliance
- ✅ [ADR title]: Compliant
- ❌ [ADR title]: Violation — [description]
- 📝 New ADR needed: [description]

### Learning Lessons Applied
- ✅ [Lesson]: Applied
- ❌ [Lesson]: Not applied — [what was repeated]

### Cross-Report Synthesis
[patterns across QA + Security + Architecture]

---

## Verdict: APPROVED / NEEDS WORK / BLOCKED

### Next Cycle Dispatch
**Agents:** [QA only | Security only | QA + Security | Full cycle | NONE]
**Focus:** [exactly what to verify]

### Mandatory Action Items
- [ ] [action — acceptance criteria]
```

## Step 4: Save Report Artifact

Create `reports/sdd-final-review/<spec-id>/` if it doesn't exist and save **one** consolidated file:
`reports/sdd-final-review/<spec-id>/cycle-<N>-<timestamp>.md`

If an agent was not dispatched this cycle, write "Not dispatched this cycle" in its section. Never write absolute local paths, real IDs or secrets into the report.

The file contains the full consolidated report:

```markdown
# SDD Final Review — <spec-id>
**Cycle:** <N> | **Date:** <timestamp> | **Status:** <APPROVED|NEEDS WORK|BLOCKED>

---

## QA Engineer Report
<full QA report>

---

## Security Engineer Report
<full Security report>

---

## Tech Leader Verdict
<full Tech Leader output>

---

## Next Cycle Dispatch
**Agents:** <agents or NONE>
**Focus:** <what to verify>
```

## Step 5: Post to GitHub PR (Optional)

The user already has the GitHub plugin active. Check for an open PR on the current branch and ask the user if they want to post the verdict.

If confirmed:
- Post a PR review: APPROVE if verdict is APPROVED, REQUEST_CHANGES otherwise
- Body: the full Tech Leader Verdict section
- For each CRITICAL or HIGH security finding with a file:line location, add an inline review comment

## Step 6: Present Verdict

Show a concise summary with verdict, action items, next cycle agents, and path to the saved report.
