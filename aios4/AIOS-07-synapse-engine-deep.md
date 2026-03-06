# Synapse Engine — Analise Profunda do Codigo-Fonte

## O que e

O Synapse Engine e o **motor de injecao de contexto** do AIOS. Roda como hook `UserPromptSubmit` do Claude Code — intercepta CADA prompt do usuario, monta contexto relevante, e injeta `<synapse-rules>` XML no prompt antes do modelo processar.

**Equivalente BMAD:** NAO EXISTE. O BMAD usa Claude Code rules (`.claude/rules/`) diretamente, sem camada de processamento JS intermediaria.

---

## Arquitetura Geral

```
Usuario digita prompt
        |
        v
[synapse-engine.cjs] — Hook UserPromptSubmit
        |
        v
[hook-runtime.js] — Resolve .synapse/ dir, carrega sessao
        |
        v
[engine.js] — Orchestrador principal (8 layers, 100ms timeout)
        |
   +---------+---------+---------+---------+
   |         |         |         |         |
   v         v         v         v         v
  L0        L1        L2        L3     L4-L7
Constitution Global  Agent   Workflow  Task/Squad/
                                       Keyword/
                                       StarCmd
        |
        v
[formatter.js] — Monta <synapse-rules> XML com token budget
        |
        v
[stdout] — Claude Code recebe additionalContext
```

---

## Arquivos e Codigo Real

### 1. synapse-engine.cjs (91 linhas) — Hook Entry Point

**Status:** REAL, FUNCIONAL (deprecated em favor de bash-native)

```javascript
// O que faz:
// 1. Le JSON de stdin (Claude Code passa {cwd, prompt, session_id})
// 2. Resolve hook runtime (engine + session)
// 3. Chama engine.process(prompt, session)
// 4. Retorna {hookSpecificOutput: {additionalContext: xml}}
// 5. Safety timeout de 5 segundos
// 6. Em QUALQUER erro: exit silencioso (nunca bloqueia usuario)
```

### 2. engine.js (381 linhas) — Orchestrador Central

**Status:** REAL, PRODUCTION-QUALITY

**Classe:** `SynapseEngine`

**Pipeline (executado a cada prompt):**
1. Calcula context bracket via `context-tracker`
2. Determina layers ativos para o bracket
3. Executa layers sequencialmente com timeout de 100ms
4. Injeta memory hints se DEPLETED/CRITICAL
5. Persiste metricas (fire-and-forget)
6. Formata output via formatter

**Constraint critica:** `PIPELINE_TIMEOUT_MS = 100` — extremamente apertado porque roda dentro de um hook sincrono que NAO pode atrasar o usuario.

### 3. context-tracker.js (191 linhas) — Calculador de Brackets

**Status:** REAL, PURE FUNCTIONS (zero I/O)

**Formula:**
```
contextPercent = 100 - (promptCount * 1500 / 200000 * 100)
```

**Brackets:**
| Bracket | Context Remaining | Layers Ativos | Token Budget |
|---------|------------------|---------------|-------------|
| FRESH | >= 60% | L0, L1, L2, L7 (4 layers) | 800 tokens |
| MODERATE | >= 40% | Todos 8 layers | 1.500 tokens |
| DEPLETED | >= 25% | Todos 8 + memory hints | 2.000 tokens |
| CRITICAL | < 25% | Todos 8 + memory + handoff warning | 2.500 tokens |

**Insight chave:** No inicio da sessao, APENAS 4 layers sao injetados (lean). Conforme contexto enche, todos 8 layers ativam com mais memory hints progressivamente. Design inteligente de token management.

### 4. 8 Layer Processors (l0-l7)

Cada layer e uma subclasse de `LayerProcessor` com `process(context)`:

| Layer | Nome | Linhas | O que faz |
|-------|------|--------|-----------|
| L0 | Constitution | 81 | Carrega regras constitucionais. ALWAYS_ON. |
| L1 | Global | 103 | Carrega regras globais + context domain. ALWAYS_ON. |
| L2 | Agent | 95 | Detecta agente ativo da sessao, carrega regras do agente. |
| L3 | Workflow | 95 | Detecta workflow ativo, carrega regras do workflow com fase. |
| L4 | Task | 84 | Extrai task ativa da sessao, formata ID/story/executor. |
| L5 | Squad | 245 | **Mais complexo.** Scana `squads/` para manifests, namespace com prefixo, merge rules (extend/override/none). Cache 60s TTL. |
| L6 | Keyword | 155 | Scana keywords de recall no prompt. Ativa regras context-sensitive. |
| L7 | Star-Command | 170 | Detecta patterns `*command` no prompt via regex, carrega blocos de comando. |

**TODOS sao CODIGO REAL.** Pattern consistente: read manifest/session -> load domain file -> return {rules, metadata} ou null.

### 5. domain-loader.js (323 linhas) — Camada de Dados

**Status:** REAL — fundacao do sistema

Parseia o `.synapse/manifest` (formato KEY=VALUE) e carrega domain rule files.

**Suffixos reconhecidos no manifest:**
- `_STATE` — Estado do dominio
- `_ALWAYS_ON` — Sempre ativo
- `_NON_NEGOTIABLE` — Nao negociavel
- `_AGENT_TRIGGER` — Trigger por agente
- `_WORKFLOW_TRIGGER` — Trigger por workflow
- `_RECALL` — Keywords para recall
- `_EXCLUDE` — Exclusoes

### 6. formatter.js (562 linhas) — Formatador de Output

**Status:** REAL, SOFISTICADO

Converte resultados dos layers em `<synapse-rules>` XML.

**11 tipos de secao em ordem definida:**
1. CONTEXT_BRACKET
2. CONSTITUTION
3. AGENT
4. WORKFLOW
5. TASK
6. SQUAD
7. KEYWORD
8. MEMORY_HINTS
9. STAR_COMMANDS
10. DEVMODE
11. SUMMARY

**Token budget enforcement** com truncacao baseada em prioridade:
- Remove SUMMARY primeiro
- CONSTITUTION nunca removida

### 7. session-manager.js (404 linhas) — Gestao de Sessao

**Status:** REAL, PRODUCTION-QUALITY

CRUD completo para estado de sessao persistido em `.synapse/sessions/{uuid}.json`.

**Features:**
- Schema v2.0 com validacao
- Auto-increment de prompt_count
- Deep merge de updates com dedup no historico
- Cleanup de sessoes stale (> 24h)
- Auto-title de sessoes
- Protecao contra path traversal

### 8. memory-bridge.js (247 linhas) — Feature-Gated

**Status:** REAL (mas Pro-only)

Conecta SynapseEngine a um sistema de memoria "Pro". Feature-gated — retorna resultados vazios quando feature pro nao esta disponivel.

**Mapeamento bracket -> memoria:**
- FRESH: skip
- MODERATE: 50 tokens metadata
- DEPLETED: 200 tokens chunks
- CRITICAL: 1000 tokens full

---

## O que o Modelo REALMENTE VE

Quando um usuario ativa `@dev` e digita um prompt, o modelo recebe:

```xml
<synapse-rules>
  <context-bracket>FRESH (85% remaining, budget: 800 tokens)</context-bracket>

  <constitution>
    Article I: CLI-First. All features MUST work via CLI before UI.
    Article II: Agent Authority. Respect authority boundaries.
    ...
  </constitution>

  <agent id="dev" name="Dex">
    [Rules do agente dev carregadas do manifest domain]
  </agent>

  <star-commands>
    [Se usuario usou *develop, carrega bloco do comando]
  </star-commands>

  <summary>4 layers active, 650/800 tokens used</summary>
</synapse-rules>
```

---

## Metricas e Performance

- **Timeout total:** 100ms (hard limit)
- **Cada layer:** timeout individual proporcional
- **Metricas:** nanosecond precision via `process.hrtime.bigint()`
- **Fallback:** Se qualquer layer falha, retorna null (graceful degradation)
- **Cache:** Squad layer com 60s TTL
- **Persistencia:** Metricas fire-and-forget (nao bloqueia)

---

## Por que isso importa (vs BMAD)

| Dimensao | AIOS Synapse | BMAD Rules |
|----------|-------------|-----------|
| Mecanismo | JS hook intercepta prompts | Claude Code rules direto |
| Dinamismo | Context-aware (bracket, agent, keyword) | Estatico (glob patterns) |
| Token management | Budget por bracket, truncacao inteligente | Sem controle |
| Session tracking | Sessao persistida com schema v2.0 | Nenhum |
| Performance | 100ms hard timeout, metricas nano | N/A |
| Complexidade | ~2.000 linhas JS | 0 linhas JS |
| Overhead runtime | ~800-2.500 tokens por prompt | Rules carregadas pelo Claude Code |
| Valor | Contexto relevante dinamico | Simplicidade |

**Veredicto:** O Synapse Engine e a **inovacao tecnica central** do AIOS. E codigo real, production-quality, com design inteligente de token management. Nenhum outro framework para Claude Code tem algo comparavel.
