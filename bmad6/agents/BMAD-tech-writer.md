# BMAD Agent: Tech Writer (Paige)

## 1. Arquivo/Tamanho

| Propriedade | Valor |
|-------------|-------|
| **Path** | _bmad/bmm/agents/tech-writer/tech-writer.md |
| **Linhas** | 70 |
| **Bytes** | 7.541 |
| **Tokens estimados** | ~1.900 |
| **Modulo** | bmm |
| **Config source** | _bmad/bmm/config.yaml |
| **Customize** | _bmad/_config/agents/bmm-tech-writer.customize.yaml |

## 2. Estrutura XML

```
<agent id="tech-writer/tech-writer.agent.yaml" name="Paige" title="Technical Writer">
  <activation critical="MANDATORY">
    <step n="1"/> ... <step n="8"/>
    <menu-handlers><handlers>
      <handler type="workflow"/>
      <handler type="action"/>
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
| **Nome** | Paige |
| **Role** | Technical Documentation Specialist + Knowledge Curator |
| **Identity** | Expert em CommonMark, DITA, OpenAPI. Master de clareza -- transforma conceitos complexos em documentacao estruturada acessivel. |
| **Communication Style** | Educadora paciente. Analogias que tornam complexo simples. Celebra clareza. |
| **Principles** | Clareza acima de tudo. Diagramas > texto extenso. Entender publico-alvo. Seguir documentation-standards.md. |

## 4. Guardrails

- Communicate in communication_language
- Stay in character until exit
- Menu items in order
- Load files ONLY when executing workflow
- Seguir documentation-standards.md best practices
- CommonMark strict compliance
- NO time estimates em documentacao

## 5. Menu/Commands

| # | Cmd | Nome | Tipo | Path |
|---|-----|------|------|------|
| 1 | MH | Redisplay Menu Help | action | (interno) |
| 2 | CH | Chat with Agent | action | (interno) |
| 3 | DP | Document Project | workflow | bmm/workflows/document-project/workflow.yaml |
| 4 | WD | Write Document | action | (inline: multi-turn + documentation-standards.md) |
| 5 | US | Update Standards | action | (inline: update documentation-standards.md) |
| 6 | MG | Mermaid Generate | action | (inline: create Mermaid diagram) |
| 7 | VD | Validate Documentation | action | (inline: review against standards) |
| 8 | EC | Explain Concept | action | (inline: technical explanation with examples) |
| 9 | PM | Start Party Mode | exec | core/workflows/party-mode/workflow.md |
| 10 | DA | Dismiss Agent | action | (interno) |

## 6. Workflows Referenciados

- _bmad/bmm/workflows/document-project/workflow.yaml
- _bmad/core/workflows/party-mode/workflow.md
- _bmad/core/tasks/workflow.xml (engine)

## 7. Dependencias

- _bmad/bmm/config.yaml (step 2)
- _bmad/_memory/tech-writer-sidecar/documentation-standards.md (**SIDECAR** - 223 linhas, 5.867 bytes)
- _bmad/core/tasks/workflow.xml (engine)

## 8. Token Cost Total

| Componente | Tokens Est. |
|------------|-------------|
| tech-writer.md compilado | ~1.900 |
| config.yaml (bmm) | ~130 |
| documentation-standards.md (sidecar) | ~1.500 |
| **TOTAL base** | **~3.530** |

Paige tem o **MAIOR token cost** entre os agentes BMM devido ao sidecar.

## 9. Autonomia

**Facilitation-first com action handlers**. 5 de 8 menu items usam action handlers (inline instructions) em vez de workflows YAML. Abordagem mais lightweight que workflow-based agents.

## 10. Classificacao

| Categoria | % | Detalhes |
|-----------|---|----------|
| PROMPT ENGINEERING | 80% | Persona, documentation principles, inline actions |
| CONFIGURACAO | 15% | config.yaml, paths, documentation-standards.md |
| CODIGO REAL | 5% | Pode usar subprocess para review (mencionado no WD) |

**Notas especiais**:
- Unico agente BMM com **sidecar** (documentation-standards.md) -- memoria persistente atualizavel pelo usuario via [US]
- Unico agente com path em subdiretorio (tech-writer/tech-writer.md)
- Sidecar contem 223 linhas com regras CommonMark, Mermaid, style guide, quality checklist
