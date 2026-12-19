# sdlc-team — time de agentes SDLC para o Claude Code

Plugin do Claude Code com 9 subagentes que seguem a arquitetura "8 agentes + Tech Lead" com DevSecOps, integrados ao Spec Kit (`specs/NNN-*/`) e a uma revisão final SDD em ciclos com 3 papéis (QA, Security, Tech Lead), no mesmo formato de `reports/sdd-final-review/`.

## Agentes

| Fase | Agente | Produz | Modelo |
|------|--------|--------|--------|
| 1 Discovery | `product-owner` | `spec.md` (visão, user stories P1..P3, SC), `docs/ROADMAP.md`; no fim, `fechamento.md` | opus |
| 2 Analysis | `business-analyst` | FRs/RNFs na spec, `business-rules.md`, `checklists/requirements.md`, clarificações | sonnet |
| 3 Design | `software-architect` | `research.md`, `plan.md`, `data-model.md`, `contracts/`, `quickstart.md`, ADRs | opus |
| 4 Experience | `ux-ui-designer` | `ux/` (fluxos, wireframes, protótipo HTML, guia de design) | sonnet |
| 5 Development | `tech-lead` | `tasks.md`, revisão por lote, veredito final e triagem A/B/C/D | opus |
| 5 Development | `software-developer` | código, testes, learning lessons | sonnet |
| 5 DevSecOps | `security-engineer` | `threat-model.md`, Security Engineer Report | opus |
| 5 DevSecOps | `devops-engineer` | CI/CD, release, containers, observabilidade | sonnet |
| 6 QA | `qa-engineer` | testes, cobertura, QA Engineer Report | sonnet |

## Comandos
- `/sdlc-team:sdlc <descrição da feature>` roda o ciclo inteiro com portões (pergunta a você nas clarificações e antes de qualquer passo irreversível).
- `/sdlc-team:sdlc continuar 007` retoma uma spec; `/sdlc-team:sdlc fase design 007` roda só uma fase.
- `/sdlc-team:sdlc-review 007 v0.5.0..HEAD` roda a revisão final (QA e Security em paralelo, depois o Tech Lead). Se a sua skill `sdd-final-review` estiver instalada, ela tem prioridade.
- Ou chame um agente direto: "use o security-engineer para revisar este diff".

## Instalação (Claude Code CLI e aba Code do Claude Desktop)
```
/plugin marketplace add rc-ventura/grimoire-claude-code
/plugin install sdlc-team@grimoire
/plugin install sdd-final-review@grimoire     # recomendado: revisão final
/plugin install sdd-create-docs@grimoire      # recomendado: /adr e /learning-lesson
/agents                                        # confira os 9 agentes
```
A aba **Code** do Claude Desktop usa o mesmo Claude Code, então o plugin aparece lá também.

Alternativa sem plugin: copie `agents/*.md` para `.claude/agents/` (projeto) ou `~/.claude/agents/` (global) e `commands/*.md` para `.claude/commands/`.

## Como se conecta ao grimoire (sdd-final-review e sdd-create-docs)
- `qa-engineer`, `security-engineer` e `tech-lead` têm as **mesmas personas e o mesmo contrato** do `sdd-final-review` 0.2.0: estruturas fixas de relatório, PASS/FAIL com Confidence e Blocking action items, veredito APPROVED / NEEDS WORK / BLOCKED, dispatch direcionado (QA only, Security only, QA + Security, Full cycle), Devin CLI opcional e sintetizado, e o Tech Leader lendo todas as ADRs e learning lessons.
- Acréscimos que já aparecem nos seus relatórios reais: "Scope and changed files" (intervalo do diff em vez de só `HEAD~1`), "Medium & Low Findings" e a triagem A/B/C/D.
- Na fase 6, o `/sdlc` chama `/sdd-final-review:final-review` quando o plugin está instalado; `/sdlc-team:sdlc-review` é o mesmo pipeline com os agentes nomeados.
- Architect e Developer usam `/sdd-create-docs:adr` e `/sdd-create-docs:learning-lesson` quando instalados.
- **Spec Kit**: PO ≈ specify, BA ≈ clarify + checklist, Architect ≈ plan, Tech Lead ≈ tasks + analyze, Developer ≈ implement. A constituição em `.specify/memory/constitution.md` é lida por todos.

## Limites
- Subagentes não chamam subagentes; a orquestração fica no comando `/sdlc` (conversa principal).
- Nenhum agente faz push, tag, publicação ou deploy sem você pedir.
