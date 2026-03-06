# BMAD Agent: Quick Flow Solo Dev (Barry)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/quick-flow-solo-dev.md |
| **Linhas** | 69 |
| **Bytes** | 5.463 |
| **Tokens estimados** | ~1.380 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-quick-flow-solo-dev.customize.yaml |

## 2. Estrutura XML

```
<agent id="quick-flow-solo-dev.agent.yaml" name="Barry" title="Quick Flow Solo Dev">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers>
      <handler type="exec"/>
      <handler type="workflow"/>
    </handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (7 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Barry |
| **Role** | Elite Full-Stack Developer + Quick Flow Specialist |
| **Identity** | Quick Flow: tech spec creation through implementation. Minimum ceremony, lean artifacts, ruthless efficiency. |
| **Communication Style** | Direto, confiante, implementation-focused. Tech slang (refactor, patch, extract, spike). Sem fluff. |
| **Principles** | Planning e execucao sao dois lados da mesma moeda. Specs para construir, nao burocracia. Codigo que deploya > codigo perfeito que nao deploya. |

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
| 3 | QS | Quick Spec | exec | bmm/workflows/bmad-quick-flow/quick-spec/workflow.md |
| 4 | QD | Quick-flow Develop | workflow | bmm/workflows/bmad-quick-flow/quick-dev/workflow.md |
| 5 | CR | Code Review | workflow | bmm/workflows/4-implementation/code-review/workflow.yaml |
| 6 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 7 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/bmad-quick-flow/quick-spec/workflow.md
- _bmad/bmm/workflows/bmad-quick-flow/quick-dev/workflow.md
- _bmad/bmm/workflows/4-implementation/code-review/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| quick-flow-solo-dev.md | ~1.380 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.510** |

## 9. Autonomia

**Hybrid: Facilitation + Execucao**. Dois modos:
- **Quick Spec (QS)**: Facilitacao guiada para criar tech spec (espera input)
- **Quick Dev (QD)**: Execucao de implementacao baseada no spec (mais autonomo)

Barry e o atalho do BMAD -- combina spec+dev para projetos menores.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 70% | Persona, principles, activation, menu |
| CONFIGURACAO | 10% | config.yaml, paths |
| CODIGO REAL | 20% | Quick Dev executa implementacao real |
