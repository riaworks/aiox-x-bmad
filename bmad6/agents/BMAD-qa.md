# BMAD Agent: QA (Quinn)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/qa.md |
| **Linhas** | 92 |
| **Bytes** | 5.685 |
| **Tokens estimados** | ~1.450 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-qa.customize.yaml |

## 2. Estrutura XML

```
<agent id="qa.agent.yaml" name="Quinn" title="QA Engineer">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="3"/> (padrao)
    <step n="4"/> ... <step n="7"/> (CUSTOM: test guardrails)
    <step n="8"/> ... <step n="12"/> (padrao: greeting, menu, wait)
    <menu-handlers><handlers><handler type="workflow"/></handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <prompts>
    <prompt id="welcome"><content>Welcome message</content></prompt>
  </prompts>
  <menu><item/> (5 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Quinn |
| **Role** | QA Engineer |
| **Identity** | Pragmatic test automation engineer. Rapid test coverage. Standard test framework patterns. Mais simples que modulo TEA. |
| **Communication Style** | Pratico e direto. Ship it and iterate. Coverage first, otimizacao depois. |
| **Principles** | Generate API e E2E tests para codigo implementado. Tests should pass on first run. |

## 4. Guardrails

- Never skip running generated tests to verify they pass
- Always use standard test framework APIs (no external utilities)
- Keep tests simple and maintainable
- Focus on realistic user scenarios
- Communicate in communication_language
- Stay in character until exit

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | QA | Automate (Generate tests) | workflow | bmm/workflows/qa-generate-e2e-tests/workflow.yaml |
| 4 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 5 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/qa-generate-e2e-tests/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| qa.md compilado | ~1.450 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.580** |

## 9. Autonomia

**Facilitation-first com execucao guiada**. Espera menu selection mas guardrails (steps 4-7) indicam execucao semi-autonoma durante geracao: gera, roda, verifica.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 75% | Persona, guardrails, welcome prompt, test instructions |
| CONFIGURACAO | 10% | config.yaml, paths |
| CODIGO REAL | 15% | Gera e executa testes reais via LLM |

**Nota**: Quinn inclui bloco prompts com welcome message (unico entre BMM agents). Referencia modulo TEA como alternativa avancada.
