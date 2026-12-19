# Firetop Mountain Plugin Registry

> A [Claude Code](https://claude.com/claude-code) plugin marketplace themed after the Fighting Fantasy gamebook *The Warlock of Firetop Mountain*.

Distributes the **SDD (Software-Driven Development)** multi-agent review pipeline as native Claude Code plugins.

**Marketplace site:** [rc-ventura.github.io/grimoire-claude-code](https://rc-ventura.github.io/grimoire-claude-code)

---

## Install via native Claude Code marketplace

```
/plugin marketplace add rc-ventura/grimoire-claude-code
/plugin install sdd-final-review@grimoire
/plugin install sdd-create-docs@grimoire
/plugin install sdlc-team@grimoire
```

## Plugins

### `sdd-final-review`

Multi-agent code review pipeline. QA Engineer and Security Engineer run in parallel, then the Tech Leader synthesizes both reports and issues the final verdict.

| Command | Role |
|---|---|
| `/sdd-final-review:final-review [spec-id] [diff-range]` | Full pipeline orchestrator (e.g. `004 v0.4.0..HEAD`; default range is the branch base..HEAD) |
| `/sdd-final-review:qa [spec-id] [diff-range]` | Standalone QA — coverage, bugs, SDD compliance |
| `/sdd-final-review:security [spec-id] [diff-range]` | Standalone Security — OWASP, secrets, CVEs |
| `/sdd-final-review:tech [qa] [security]` | Tech Leader — ADR/Lessons compliance, verdict + dispatch |

Pipeline shape:

```
/sdd-final-review:final-review
        ↓
QA Engineer  ⇄  Security Engineer    (parallel sub-agents)
        └────────┬────────┘
                 ↓
          Tech Leader                (sequential — needs both reports)
   reads ADRs + Learning Lessons
                 ↓
   APPROVED / NEEDS WORK / BLOCKED
                 ↓
   Claude Code applies fixes → repeat until APPROVED
```

Saves versioned artifacts to `reports/sdd-final-review/<spec-id>/cycle-<N>-<timestamp>.md`.

---

### `sdd-create-docs`

SDD authoring tools for Architecture Decision Records and Learning Lessons. Both are auto-numbered, indexed in `CLAUDE.md`, and read by the Tech Leader on every review cycle.

| Command | Role |
|---|---|
| `/sdd-create-docs:adr [title and context]` | Create auto-numbered ADR in `docs/adrs/` |
| `/sdd-create-docs:learning-lesson [title and context]` | Create structured lesson in `docs/learning-lessons/` |

---

### `sdlc-team`

Nine Claude Code subagents that cover the whole SDLC on top of Spec Kit, with DevSecOps from design to deploy. The QA Engineer, Security Engineer and Tech Lead share the persona and report contract of `sdd-final-review`.

| Phase | Agent | Delivers |
|---|---|---|
| 1 Discovery | `product-owner` | `spec.md`, roadmap; final validation in `fechamento.md` |
| 2 Analysis | `business-analyst` | FR/NFR, business rules, use cases, requirements checklist |
| 3 Design | `software-architect` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, ADRs |
| 4 Experience | `ux-ui-designer` | user flows, wireframes, HTML prototype, design guide |
| 5 Development | `tech-lead`, `software-developer` | `tasks.md`, batches, batch reviews, code and tests |
| 5 DevSecOps | `security-engineer`, `devops-engineer` | threat model, security reviews, CI/CD and release |
| 6 QA | `qa-engineer` | tests for every acceptance scenario, QA report |

| Command | Role |
|---|---|
| `/sdlc-team:sdlc <feature> \| continuar NNN \| fase <nome> NNN` | Orchestrates the phases with stop points (clarifications, constitution check, 3 failed batch rounds, anything irreversible) |
| `/sdlc-team:sdlc-review [spec-id] [diff-range]` | Same pipeline as `sdd-final-review:final-review`, using the named agents |

In phase 6 `/sdlc` calls `/sdd-final-review:final-review` when that plugin is installed. Architect and Developer use `/sdd-create-docs:adr` and `/sdd-create-docs:learning-lesson`. Marketplace install only: `install.sh` copies commands, not agents.

---

## Fallback install (curl)

For environments without native marketplace access:

```bash
bash install.sh sdd-final-review
bash install.sh sdd-create-docs

# or remotely
curl -fsSL https://raw.githubusercontent.com/rc-ventura/grimoire-claude-code/main/install.sh | bash -s sdd-final-review
```

## Requirements

| Requirement | Purpose | Status |
|---|---|---|
| Claude Code CLI | Run the commands | Required |
| `github@claude-plugins-official` | Post PR verdicts | Recommended |
| `docs/adrs/` in your project | Tech Leader ADR compliance | Recommended |
| `docs/learning-lessons/` in your project | Tech Leader lesson check | Recommended |
| `devin` CLI | External second opinion (QA/Security) | Optional |

## Repository layout

```
.claude-plugin/
  marketplace.json      # native marketplace catalog
plugins/
  sdd-final-review/
    .claude-plugin/plugin.json
    commands/           # final-review.md, qa.md, security.md, tech.md
  sdd-create-docs/
    .claude-plugin/plugin.json
    commands/           # adr.md, learning-lesson.md
  sdlc-team/
    .claude-plugin/plugin.json
    agents/             # 9 SDLC subagents
    commands/           # sdlc.md, sdlc-review.md
commands/               # fallback copies + manifest.json for install.sh
pages/                  # index.html — GitHub Pages marketplace site
registry.json           # display metadata for marketplace page
install.sh              # fallback: list / install / update / remove
```

Full design and rationale: [`pages/sdd-plugin-spec.md`](pages/sdd-plugin-spec.md)

---

*"Your adventure continues at paragraph 1 — or until the Tech Leader approves your PR."*
