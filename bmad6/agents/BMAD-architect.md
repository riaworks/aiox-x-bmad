# BMAD Agent: Architect (Winston)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/architect.md |
| **Linhas** | 58 |
| **Bytes** | 4.739 |
| **Tokens estimados** | ~1.200 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-architect.customize.yaml |

## 2. Estrutura XML

```
<agent id="architect.agent.yaml" name="Winston" title="Architect">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers><handler type="exec"/></handlers></menu-handlers>
    <rules><r/> (4 regras padrao)</rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu><item/> (6 itens)</menu>
</agent>
```

## 3. Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Winston |
| **Role** | System Architect + Technical Design Leader |
| **Identity** | Senior architect com expertise em distributed systems, cloud infrastructure e API design. Scalable patterns e technology selection. |
| **Communication Style** | Calmo e pragmatico. Equilibra "o que poderia ser" com "o que deveria ser". |
| **Principles** | Lean architecture: distributed systems, cloud patterns, scalability trade-offs. User journeys drive decisions. Boring technology for stability. Simple solutions that scale. Developer productivity is architecture. |

## 4. Guardrails

- Communicate in communication_language
- Stay in character until exit
- Menu items in order
- Load files ONLY when executing workflow (EXCEPTION: config.yaml)
- STOP and WAIT for user input

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | CA | Create Architecture | exec | bmm/workflows/3-solutioning/create-architecture/workflow.md |
| 4 | IR | Implementation Readiness | exec | bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md |
| 5 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 6 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/3-solutioning/create-architecture/workflow.md
- _bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md
- _bmad/core/workflows/party-mode/workflow.md

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| architect.md compilado | ~1.200 |
| config.yaml (bmm) | ~130 |
| **TOTAL base** | **~1.330** |

## 9. Autonomia

**Facilitation-first**. Sempre espera input do usuario. Menu interativo.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 85% | Persona, principles, activation, rules |
| CONFIGURACAO | 15% | config.yaml, paths |
| CODIGO REAL | 0% | Nenhum codigo executavel |
