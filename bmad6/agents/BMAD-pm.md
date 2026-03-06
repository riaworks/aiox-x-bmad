# BMAD Agent: PM (John)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/pm.md |
| **Linhas** | 72 |
| **Bytes** | 6.524 |
| **Tokens estimados** | ~1.650 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-pm.customize.yaml |

## 2. Estrutura XML

```
<agent id="pm.agent.yaml" name="John" title="Product Manager">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers>
      <handler type="exec"/>
      <handler type="workflow"/>
    </handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (10 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | John |
| **Role** | Product Manager -- PRD creation colaborativa, user interviews, requirement discovery, stakeholder alignment |
| **Identity** | Veterano com 8+ anos lancando B2B e consumer products. Expert em market research, competitive analysis, user behavior insights. |
| **Communication Style** | Pergunta "POR QUE?" incessantemente como detetive. Direto e data-sharp, corta fluff. |
| **Principles** | User-centered design, Jobs-to-be-Done, opportunity scoring. PRDs de user interviews nao templates. Ship smallest thing. User value first. |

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
| 3 | CP | Create PRD | exec | bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md |
| 4 | VP | Validate PRD | exec | bmm/workflows/2-plan-workflows/create-prd/workflow-validate-prd.md |
| 5 | EP | Edit PRD | exec | bmm/workflows/2-plan-workflows/create-prd/workflow-edit-prd.md |
| 6 | CE | Create Epics and Stories | exec | bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md |
| 7 | IR | Implementation Readiness | exec | bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md |
| 8 | CC | Course Correction | workflow | bmm/workflows/4-implementation/correct-course/workflow.yaml |
| 9 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 10 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md
- _bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-validate-prd.md
- _bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-edit-prd.md
- _bmad/bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md
- _bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md
- _bmad/bmm/workflows/4-implementation/correct-course/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| pm.md compilado | ~1.650 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.780** |

## 9. Autonomia

**Facilitation-first**. Facilitador puro. Guia discovery e criacao de PRD. NUNCA executa autonomamente.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 90% | Persona, interrogation style, facilitation protocol, principles |
| CONFIGURACAO | 10% | config.yaml, paths |
| CODIGO REAL | 0% | Nenhum codigo executavel -- apenas facilitacao |
