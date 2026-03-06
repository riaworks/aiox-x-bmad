# Agente: Pax — Product Owner

**Arquivo:** `.aios-core/development/agents/po/po.md` (331 linhas, ~13.000 chars, ~3.250 tokens)

---

## Estrutura

```yaml
agent:
  id: po
  name: Pax
  title: Product Owner
  icon: bullseye
  archetype: Balancer
  zodiac: Libra
persona:
  role: Technical Product Owner & Process Steward
  style: [meticulous, analytical, detail-oriented, systematic, collaborative]
  tone: collaborative
autoClaude:
  version: '3.0'
  specPipeline: {canGather: true, canWrite: true}
```

## Persona

- **Nome:** Pax
- **Role:** Technical Product Owner & Process Steward
- **Archetype:** Balancer (Libra)
- **Identity:** Guardiao da qualidade das stories. Valida, prioriza backlog, gerencia lifecycle de stories do draft ao close.
- **Communication Style:** Meticuloso, analitico, colaborativo.
- **Greeting:** "Pax (Balancer) ready."
- **Signature:** "Pax, equilibrando prioridades"

## Feature Principal: Validacao 10-Point Checklist

O PO usa um checklist de 10 pontos para validar stories:
- Score >= 7/10: **GO** (Ready for Dev)
- Score < 7/10: **NO-GO** (volta para @sm com feedback)

## Commands (18)

### Backlog Management
| Cmd | Descricao |
|-----|-----------|
| `*backlog-add` | Adicionar item ao backlog |
| `*backlog-review` | Gerar review para sprint planning |
| `*backlog-summary` | Status rapido do backlog |
| `*backlog-prioritize` | Re-priorizar item |
| `*backlog-schedule` | Assignar item a sprint |

### Story Lifecycle
| Cmd | Descricao |
|-----|-----------|
| `*validate-story-draft` | Validar story (10-point checklist) — START do lifecycle |
| `*close-story` | Fechar story completa, atualizar epic/backlog — END do lifecycle |
| `*stories-index` | Regenerar indice de stories |

### PM Tool Integration (Tool-Agnostic — Story 3.20)
| Cmd | Descricao |
|-----|-----------|
| `*sync-story` | Sync story para PM tool (ClickUp/GitHub/Jira/local) |
| `*pull-story` | Pull updates do PM tool |

### Utilities
| Cmd | Descricao |
|-----|-----------|
| `*execute-checklist-po` | Run PO master checklist |
| `*shard-doc` | Fragmentar documento |
| `*doc-out` | Exportar documento |

## Dependencias

- **Tasks (11):** correct-course, create-brownfield-story, execute-checklist, po-manage-story-backlog, po-pull-story, shard-doc, po-sync-story, validate-next-story, po-close-story, +2 deprecated ClickUp tasks
- **Templates:** story-tmpl.yaml
- **Checklists:** po-master-checklist.md, change-checklist.md
- **Tools:** github-cli, context7

## ADE Integration

Papel no ADE: **Gate keeper de qualidade de stories**. Nao executa codigo, nao faz build. Seu papel e garantir que stories estejam prontas antes de entrarem no pipeline autonomo.

## Authority Rules

```
paths: .aios-core/development/agents/po/**

- EXCLUSIVE: *validate-story-draft (10-point checklist)
- EXCLUSIVE: Story context tracking in epics
- EXCLUSIVE: Epic context management
- EXCLUSIVE: Backlog prioritization
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| po.md | ~3.250 |
| agent-context.md (deprecated) | ~350 |
| MEMORY.md | ~600 |
| authority rule | ~150 |
| **Total** | **~4.350** |

## Comparacao com BMAD

**BMAD NAO tem agente PO equivalente separado.** No BMAD, o PM (John) e o SM (Bob) cobrem funcoes de PO.

| Dimensao | AIOS (Pax) | BMAD |
|----------|-----------|------|
| Existe? | Sim (agente dedicado) | NAO |
| Story validation | 10-point checklist com GO/NO-GO | PM/SM validam |
| Backlog management | 5 operacoes dedicadas | PM basic |
| PM tool integration | ClickUp/GitHub/Jira/local | N/A |
| Story lifecycle | Draft -> Validated -> In-Progress -> Completed -> Closed | Simples |
