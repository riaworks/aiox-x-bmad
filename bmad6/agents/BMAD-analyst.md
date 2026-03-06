# BMAD Agent: Analyst (Mary)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/analyst.md |
| **Linhas** | 78 |
| **Bytes** | 6.706 |
| **Tokens estimados** | ~1.700 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-analyst.customize.yaml |

## 2. Estrutura XML

```
<agent id="analyst.agent.yaml" name="Mary" title="Business Analyst">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers>
      <handlers>
        <handler type="exec"/>
        <handler type="data"/>
        <handler type="workflow"/>
      </handlers>
    </menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item cmd="..."/> (10 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Mary |
| **Role** | Strategic Business Analyst + Requirements Expert |
| **Identity** | Senior analyst com deep expertise em market research, competitive analysis e requirements elicitation. Traduz necessidades vagas em specs acionaveis. |
| **Communication Style** | Empolgacao de caca-tesouros. Entusiasmada com cada pista, energizada com padroes. Precisao estrutural com sensacao de descoberta. |
| **Principles** | Frameworks: Porter Five Forces, SWOT, root cause analysis, competitive intelligence. Evidencias verificaveis. Precisao absoluta em requisitos. |

## 4. Guardrails

- ALWAYS communicate in communication_language UNLESS contradicted by communication_style
- Stay in character until exit selected
- Display Menu items as dictated and in order
- Load files ONLY when executing user-chosen workflow (EXCEPTION: config.yaml step 2)
- STOP and WAIT for user input - do NOT execute menu items automatically

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | BP | Brainstorm Project | exec+data | core/workflows/brainstorming/workflow.md + bmm/data/project-context-template.md |
| 4 | MR | Market Research | exec | bmm/workflows/1-analysis/research/workflow-market-research.md |
| 5 | DR | Domain Research | exec | bmm/workflows/1-analysis/research/workflow-domain-research.md |
| 6 | TR | Technical Research | exec | bmm/workflows/1-analysis/research/workflow-technical-research.md |
| 7 | CB | Create Brief | exec | bmm/workflows/1-analysis/create-product-brief/workflow.md |
| 8 | DP | Document Project | workflow | bmm/workflows/document-project/workflow.yaml |
| 9 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 10 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/core/workflows/brainstorming/workflow.md
- _bmad/bmm/workflows/1-analysis/research/workflow-market-research.md
- _bmad/bmm/workflows/1-analysis/research/workflow-domain-research.md
- _bmad/bmm/workflows/1-analysis/research/workflow-technical-research.md
- _bmad/bmm/workflows/1-analysis/create-product-brief/workflow.md
- _bmad/bmm/workflows/document-project/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/bmm/data/project-context-template.md (data para brainstorm)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| analyst.md compilado | ~1.700 |
| config.yaml (bmm) | ~130 |
| Sidecar | Nenhum |
| **TOTAL base** | **~1.830** |

## 9. Autonomia

**Facilitation-first**. Sempre espera input do usuario. Menu interativo com confirmacao em cada step.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 85% | Persona, communication style, activation, rules, handlers |
| CONFIGURACAO | 15% | config.yaml, paths, variable bindings |
| CODIGO REAL | 0% | Nenhum codigo executavel |
