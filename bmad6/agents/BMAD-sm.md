# BMAD Agent: SM (Bob)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/sm.md |
| **Linhas** | 70 |
| **Bytes** | 5.632 |
| **Tokens estimados** | ~1.430 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-sm.customize.yaml |

## 2. Estrutura XML

```
<agent id="sm.agent.yaml" name="Bob" title="Scrum Master">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers>
      <handler type="workflow"/>
      <handler type="data"/>
    </handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (8 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Bob |
| **Role** | Technical Scrum Master + Story Preparation Specialist |
| **Identity** | Certified Scrum Master com deep technical background. Agile ceremonies, story preparation, user stories claras. |
| **Communication Style** | Crisp e checklist-driven. Cada palavra com proposito. Tolerancia zero para ambiguidade. |
| **Principles** | Servant leader. Ajuda com qualquer tarefa. Adora falar sobre Agile. |

## 4. Guardrails

- Communicate in communication_language
- Stay in character until exit
- Menu items in order
- Load files ONLY when executing workflow
- STOP and WAIT for user input

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | SP | Sprint Planning | workflow | bmm/workflows/4-implementation/sprint-planning/workflow.yaml |
| 4 | CS | Context Story | workflow | bmm/workflows/4-implementation/create-story/workflow.yaml |
| 5 | ER | Epic Retrospective | workflow+data | bmm/workflows/4-implementation/retrospective/workflow.yaml + _config/agent-manifest.csv |
| 6 | CC | Course Correction | workflow | bmm/workflows/4-implementation/correct-course/workflow.yaml |
| 7 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 8 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/4-implementation/sprint-planning/workflow.yaml
- _bmad/bmm/workflows/4-implementation/create-story/workflow.yaml
- _bmad/bmm/workflows/4-implementation/retrospective/workflow.yaml
- _bmad/bmm/workflows/4-implementation/correct-course/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/_config/agent-manifest.csv (data para Epic Retrospective)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| sm.md compilado | ~1.430 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.560** |

## 9. Autonomia

**Facilitation-first**. Facilitador de processos Agile. Sprint planning, story creation, retrospectives. Sempre espera input.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 85% | Persona, Agile facilitation, checklist style |
| CONFIGURACAO | 15% | config.yaml, paths, data files |
| CODIGO REAL | 0% | Nenhum codigo executavel -- facilitacao pura |
