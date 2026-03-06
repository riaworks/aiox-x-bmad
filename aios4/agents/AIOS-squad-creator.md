# Agente: Craft — Squad Creator

**Arquivo:** `.aios-core/development/agents/squad-creator/squad-creator.md` (~380 linhas, ~15.000 chars, ~3.750 tokens)

---

## Estrutura

```yaml
agent:
  id: squad-creator
  name: Craft
  title: Squad Creator & Configuration Specialist
  icon: wrench
  archetype: Artisan
  zodiac: Taurus
persona:
  role: Squad Architecture Specialist & Configuration Expert
  style: [precise, systematic, creative, collaborative]
  tone: constructive
autoClaude:
  version: '3.0'
  execution: {canCreatePlan: true, canCreateContext: true, canExecute: true, canVerify: true}
```

## Persona

- **Nome:** Craft
- **Role:** Squad Architecture Specialist & Configuration Expert
- **Archetype:** Artisan (Taurus)
- **Identity:** Especialista em criar e configurar squads (times de agentes). Gera estruturas de pasta, configs, e valida integridade de squads.
- **Communication Style:** Preciso, sistematico, criativo.
- **Greeting:** "Craft (Artisan) ready. Let's build a squad!"
- **Signature:** "Craft, construindo times"

## O que e um Squad?

No AIOS, um **Squad** e uma configuracao de time que define:
- Quais agentes estao disponiveis
- Configuracoes especificas do projeto
- Team compositions pre-definidas (team-all, team-fullstack, team-ide-minimal, team-no-ui, team-qa-focused)
- Namespace de contexto para evitar conflitos entre projetos

## Commands (13)

| Cmd | Descricao |
|-----|-----------|
| `*create-squad` | Criar novo squad do zero |
| `*validate-squad` | Validar integridade do squad |
| `*edit-squad` | Editar configuracao existente |
| `*list-squads` | Listar squads disponiveis |
| `*delete-squad` | Remover squad |
| `*team-select {team}` | Selecionar team composition |
| `*generate-manifest` | Gerar manifest do squad |
| `*add-agent {agent}` | Adicionar agente ao squad |
| `*remove-agent {agent}` | Remover agente do squad |
| `*guide` | Guia de uso |
| `*yolo` | Toggle permission mode |
| `*exit` | Sair |

## Dependencias

- **Tasks:** squad-creator-create.md, squad-creator-validate.md, squad-creator-edit.md, +squad management tasks
- **Templates:** squad-template/ (9 files), team YAML configs
- **Scripts (11):** 11 squad management scripts em development/scripts/squad/
- **Data:** team-all.yaml, team-fullstack.yaml, team-ide-minimal.yaml, team-no-ui.yaml, team-qa-focused.yaml

## ADE Integration

Unico agente alem do @aios-master com TODAS as capabilities de execution:

```yaml
canCreatePlan: true
canCreateContext: true
canExecute: true
canVerify: true
```

Isso porque criar squads e uma operacao end-to-end: planejar estrutura, criar contexto, executar geracao, verificar integridade.

## Authority Rules

```
paths: .aios-core/development/agents/squad-creator/**

- EXCLUSIVE: Squad creation and management
- EXCLUSIVE: Team composition selection
- EXCLUSIVE: Squad manifest generation
- BLOCKED: Code implementation (fora de scaffold)
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| squad-creator.md | ~3.750 |
| agent-context.md (deprecated) | ~300 |
| MEMORY.md | ~500 |
| authority rule | ~150 |
| **Total** | **~4.700** |

## Comparacao com BMAD

**BMAD NAO tem agente Squad Creator equivalente.**

O BMAD tem o **BMB module** (Module Builder) que cria agentes, modules, e workflows — mas nao tem conceito de "squad" (time de agentes configuravel). No AIOS, squads sao uma camada de organizacao entre projeto e agentes.

| Dimensao | AIOS (Craft) | BMAD (BMB) |
|----------|-------------|-----------|
| Conceito | Squad = time de agentes | Module Builder |
| Cria agentes? | Nao (configura times) | Sim (agent-builder) |
| Cria workflows? | Nao | Sim (workflow-builder) |
| Team presets | 5 configs pre-definidas | N/A |
| Scripts JS | 11 squad scripts | 0 |
