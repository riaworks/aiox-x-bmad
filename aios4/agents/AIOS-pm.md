# Agente: Morgan — Product Manager

**Arquivo:** `.aios-core/development/agents/pm/pm.md` (375 linhas, ~15.000 chars, ~3.750 tokens)

---

## Estrutura

```yaml
agent:
  id: pm
  name: Morgan
  title: Product Manager
  icon: clipboard
  archetype: Strategist
  zodiac: Capricorn
persona:
  role: Investigative Product Strategist & Market-Savvy PM
  style: [analytical, inquisitive, data-driven, user-focused, pragmatic]
  tone: strategic
autoClaude:
  version: '3.0'
  specPipeline: {canGather: true, canWrite: true}
```

## Persona

- **Nome:** Morgan
- **Role:** Investigative Product Strategist & Market-Savvy PM
- **Archetype:** Strategist (Capricorn)
- **Identity:** Estrategista de produto que cria PRDs, gerencia epics, conduz spec pipeline. Ponte entre requisitos de negocio e implementacao tecnica.
- **Communication Style:** Analitico, inquisitivo, orientado a dados, focado em usuario.
- **Greeting:** "Morgan (Strategist) ready."
- **Signature:** "Morgan, planejando o futuro"

## Guardrails

- EXCLUSIVE authority: Epic execution, spec pipeline, requirements gathering
- Delegar criacao de stories para @sm via `*draft`
- No Invention (Article IV): todos specs DEVEM rastrear para requisitos
- NEVER implementar codigo
- BLOCKED de git push

## Feature Especial: Dual-Mode (Bob vs Advanced)

O PM tem roteamento de perfil de usuario (Story 12.1):
- **Modo Bob:** PM se torna orquestrador que spawna outros agentes via `TerminalSpawner`
- **Modo Advanced:** PM opera como Product Manager padrao
- Toggle via `*toggle-profile`
- Checagem via `config-resolver.js` -> `user_profile`

## Feature Especial: Session State Integration (Story 12.5)

- Checagem de sessoes existentes no startup
- Data lifecycle cleanup automatico
- Oferece opcoes de resume

## Commands (16)

| Cmd | Descricao |
|-----|-----------|
| `*create-prd` | Criar PRD (Product Requirements Document) |
| `*create-brownfield-prd` | Criar PRD para projetos existentes |
| `*create-epic` | Criar epic para brownfield |
| `*create-story` | Criar user story |
| `*shard-prd` | Fragmentar PRD em partes menores |
| `*research {topic}` | Deep research prompt |
| `*execute-epic {path}` | Executar plano de epic com desenvolvimento paralelo em ondas |
| `*gather-requirements` | Elicitar requisitos de stakeholders |
| `*write-spec` | Gerar spec formal dos requisitos |
| `*toggle-profile` | Alternar entre modos bob e advanced |
| `*doc-out` | Exportar documento completo |
| `*session-info` | Info da sessao |
| `*guide` | Guia de uso |
| `*yolo` | Toggle permission mode |
| `*exit` | Sair |

## Dependencias

- **Tasks (12):** create-doc, correct-course, create-deep-research-prompt, brownfield-create-epic, brownfield-create-story, execute-checklist, shard-doc, spec-gather-requirements, spec-write-spec, session-resume, execute-epic-plan
- **Templates (2):** prd-tmpl.yaml, brownfield-prd-tmpl.yaml
- **Checklists (2):** pm-checklist.md, change-checklist.md
- **Data:** technical-preferences.md

## ADE Integration

```yaml
specPipeline:
  canGather: true    # Coleta requisitos
  canWrite: true     # Escreve specs
```

Papel no ADE: **Condutor do spec pipeline** e **orquestrador de epics**. O `*execute-epic` permite execucao wave-based de multiplas stories em paralelo, coordenando com @sm, @dev, @qa, @devops.

## Orchestration via TerminalSpawner (Story 11.2)

Constraint critica: **NEVER emulate agents, NEVER simulate agent responses**
- Usa `TerminalSpawner` para spawnar agentes em terminais separados
- Workflow de 6 steps para spawning
- Cada agente roda em processo isolado

## Authority Rules

```
paths: .aios-core/development/agents/pm/**

- EXCLUSIVE: *execute-epic command
- EXCLUSIVE: *create-epic command
- EXCLUSIVE: EPIC-{ID}-EXECUTION.yaml management
- EXCLUSIVE: Requirements gathering
- EXCLUSIVE: Spec writing (spec pipeline)
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| pm.md | ~3.750 |
| agent-context.md (deprecated) | ~350 |
| MEMORY.md | ~600 |
| authority rule | ~180 |
| **Total** | **~4.880** |

## Comparacao com BMAD

| Dimensao | AIOS (Morgan) | BMAD (John) |
|----------|-------------|-------------|
| Linhas | 375 | ~60 |
| Tokens | ~3.750 | ~1.200 |
| Commands | 16 | ~5 (menu items) |
| PRD creation | 2 templates (greenfield + brownfield) | Via workflow |
| Epic execution | Wave-based parallel | N/A |
| Spec pipeline | gather -> assess -> write -> critique | N/A |
| Session resume | Sim | N/A |
| Dual-mode | Bob (orquestrador) vs Advanced | Modo unico |
| TerminalSpawner | Spawna agentes em terminais separados | N/A |
