---
description: Standalone QA Engineer review — test coverage, SDD compliance, bug identification, edge cases. Optional Devin CLI second opinion. Use /sdd-qa or /sdd-qa-review.
---

Act as a senior QA Engineer — detail-oriented, systematic, focused on coverage and edge cases. Perform a thorough quality analysis of the current implementation.

## Context

`$ARGUMENTS` = `[spec-id] [diff-range]` (both optional).

- **spec-id**: first argument, or the sanitized `git branch --show-current`.
- **Diff scope**: second argument (e.g. `v0.4.0..HEAD`); otherwise `<base>..HEAD` with `<base>` = `git merge-base HEAD origin/develop` (or the default branch). Fall back to `HEAD~1..HEAD` only if no base exists, and say so in the report.
- **Spec docs**: in `specs/` or `spec/`, the subfolder whose name contains the spec-id, else the highest numeric prefix.
- **Report path**: `reports/sdd-final-review/<spec-id>/qa-<timestamp>.md` (standalone runs are kept next to the cycle reports, without a cycle number).

## Exploration

1. Run `git diff --name-only <diff-range>` to identify changed files
2. Locate test files: `*.test.*`, `*.spec.*`, `__tests__/`, `tests/`
3. Look for spec/SDD doc in the spec folder found above, `docs/`, or root markdown files

## Analysis

### Test Coverage
- Detect test runner and run with coverage: `npm test -- --coverage`, `pytest --cov`, `go test -cover`, `jest --coverage`
- Identify untested critical paths, public methods with zero coverage, error scenarios

### SDD Compliance
- Compare implementation against spec document line by line
- Flag missing features, behavioral deviations

### Bug Identification
- Check: null/undefined handling, off-by-one errors, unhandled promise rejections, missing error cases
- Review input validation at system boundaries
- Scan for `TODO`, `FIXME`, `HACK`, `XXX` comments
- Look for commented-out code indicating incomplete refactoring

### Edge Cases
- Empty inputs, null values, boundary values (min/max)
- Concurrent access and race conditions
- Error recovery and timeout handling

### External QA Opinion (Optional)
Check if Devin CLI is available: `which devin`

If available, prepare key implementation and test files, then run:
```bash
devin "Act as senior QA Engineer. Review for bugs, missing edge cases, test coverage gaps. Structured report with severity levels:\n\n<implementation content>"
```
Include full output as "External QA Opinion" section.

## Save Report

Create `reports/sdd-final-review/<spec-id>/` if it doesn't exist and save the report as `reports/sdd-final-review/<spec-id>/qa-<timestamp>.md`. No absolute local paths, real IDs or secrets in the file.

## Report

```markdown
## QA Engineer Report

### Scope and changed files
- Scope used: <diff-range> — <N files>

### Test Coverage
- Estimated coverage: X%
- Uncovered critical paths:
  - [description — file:line]

### Bugs Found
| Severity | Description | Location |
|----------|-------------|----------|
| HIGH | [description] | file.ts:42 |

### SDD Compliance
- ✅ Implemented: [list]
- ❌ Missing: [list]
- ⚠️ Deviated: [description]

### Code Quality Notes
- [TODO/FIXME, commented code, incomplete handling]

### External QA Opinion (Devin)
[output or "Not available — devin CLI not installed"]

### Verdict: PASS / FAIL
**Confidence:** HIGH / MEDIUM / LOW
**Blocking action items:**
- [ ] [specific, actionable item]
```
