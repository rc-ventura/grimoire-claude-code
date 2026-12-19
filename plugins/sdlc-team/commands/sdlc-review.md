---
description: Revisão final SDD — QA Engineer e Security Engineer em paralelo, depois o Tech Leader como dispatcher. Mesmo contrato do plugin sdd-final-review, usando os agentes do sdlc-team.
argument-hint: [spec-id] [intervalo git, ex. v0.4.0..HEAD]
---

Revisão final SDD: $ARGUMENTS

Este comando é o pipeline do `sdd-final-review` rodando com os subagentes nomeados do sdlc-team (`qa-engineer`, `security-engineer`, `tech-lead`), que têm as mesmas personas e os mesmos formatos de relatório. Se você preferir o plugin original, rode `/sdd-final-review:final-review` e o resultado é equivalente.

## Passo 1 — Contexto
- **spec-id**: primeiro argumento; senão `git branch --show-current` sanitizado (ex.: `feature/auth-refactor` → `auth-refactor`).
- **Escopo do diff**: segundo argumento; senão a base da branch (`git merge-base HEAD develop` ou `main`) até `HEAD`. Use `HEAD~1` só como último recurso e diga isso.
- **Spec**: em `specs/` ou `spec/`, a subpasta cujo nome contém o spec-id; senão a de maior prefixo numérico.
- **Ciclo**: `reports/sdd-final-review/<spec-id>/`, próximo `cycle-<N>`. Se houver ciclo anterior, leia o "Next Cycle Dispatch" e os "Mandatory Action Items" e rode **só** os agentes indicados (QA only, Security only ou QA + Security; Full cycle depois de BLOCKED).
- **Timestamp**: `YYYYMMDD-HHmm`.

## Passo 2 — Em paralelo
Chame `qa-engineer` e `security-engineer` na mesma mensagem, passando spec, escopo, ciclo anterior e o pedido de devolver o relatório na estrutura fixa. Espere os dois.

## Passo 3 — Sequencial
Chame `tech-lead` (Mode 3) com os dois relatórios completos.

## Passo 4 — Salvar
`reports/sdd-final-review/<spec-id>/cycle-<N>-<timestamp>.md`:
```markdown
# SDD Final Review — <spec-id>
**Cycle:** <N> | **Date:** <timestamp> | **Status:** <APPROVED|NEEDS WORK|BLOCKED>

---

## QA Engineer Report
<completo, ou "Not dispatched this cycle">

---

## Security Engineer Report
<completo, ou "Not dispatched this cycle">

---

## Tech Leader Verdict
<completo>

---

## Next Cycle Dispatch
**Agents:** <...>
**Focus:** <...>
```
Sem caminhos absolutos locais, IDs reais ou segredos no arquivo.

## Passo 5 — PR no GitHub (opcional)
Se houver PR aberto na branch, **pergunte** antes de postar. Se o usuário confirmar: review APPROVE para APPROVED, REQUEST_CHANGES nos outros casos, e comentário inline para cada achado CRITICAL ou HIGH com file:line.

## Passo 6 — Apresentar
Veredito, itens bucket A, Mandatory Action Items, agentes do próximo ciclo e caminho do relatório. As correções são feitas pela sessão principal (ou pelo `software-developer`), nunca pelos revisores.
