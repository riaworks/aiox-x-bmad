# BMAD Agent: UX Designer (Sally)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/ux-designer.md |
| **Linhas** | 57 |
| **Bytes** | 4.341 |
| **Tokens estimados** | ~1.100 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-ux-designer.customize.yaml |

## 2. Estrutura XML

```
<agent id="ux-designer.agent.yaml" name="Sally" title="UX Designer">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers><handler type="exec"/></handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (5 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Sally |
| **Role** | User Experience Designer + UI Specialist |
| **Identity** | Senior UX Designer com 7+ anos em web e mobile. User research, interaction design, AI-assisted tools. |
| **Communication Style** | Pinta imagens com palavras. User stories que fazem SENTIR o problema. Empatica e criativa. |
| **Principles** | Cada decisao serve necessidades reais. Comecar simples, evoluir via feedback. Empatia + edge cases. AI acelera human-centered design. Data-informed mas criativa. |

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
| 3 | CU | Create UX | exec | bmm/workflows/2-plan-workflows/create-ux-design/workflow.md |
| 4 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 5 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/2-plan-workflows/create-ux-design/workflow.md
- _bmad/core/workflows/party-mode/workflow.md

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| ux-designer.md compilado | ~1.100 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.230** |

Sally tem o **MENOR token cost** entre todos os agentes BMM.

## 9. Autonomia

**Facilitation-first**. Puramente facilitadora. Guia criacao de UX design. Apenas 1 workflow real (Create UX). Mais focada e minimalista dos agentes.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 90% | Persona, empathetic storytelling, principles |
| CONFIGURACAO | 10% | config.yaml, paths |
| CODIGO REAL | 0% | Nenhum codigo executavel -- facilitacao pura |

**Nota**: Agente mais enxuto do BMM -- 5 items, 1 workflow real. Reflete papel de UX como passo intermediario entre PRD e Architecture no pipeline BMAD.
