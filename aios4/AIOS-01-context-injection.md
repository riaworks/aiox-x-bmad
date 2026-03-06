# 01 - Synapse Engine: Pipeline Completo de Injecao de Contexto

> Documentacao tecnica gerada a partir da analise direta do codigo-fonte do Synapse Engine.
> Arquivos-base: `.aios-core/core/synapse/` (engine.js, layers/, context/, output/, memory/, session/)

---

## 1. Diagrama do Fluxo Completo

```
 HUMANO DIGITA PROMPT
       |
       v
 [Hook de Interceptacao]
   - Claude Code hook captura o prompt antes de enviar ao modelo
   - Hook instancia SynapseEngine(synapsePath, config)
   - Registra _hookBootTime via process.hrtime.bigint()
       |
       v
 [SynapseEngine.process(prompt, session, processConfig)]
   |
   |--- (1) CALCULO DO BRACKET --------------------------------
   |    estimateContextPercent(session.prompt_count)
   |      Formula: 100 - ((promptCount * 1500) / 200000 * 100)
   |      Clamped: 0-100
   |    calculateBracket(contextPercent)
   |      >= 60% -> FRESH
   |      >= 40% -> MODERATE
   |      >= 25% -> DEPLETED
   |      <  25% -> CRITICAL
   |    getActiveLayers(bracket) -> quais layers (0-7) executam
   |    getTokenBudget(bracket) -> orcamento maximo de tokens
   |
   |--- (2) EXECUCAO SEQUENCIAL DAS LAYERS --------------------
   |    Para cada layer em [L0, L1, L2, L3, L4, L5, L6, L7]:
   |      a) Verifica se layer.layer esta em activeLayers
   |         (bracket FRESH so permite [0,1,2,7])
   |      b) Verifica timeout global do pipeline (100ms)
   |      c) Monta context via buildLayerContext():
   |         { prompt, session, config: {synapsePath, manifest}, previousLayers }
   |      d) Chama layer._safeProcess(context)
   |         - Wrapper com try/catch + monitoramento de timeout
   |         - Internamente chama layer.process(context)
   |      e) Se retornou { rules: string[], metadata: object }:
   |         -> adiciona a results[] e previousLayers[]
   |         -> registra metricas em PipelineMetrics
   |      f) Se retornou null: registra como "skipped"
   |
   |    L0: Constitution  -> le .synapse/constitution       [ALWAYS_ON]
   |    L1: Global        -> le .synapse/global + .synapse/context [ALWAYS_ON]
   |    L2: Agent         -> le .synapse/agent-{id}         [session.active_agent.id]
   |    L3: Workflow       -> le .synapse/workflow-{id}      [session.active_workflow.id]
   |    L4: Task          -> extrai session.active_task      [session.active_task.id]
   |    L5: Squad         -> scan squads/*/. synapse/manifest [filesystem scan + cache 60s]
   |    L6: Keyword       -> matchKeywords no prompt vs recall [prompt content]
   |    L7: Star-Command  -> regex /\*([a-z][\w-]*)/gi no prompt [*comando]
   |
   |--- (3) MEMORY BRIDGE (feature-gated) ---------------------
   |    Se bracket == DEPLETED ou CRITICAL:
   |      memoryBridge.getMemoryHints(agentId, bracket, tokenBudget)
   |      - Feature gate: require('pro/license/feature-gate')
   |      - Timeout de 15ms
   |      - Bracket -> layer mapping:
   |        FRESH=skip, MODERATE=50tok, DEPLETED=200tok, CRITICAL=1000tok
   |
   |--- (4) METRICAS E PERSISTENCIA ---------------------------
   |    _persistHookMetrics() -> .synapse/metrics/hook-metrics.json
   |    Inclui hookBootMs, totalDuration, layers, rules por camada
   |
   |--- (5) FORMATACAO FINAL ----------------------------------
   |    formatSynapseRules(results, bracket, contextPercent,
   |                       session, devmode, metrics,
   |                       tokenBudget, showHandoffWarning)
   |      a) Categoriza results por secao via LAYER_TO_SECTION
   |      b) Monta secoes na ordem SECTION_ORDER
   |      c) Aplica enforceTokenBudget() — remove do fim primeiro
   |      d) Envolve tudo em <synapse-rules>...</synapse-rules>
       |
       v
 [XML OUTPUT]
   <synapse-rules>
     [CONTEXT BRACKET] ...
     [CONSTITUTION] ...
     [ACTIVE AGENT: @dev] ...
     [ACTIVE WORKFLOW: story-dev] ...
     [TASK CONTEXT] ...
     [SQUAD: nome] ...
     [KEYWORD MATCHES] ...
     [STAR-COMMANDS] ...
     [MEMORY HINTS] ...
     [DEVMODE STATUS] ...
     [LOADED DOMAINS SUMMARY] ...
   </synapse-rules>
       |
       v
 [MODELO RECEBE]
   O prompt do usuario chega ao Claude com o bloco
   <synapse-rules> prepended/appended ao conteudo.
   O modelo usa essas regras para guiar comportamento.
```

---

## 2. Tabela de Camadas (L0-L7)

| Camada | Nome | Classe | Trigger / Condicao de Ativacao | Arquivos Lidos do Disco | Regras Injetadas | Timeout (ms) | Tokens Estimados |
|--------|------|--------|-------------------------------|------------------------|-----------------|-------------|-----------------|
| **L0** | Constitution | `L0ConstitutionProcessor` | **ALWAYS_ON** — executa independente de sessao. Ativo em TODOS os brackets. | `.synapse/constitution` (ou `manifest.domains.CONSTITUTION.file`) via `loadDomainFile()` | 6 artigos constitucionais. Flag `nonNegotiable: true` no manifest valida se sao inviolaveis. Cada artigo e uma string no array rules[]. | 5 | ~200-300 (6 artigos, ~40-50 palavras cada) |
| **L1** | Global | `L1GlobalProcessor` | **ALWAYS_ON** — executa independente de sessao. Ativo em TODOS os brackets. | `.synapse/global` + `.synapse/context` (ou caminhos do manifest para domainKeys GLOBAL e CONTEXT) via `loadDomainFile()` | Regras globais (coding standards, convencoes) + regras de contexto (bracket-specific). Combina: global primeiro, context segundo. | 10 | ~300-500 (depende do conteudo dos dois arquivos) |
| **L2** | Agent | `L2AgentProcessor` | `session.active_agent.id` deve existir. Busca no manifest um domain com `agentTrigger === agentId`. Ativo em brackets FRESH, MODERATE, DEPLETED, CRITICAL. | `.synapse/agent-{id}` (ou `manifest.domains[key].file`) via `loadDomainFile()` | Regras especificas do agente ativo (persona, restricoes, autoridade). Marca `hasAuthority: true` se alguma regra contem 'AUTH'. | 15 | ~200-400 (varia por agente) |
| **L3** | Workflow | `L3WorkflowProcessor` | `session.active_workflow.id` deve existir. Busca no manifest um domain com `workflowTrigger === workflowId`. Ativo **apenas** em MODERATE, DEPLETED, CRITICAL (nao ativo em FRESH). | `.synapse/workflow-{id}` (ou `manifest.domains[key].file`) via `loadDomainFile()` | Regras do workflow ativo (fases, gates, procedimentos). Inclui `phase` do `session.active_workflow.current_phase`. | 15 | ~150-300 (depende do workflow) |
| **L4** | Task | `L4TaskProcessor` | `session.active_task.id` deve existir. **Nao le arquivos do disco** — extrai dados diretamente da sessao. Ativo **apenas** em MODERATE, DEPLETED, CRITICAL. | **Nenhum** — dados vem de `session.active_task` | Formata regras a partir de: `Active Task: {id}`, `Story: {story}`, `Executor: {executor_type}`. Maximo 3 regras. | 20 | ~20-50 (3 linhas curtas) |
| **L5** | Squad | `L5SquadProcessor` | Diretorio `squads/` deve existir (irmao de `.synapse/`). Scanneia `squads/*/. synapse/manifest`. Cache de 60s em `.synapse/cache/squad-manifests.json`. Ativo **apenas** em MODERATE, DEPLETED, CRITICAL. | `squads/{name}/.synapse/manifest` (via `parseManifest`) + `squads/{name}/.synapse/{domain-file}` (via `loadDomainFile`) para cada domain do squad | Regras de todos os squads instalados. Namespace: `{SQUAD_UPPER}_{DOMAIN_KEY}`. Prioriza `session.active_squad.name`. Merge modes: extend/override/none. | 20 | ~100-500 (proporcional ao numero de squads e domains) |
| **L6** | Keyword | `L6KeywordProcessor` | Prompt deve existir. Itera todos os domains do manifest que possuem `recall` keywords. Faz `matchKeywords(prompt, domain.recall)`. Checa `isExcluded()` com globalExclude + domain.exclude. Deduplica contra previousLayers. Ativo **apenas** em MODERATE, DEPLETED, CRITICAL. | `.synapse/{domain-file}` para cada domain com keyword match (via `loadDomainFile`) | Regras de domains cujas keywords casaram com o prompt do usuario. Ex: se o prompt contem "deploy", carrega o domain DEPLOY. | 15 | ~100-300 (depende de quantos domains matcham) |
| **L7** | Star-Command | `L7StarCommandProcessor` | Prompt deve conter padrao `*comando` (regex: `/\*([a-z][\w-]*)/gi`). Ativo em TODOS os brackets (FRESH inclui L7). | `.synapse/commands` (domain file unico) via `loadDomainFile()` | Regras especificas do bloco `[*comando]` dentro do arquivo commands. Multiplos star-commands no mesmo prompt sao suportados. Blocos delimitados por `[*command] HEADER:`. | 5 | ~50-200 (depende do comando) |

### Observacoes sobre os Triggers

- **L0 e L1**: Sempre executam, sem condicao. Sao a base constitucional e global.
- **L2**: Depende de `session.active_agent.id` + match de `agentTrigger` no manifest.
- **L3**: Depende de `session.active_workflow.id` + match de `workflowTrigger` no manifest.
- **L4**: Depende de `session.active_task` ter um `id` valido.
- **L5**: Depende da existencia do diretorio `squads/` no projeto.
- **L6**: Depende de keywords de recall no manifest casarem com o prompt.
- **L7**: Depende do padrao `*palavra` no prompt do usuario.

---

## 3. Context Brackets (Context Tracker)

O modulo `context-tracker.js` e **puramente aritmetico** — zero I/O, zero dependencias externas. Calcula brackets com base na porcentagem de contexto restante.

### 3.1 Formula de Estimativa

```
contextPercent = 100 - ((promptCount * avgTokensPerPrompt) / maxContext * 100)
```

Defaults:
- `avgTokensPerPrompt = 1500`
- `maxContext = 200000`

| prompt_count | Tokens Usados | % Restante | Bracket |
|-------------|---------------|------------|---------|
| 0 | 0 | 100.0% | FRESH |
| 10 | 15,000 | 92.5% | FRESH |
| 53 | 79,500 | 60.3% | FRESH |
| 54 | 81,000 | 59.5% | MODERATE |
| 80 | 120,000 | 40.0% | MODERATE |
| 81 | 121,500 | 39.3% | DEPLETED |
| 100 | 150,000 | 25.0% | DEPLETED |
| 101 | 151,500 | 24.3% | CRITICAL |
| 133 | 199,500 | 0.3% | CRITICAL |
| 134+ | 201,000+ | 0.0% | CRITICAL |

### 3.2 Tabela de Brackets

| Bracket | % Contexto Restante | Token Budget para Injecao | Layers Ativas | Memory Hints | Handoff Warning |
|---------|--------------------|--------------------------|--------------|--------------|--------------  |
| **FRESH** | 60-100% | **800 tokens** | L0, L1, L2, L7 | Nao | Nao |
| **MODERATE** | 40-60% | **1500 tokens** | L0, L1, L2, L3, L4, L5, L6, L7 | Nao | Nao |
| **DEPLETED** | 25-40% | **2000 tokens** | L0, L1, L2, L3, L4, L5, L6, L7 | **Sim** | Nao |
| **CRITICAL** | 0-25% | **2500 tokens** | L0, L1, L2, L3, L4, L5, L6, L7 | **Sim** | **Sim** |

### 3.3 Comportamento por Bracket

**FRESH (60-100%)**: Injecao enxuta. Apenas 4 layers ativas (L0 Constitution, L1 Global, L2 Agent, L7 Star-Command). Budget de 800 tokens. Filosofia: o modelo tem historico fresco, nao precisa de reforco.

**MODERATE (40-60%)**: Todas as 8 layers ativas. Budget de 1500 tokens. Injecao padrao completa. Sem memory hints.

**DEPLETED (25-40%)**: Todas as 8 layers ativas + memory hints habilitados. Budget de 2000 tokens. O MemoryBridge consulta ate 200 tokens de memoria (Layer 2 chunks).

**CRITICAL (0-25%)**: Todas as 8 layers + memory hints + handoff warning. Budget de 2500 tokens. MemoryBridge consulta ate 1000 tokens (Layer 3 full content). Injeta: `[HANDOFF WARNING] Context is nearly exhausted. Consider starting a new session to preserve quality.`

### 3.4 Logica de Layers Inativas por Bracket

Em FRESH, as layers L3 (Workflow), L4 (Task), L5 (Squad) e L6 (Keyword) sao **silenciosamente ignoradas** — mesmo que haja workflow/task ativo na sessao. O engine registra `skipLayer(name, 'Not active in FRESH')` nas metricas.

---

## 4. Reconstrucao do XML Visivel pelo Modelo (Exemplo: @dev ativo)

Cenario: usuario com `@dev` ativo, workflow `story-dev` na fase `in_development`, task `SYN-10`, bracket MODERATE, DEVMODE=true.

```xml
<synapse-rules>

[CONTEXT BRACKET]
CONTEXT BRACKET: [MODERATE] (55.0% remaining)
[MODERATE] CONTEXT RULES:
  1. Use ES2022 syntax with CommonJS modules (require/module.exports)
  2. 2-space indentation, single quotes, semicolons required
  3. Files use kebab-case naming, components use PascalCase
  4. Always use absolute imports with @/ alias
  5. No any type - use appropriate types or unknown
  6. All code must pass npm run lint, npm run typecheck, and npm test
  7. Zero external dependencies unless explicitly approved

[CONSTITUTION] (NON-NEGOTIABLE)
  Article I: CLI First - Toda funcionalidade nova DEVE funcionar 100% via CLI
  Article II: Agent Authority - Apenas @devops pode executar git push
  Article III: Story-Driven Development - Nenhum codigo sem story associada
  Article IV: No Invention - Todo statement em spec rastreia para requisitos
  Article V: Quality First - lint/typecheck/test/build passam sem erros
  Article VI: Absolute Imports - Sempre usar imports absolutos com alias @/

[ACTIVE AGENT: @dev]
  DOMAIN: agent-dev
  RULES:
    0. ALLOWED: git add, git commit, git status, git diff, git log
    1. BLOCKED: git push - delegate to @devops
    2. BLOCKED: gh pr create, gh pr merge - delegate to @devops
    3. Follow develop-story order: Read task, implement, test, validate
    4. Run CodeRabbit self-healing before marking story complete
    5. Zero external dependencies unless explicitly approved

[ACTIVE WORKFLOW: story-dev]
  PHASE: in_development
  RULES:
    0. Follow task order: implement, test, validate, checkbox, repeat
    1. Update File List in story for every created/modified/deleted file
    2. Run CodeRabbit self-healing before completion (max 2 iterations)

[TASK CONTEXT]
  Active Task: SYN-10
  Story: SYN-10 - Pro Memory Bridge
  Executor: dev

[KEYWORD MATCHES]
  (regras de domains cujas keywords casaram com o prompt)

[STAR-COMMANDS]
============================================================
[*help] COMMAND:
  0. Show available commands for current agent
  1. List workflows and tasks
============================================================

[DEVMODE STATUS]
---
SYNAPSE DEVMODE

Bracket: [MODERATE] (55.0% remaining)

Layers Loaded:
  [L0] CONSTITUTION: 6 rules (2ms)
  [L1] GLOBAL: 7 rules (3ms)
  [L2] AGENT: 5 rules (4ms)
  [L3] WORKFLOW: 3 rules (3ms)
  [L4] TASK: 3 rules (1ms)
  [L6] KEYWORD: 2 rules (5ms)
  [L7] STAR-COMMAND: 2 rules (1ms)

Layers Skipped:
  [SQUAD] No squads/ directory found

Session:
  UUID: abc-123-def-456
  Agent: @dev
  Prompts: 15 | Last bracket: MODERATE

Pipeline Metrics:
  Total: 19ms | Layers: 7/8 | Rules: 28
---

[LOADED DOMAINS SUMMARY]
  LOADED DOMAINS:
    [CONSTITUTION] active layer (6 rules)
    [GLOBAL] active layer (7 rules)
    [AGENT-DEV] active layer (5 rules)
    [WORKFLOW-STORY-DEV] active layer (3 rules)
    [TASK] active layer (3 rules)
    [KEYWORD] keyword match (2 rules)
    [STAR-COMMAND] active layer (2 rules)

</synapse-rules>
```

### 4.1 Ordem das Secoes no XML (SECTION_ORDER)

O formatter segue esta ordem fixa (definida em `SECTION_ORDER`):

1. `CONTEXT_BRACKET` — sempre primeiro
2. `CONSTITUTION` — regras inviolaveis
3. `AGENT` — contexto do agente ativo
4. `WORKFLOW` — workflow e fase corrente
5. `TASK` — task ativa
6. `SQUAD` — regras de squads
7. `KEYWORD` — domains ativados por keyword
8. `MEMORY_HINTS` — hints de memoria (DEPLETED/CRITICAL)
9. `STAR_COMMANDS` — comandos *explicitamente invocados
10. `DEVMODE` — debug (condicional, so se devmode=true)
11. `SUMMARY` — resumo de domains carregados (sempre ultimo)

### 4.2 Mapeamento Layer -> Secao (LAYER_TO_SECTION)

```javascript
{
  constitution: 'CONSTITUTION',
  global: 'CONTEXT_BRACKET',    // L1 global vai para a secao de bracket
  agent: 'AGENT',
  workflow: 'WORKFLOW',
  task: 'TASK',
  squad: 'SQUAD',
  keyword: 'KEYWORD',
  memory: 'MEMORY_HINTS',
  'star-command': 'STAR_COMMANDS',
}
```

Nota importante: L1 (Global) **nao** tem secao propria — suas regras sao mescladas na secao `CONTEXT_BRACKET`. O formatter acumula resultados globais em `globalResults[]` e os renderiza dentro do header de bracket.

---

## 5. Mecanismo de Truncamento (Token Budget Enforcement)

O formatter aplica `enforceTokenBudget()` apos montar todas as secoes. A logica:

1. Calcula tokens totais via `estimateTokens(text)` — heuristica: `Math.ceil(text.length / 4)`
2. Se total <= budget, retorna tudo
3. Se excede, remove secoes na ordem de **truncamento** (do menos ao mais importante):

```
SUMMARY -> KEYWORD -> MEMORY_HINTS -> SQUAD -> STAR_COMMANDS -> DEVMODE -> TASK -> WORKFLOW
```

**Secoes PROTEGIDAS (nunca removidas):**
- `CONTEXT_BRACKET`
- `CONSTITUTION`
- `AGENT`

Isso significa que mesmo com budget apertado, o modelo sempre recebe a constituicao, o bracket de contexto, e as regras do agente ativo.

---

## 6. Impacto Total em Tokens: CLAUDE.md + Rules + Synapse

### 6.1 CLAUDE.md (Injetado pelo Claude Code como system-reminder)

O arquivo `.claude/CLAUDE.md` do projeto tem ~3800 caracteres. Estimativa: **~950 tokens**.

Conteudo: framework understanding, agent system, methodology, AIOS structure, workflow execution, best practices, git integration, debugging, common commands.

### 6.2 Rule Files (.claude/rules/*.md — Injetados Automaticamente pelo Claude Code)

Cada rule file e injetado como `<system-reminder>` pelo Claude Code **antes** do Synapse Engine processar. Contagem por arquivo:

| Rule File | Caracteres (~) | Tokens (~) | Corresponde a Layer |
|-----------|---------------|------------|---------------------|
| `constitution.md` | ~1100 | ~275 | L0 |
| `context-brackets.md` | ~700 | ~175 | L1 |
| `global-coding-standards.md` | ~1600 | ~400 | L1 |
| `agent-context-loading.md` | ~1800 | ~450 | L2 |
| `agent-dev-authority.md` | ~900 | ~225 | L2 (agente dev) |
| `workflow-story-dev.md` | ~800 | ~200 | L3 |
| `workflow-arch-review.md` | ~600 | ~150 | L3 |
| `workflow-epic-create.md` | ~600 | ~150 | L3 |
| `keyword-deploy.md` | ~350 | ~90 | L6 |
| `keyword-migration.md` | ~350 | ~90 | L6 |
| `keyword-supabase.md` | ~350 | ~90 | L6 |
| `session-management.md` | ~700 | ~175 | Session |
| `git-conventions.md` | ~600 | ~150 | General |
| `test-conventions.md` | ~600 | ~150 | General |
| `debug-config.md` | ~500 | ~125 | General |
| `custom-rules.md` | ~200 | ~50 | General |
| `mcp-usage.md` | ~4500 | ~1125 | General |
| Authority files (13x) | ~900 cada | ~225 cada | L2 (por agente) |

**Subtotal Rules (sem authority)**: ~11,350 chars = **~2,840 tokens**
**Subtotal Authority files (13 agentes)**: ~11,700 chars = **~2,925 tokens**

### 6.3 Synapse Rules (Injecao Dinamica via <synapse-rules>)

Depende do bracket e da situacao:

| Cenario | Bracket | Tokens Estimados |
|---------|---------|-----------------|
| Sessao nova, sem agente | FRESH | ~200-300 (L0+L1 apenas) |
| @dev ativo, sem workflow | FRESH | ~400-600 (L0+L1+L2) |
| @dev + story-dev + task | MODERATE | ~800-1200 (L0-L7) |
| Sessao longa com keywords | DEPLETED | ~1200-1800 (todos + memory) |
| Sessao critica + DEVMODE | CRITICAL | ~1500-2500 (tudo + debug) |

### 6.4 Custo Total Agregado

```
CLAUDE.md:                    ~950 tokens
Rules (.claude/rules/):       ~5,765 tokens (incluindo authority files)
Synapse <synapse-rules>:      ~800-2,500 tokens (dependendo do bracket)
                              ─────────────────
TOTAL:                        ~7,515 - 9,215 tokens por prompt

Em porcentagem do contexto de 200K:
  Minimo (FRESH):   ~3.4% do contexto
  Maximo (CRITICAL): ~4.6% do contexto
```

**NOTA CRITICA**: Os rule files `.claude/rules/*.md` sao injetados pelo Claude Code **independentemente** do Synapse Engine. Isso significa que ha **duplicacao parcial** entre:
- `constitution.md` (rule file) e L0 Constitution (synapse layer)
- `context-brackets.md` (rule file) e L1 Global (synapse layer)
- `agent-dev-authority.md` (rule file) e L2 Agent (synapse layer)
- `workflow-story-dev.md` (rule file) e L3 Workflow (synapse layer)
- `keyword-deploy.md` (rule file) e L6 Keyword (synapse layer)

A duplicacao e **intencional**: os rule files do Claude Code atuam como **fallback estatico** quando o Synapse Engine nao esta ativo (ex: novo projeto, hook nao instalado). O Synapse Engine fornece a versao **dinamica e bracket-aware** das mesmas regras.

---

## 7. Detalhamento dos Modulos Auxiliares

### 7.1 Context Builder (`context/context-builder.js`)

Funcao unica `buildLayerContext(params)` que normaliza o payload passado para cada layer:

```javascript
{
  prompt: string,           // texto do usuario
  session: object,          // estado da sessao (schema v2.0)
  config: {
    ...configOriginal,
    synapsePath: string,    // caminho absoluto para .synapse/
    manifest: object,       // manifest parseado
  },
  previousLayers: array,    // resultados das layers anteriores
}
```

Garante que todas as layers recebem o mesmo contrato, evitando drift entre callers.

### 7.2 Domain Loader (`domain/domain-loader.js`)

**parseManifest(path)**: Le arquivo `.synapse/manifest` no formato KEY=VALUE (compativel com CARL). Extrai:
- `DEVMODE=true/false`
- `GLOBAL_EXCLUDE=keyword1,keyword2`
- `{DOMAIN}_STATE=active|inactive`
- `{DOMAIN}_ALWAYS_ON=true`
- `{DOMAIN}_NON_NEGOTIABLE=true`
- `{DOMAIN}_AGENT_TRIGGER=agent_id`
- `{DOMAIN}_WORKFLOW_TRIGGER=workflow_id`
- `{DOMAIN}_RECALL=keyword1,keyword2`
- `{DOMAIN}_EXCLUDE=skip,ignore`

Sufixos reconhecidos (em ordem de precedencia, mais longo primeiro):
`_WORKFLOW_TRIGGER`, `_AGENT_TRIGGER`, `_NON_NEGOTIABLE`, `_ALWAYS_ON`, `_EXCLUDE`, `_RECALL`, `_STATE`

**loadDomainFile(path)**: Le arquivo de dominio. Suporta dois formatos:
1. KEY=VALUE: `DOMAIN_RULE_N=texto` (extrai valor)
2. Plain text: cada linha nao-vazia e nao-comentario e uma regra

**matchKeywords(prompt, keywords)**: Regex case-insensitive para cada keyword contra o prompt.
**isExcluded(prompt, globalExcludes, domainExcludes)**: Mesma logica, mas para exclusao.

### 7.3 Layer Processor Base (`layers/layer-processor.js`)

Classe abstrata com:
- `constructor({ name, layer, timeout })` — nao pode ser instanciada diretamente
- `process(context)` — abstrato, deve ser sobrescrito
- `_safeProcess(context)` — wrapper publico com try/catch e monitoramento de timeout (warn se excede, mas nao aborta)

### 7.4 Memory Bridge (`memory/memory-bridge.js`)

Consumer do Memory Intelligence System (MIS) com feature gate:
- **Lazy-loaded**: so tenta carregar `pro/license/feature-gate` e `pro/memory/synapse-memory-provider` em runtime
- **Bracket-aware**: FRESH=skip, MODERATE=50tok, DEPLETED=200tok, CRITICAL=1000tok
- **Timeout**: 15ms hard limit
- **Graceful**: retorna `[]` em qualquer falha (catch-all com warn)

### 7.5 Session Manager (`session/session-manager.js`)

CRUD de sessoes em `.synapse/sessions/{uuid}.json` com schema v2.0:

```javascript
{
  uuid: string,
  schema_version: '2.0',
  started: ISO8601,
  last_activity: ISO8601,
  cwd: string,
  label: string,
  title: string | null,
  prompt_count: number,
  active_agent: { id, activated_at, activation_quality },
  active_workflow: null | { id, current_phase },
  active_squad: null | { name },
  active_task: null | { id, story, executor_type },
  context: { last_bracket, last_tokens_used, last_context_percent },
  overrides: {},
  history: { star_commands_used, domains_loaded_last, agents_activated },
}
```

Funcoes:
- `createSession(id, cwd)` — cria com defaults
- `loadSession(id, dir)` — carrega JSON, valida schema_version
- `updateSession(id, dir, updates)` — merge parcial, incrementa prompt_count
- `deleteSession(id, dir)` — remove arquivo
- `cleanStaleSessions(dir, maxAgeHours=24)` — limpa inativos >24h
- `generateTitle(prompt)` — gera titulo a partir do primeiro prompt significativo (max 50 chars, ignora *commands)
- `ensureGitignore(synapsePath)` — cria `.synapse/.gitignore` com `sessions/` e `cache/`

### 7.6 Formatter (`output/formatter.js`)

Funcoes de formatacao por secao:
- `formatContextBracket()` — header com bracket name + % + regras globais numeradas
- `formatConstitution()` — `[CONSTITUTION] (NON-NEGOTIABLE)` + regras indentadas
- `formatAgent()` — `[ACTIVE AGENT: @{id}]` + DOMAIN + AUTHORITY BOUNDARIES + RULES numeradas
- `formatWorkflow()` — `[ACTIVE WORKFLOW: {id}]` + PHASE + RULES numeradas
- `formatTask()` — `[TASK CONTEXT]` + Active Task + Story
- `formatSquad()` — `[SQUAD: {name}]` + regras indentadas
- `formatKeyword()` — `[KEYWORD MATCHES]` + detalhes de match + regras
- `formatStarCommands()` — `[STAR-COMMANDS]` + separadores `====` + `[*cmd] COMMAND:` + regras numeradas
- `formatMemoryHints()` — `[MEMORY HINTS]` + `[source] (relevance: N%) content`
- `formatDevmode()` — `[DEVMODE STATUS]` + bracket + layers loaded/skipped + session + pipeline metrics + loaded domains
- `formatSummary()` — `[LOADED DOMAINS SUMMARY]` + lista de domains com source e rule count

Funcao principal `formatSynapseRules()`:
1. Categoriza resultados: usa `LAYER_TO_SECTION` map + fallback por `metadata.layer` number
2. Monta secoes na ordem `SECTION_ORDER`
3. Adiciona handoff warning se CRITICAL
4. Adiciona DEVMODE se habilitado
5. Adiciona SUMMARY no final
6. Aplica `enforceTokenBudget()` para caber no orcamento
7. Envolve em `<synapse-rules>\n\n{body}\n\n</synapse-rules>`

---

## 8. Metricas do Pipeline (PipelineMetrics)

A classe `PipelineMetrics` coleta:
- Tempo total do pipeline (hrtime bigint -> ms)
- Por layer: start/end time, duration, status (ok/skipped/error), rules count, error message
- Summary: `{ total_ms, layers_loaded, layers_skipped, layers_errored, total_rules, per_layer }`

Persistencia: `_persistHookMetrics()` grava em `.synapse/metrics/hook-metrics.json` de forma fire-and-forget (nunca bloqueia o pipeline).

Inclui `hookBootMs` — tempo total desde o boot do hook ate o fim do pipeline, passado via `config._hookBootTime`.

---

## 9. Timeout e Protecao

| Componente | Timeout | Comportamento em Estouro |
|------------|---------|-------------------------|
| Pipeline total | **100ms** (`PIPELINE_TIMEOUT_MS`) | Layers restantes registradas como skipped |
| L0 Constitution | 5ms | `_safeProcess` emite warn, nao aborta |
| L1 Global | 10ms | warn |
| L2 Agent | 15ms | warn |
| L3 Workflow | 15ms | warn |
| L4 Task | 20ms | warn |
| L5 Squad | 20ms | warn |
| L6 Keyword | 15ms | warn |
| L7 Star-Command | 5ms | warn |
| Memory Bridge | **15ms** | Retorna [] |

**Nota**: O timeout por layer em `_safeProcess()` e apenas **monitoramento** (emite console.warn). Nao aborta a execucao. O unico timeout **hard** e o do pipeline total (100ms).

---

## 10. Cache e Performance

- **L5 Squad**: Cache de manifests em `.synapse/cache/squad-manifests.json` com TTL de 60 segundos. Evita scan do filesystem a cada prompt.
- **Memory Bridge**: Session-level caching no provider (metodo `clearCache()`).
- **Layer loading**: Lazy no construtor do SynapseEngine — `loadLayerModule()` com graceful degradation se modulo nao existe.
- **Metricas**: Persistidas fire-and-forget para nunca bloquear o pipeline.
- **Token estimation**: Heuristica simples `length / 4` — rapida, sem dependencias externas.
