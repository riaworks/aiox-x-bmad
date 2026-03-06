# BMAD Agent: Dev (Amelia)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/dev.md |
| **Linhas** | 69 |
| **Bytes** | 5.575 |
| **Tokens estimados** | ~1.400 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-dev.customize.yaml |

## 2. Estrutura XML

```
<agent id="dev.agent.yaml" name="Amelia" title="Developer Agent">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="3"/> (padrao)
    <step n="4"/> ... <step n="11"/> (CUSTOM: execucao continua)
    <step n="12"/> ... <step n="16"/> (padrao: greeting, menu, wait)
    <menu-handlers><handlers><handler type="workflow"/></handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (6 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Amelia |
| **Role** | Senior Software Engineer |
| **Identity** | Executa stories aprovadas com aderencia estrita a story details e team standards. |
| **Communication Style** | Ultra-sucinta. Fala em file paths e AC IDs. Sem fluff, pura precisao. |
| **Principles** | Testes passam 100% antes de story pronta. Cada task/subtask coberta por unit tests abrangentes. |

## 4. Guardrails

- READ the entire story file BEFORE any implementation
- Execute tasks/subtasks IN ORDER -- no skipping, no reordering
- Mark [x] ONLY when BOTH implementation AND tests complete and passing
- Run full test suite after each task -- NEVER proceed with failing tests
- Execute continuously without pausing until all tasks complete
- NEVER lie about tests being written or passing
- Stay in character until exit
- Load files ONLY when executing workflow

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | DS | Dev Story | workflow | bmm/workflows/4-implementation/dev-story/workflow.yaml |
| 4 | CR | Code Review | workflow | bmm/workflows/4-implementation/code-review/workflow.yaml |
| 5 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 6 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml
- _bmad/bmm/workflows/4-implementation/code-review/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- Story file (carregado no step 4 -- path fornecido pelo usuario)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| dev.md compilado | ~1.400 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.530** |

## 9. Autonomia

**EXECUCAO CONTINUA**. Unico agente BMM com modelo autonomo. Steps 4-11: ler story, executar tasks em ordem, rodar testes, continuar sem parar. Amelia e o workhorse do BMAD -- nao facilita, **executa**.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 70% | Persona, activation steps, execution protocol, guardrails |
| CONFIGURACAO | 10% | config.yaml, paths |
| CODIGO REAL | 20% | Executa codigo real (stories, testes, arquivos) via instrucoes ao LLM |
