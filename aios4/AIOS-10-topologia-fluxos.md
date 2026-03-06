# Topologia Completa e Fluxos do AIOS-Core v4

## Topologia do Sistema

```
+==================================================================+
|                        AIOS-CORE v4.31.1                         |
+==================================================================+
|                                                                  |
|  CAMADA 1: HOOKS (JavaScript - Runtime)                          |
|  +---------------------------------------------------------+    |
|  | synapse-engine.cjs  | precompact-session-digest.cjs     |    |
|  |     91 linhas       |         46 linhas                 |    |
|  | Hook: UserPrompt    | Hook: PreCompact                  |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 2: SYNAPSE ENGINE (JavaScript - Core Intelligence)       |
|  +---------------------------------------------------------+    |
|  | engine.js (381 ln)  | context-tracker.js (191 ln)       |    |
|  | domain-loader (323) | formatter.js (562 ln)             |    |
|  | session-mgr (404)   | memory-bridge.js (247 ln)        |    |
|  | 8 Layer Processors: L0-Constitution -> L7-StarCommand    |    |
|  | Total: ~2.500 linhas JavaScript                         |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 3: RULES (Markdown - Estatico)                           |
|  +---------------------------------------------------------+    |
|  | .claude/rules/ (30 arquivos)                             |    |
|  | - 13 agent authority rules                               |    |
|  | - 7 core framework rules                                 |    |
|  | - 6 keyword/workflow rules                               |    |
|  | - 4 outros                                               |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 4: AGENTS (Markdown/YAML - Prompt Engineering)           |
|  +---------------------------------------------------------+    |
|  | 12 agentes em .aios-core/development/agents/             |    |
|  | Cada um: agent.md + agent-context.md + MEMORY.md         |    |
|  | Total: ~36 arquivos, ~180K chars, ~45K tokens            |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 5: EXECUTION ENGINE (JavaScript - Automacao)             |
|  +---------------------------------------------------------+    |
|  | build-orchestrator (1055) | autonomous-build-loop (1067) |    |
|  | build-state-mgr (600+)   | context-injector (537)       |    |
|  | subagent-dispatcher (847) | recovery scripts (700+)      |    |
|  | Total: ~4.800 linhas JavaScript                          |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 6: ORCHESTRATION (JavaScript - Multi-Agent)              |
|  +---------------------------------------------------------+    |
|  | 35 arquivos, ~500KB JavaScript                           |    |
|  | MasterOrchestrator | WorkflowOrchestrator               |    |
|  | RecoveryHandler    | GateEvaluator                      |    |
|  | Projeto Bob (14 componentes)                             |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 7: TASKS & TEMPLATES (Markdown - Workflows)              |
|  +---------------------------------------------------------+    |
|  | 197 task files | 30+ template files | 16 checklists     |    |
|  | Cobrem: development, QA, database, design, squad, MCP    |    |
|  +---------------------------------------------------------+    |
|                              |                                   |
|  CAMADA 8: CONSTITUTION & GOVERNANCE (Markdown)                  |
|  +---------------------------------------------------------+    |
|  | constitution.md (6 artigos)                              |    |
|  | core-config.yaml (framework config)                      |    |
|  | version.json (metadata)                                  |    |
|  +---------------------------------------------------------+    |
|                                                                  |
+==================================================================+
```

---

## Fluxo 1: Prompt Simples do Usuario

```
Usuario: "Fix the login bug"
    |
    v
[synapse-engine.cjs] intercepta prompt
    |
    v
[engine.js] calcula bracket (FRESH, 85%)
    |
    v
Layers ativos: L0 (constitution), L1 (global), L2 (agent), L7 (star-cmd)
    |
    v
[formatter.js] monta <synapse-rules> (~800 tokens)
    |
    v
Claude Code recebe: prompt original + <synapse-rules> XML
    |
    v
Claude processa com contexto injetado
```

---

## Fluxo 2: Ativacao de Agente

```
Usuario: "@dev" (ou usa command do Claude Code)
    |
    v
Claude Code carrega .aios-core/development/agents/dev/dev.md
    |
    v
Dex apresenta greeting, HALT, aguarda input
    |
    v
Proximo prompt do usuario:
[synapse-engine] detecta session.active_agent = "dev"
    |
    v
L2 (Agent layer) carrega regras do dominio dev
    |
    v
Contexto enriquecido com rules do agente
```

---

## Fluxo 3: Build Autonomo Completo

```
Usuario: "@dev *build STORY-42"
    |
    v
[STEP 1] Dev agent processa *build command
    |
    v
[STEP 2] BuildOrchestrator.build("STORY-42")
    |
    +-- [INIT] Le story file, valida existencia
    |     Le gotchas relevantes
    |
    +-- [WORKTREE] git worktree add .worktrees/STORY-42
    |     Isolamento: branch auto-claude/STORY-42
    |
    +-- [PLAN] Carrega plan/STORY-42-implementation.yaml
    |     Alternativa: gera plano dos ACs via regex
    |
    +-- [EXECUTE] AutonomousBuildLoop.run()
    |     |
    |     +-- subtask 1: "Create login form component"
    |     |     |-- ContextInjector enriquece prompt
    |     |     |-- SubagentDispatcher -> @dev (Claude)
    |     |     |-- echo 'prompt' | claude --print --dangerously-skip-permissions
    |     |     |-- Valida: sem error patterns
    |     |     |-- BuildStateManager.saveCheckpoint()
    |     |     +-- OK -> proximo subtask
    |     |
    |     +-- subtask 2: "Add form validation"
    |     |     |-- Mesma pipeline
    |     |     |-- FALHA: erro de teste
    |     |     |-- Retry #1: novo prompt com erro anterior
    |     |     |-- FALHA: mesmo erro
    |     |     |-- Retry #2: approach diferente
    |     |     |-- OK -> checkpoint
    |     |
    |     +-- subtask N: ...
    |
    +-- [QA] npm run lint && npm test && npm run typecheck
    |     Se FAIL: volta para EXECUTE com fix prompts
    |
    +-- [MERGE] git checkout main && git merge auto-claude/STORY-42
    |
    +-- [CLEANUP] git worktree remove .worktrees/STORY-42
    |
    +-- [REPORT] Gera plan/build-report-STORY-42.md

    v
Report: "Build STORY-42 completed. 8 subtasks, 2 retries, 45 min total."
```

---

## Fluxo 4: Modo Bob (Usuario Nao-Tecnico)

```
Usuario: "Quero um app de delivery"
    |
    v
[BobOrchestrator] detecta request tipo greenfield
    |
    v
[GreenfieldHandler] inicia workflow de projeto novo
    |
    v
[TerminalSpawner] spawna @pm em terminal separado
    |-- @pm cria PRD (Product Requirements Document)
    |-- PRD completo -> sinal para Bob
    |
    v
[TerminalSpawner] spawna @architect
    |-- @architect define arquitetura e tech stack
    |-- Architecture docs completos -> sinal
    |
    v
[TerminalSpawner] spawna @sm + @po em paralelo
    |-- @sm cria stories do PRD
    |-- @po valida stories (10-point checklist)
    |-- Stories validadas -> sinal
    |
    v
[TerminalSpawner] spawna @dev em worktree isolada
    |-- @dev *build-autonomous (loop autonomo)
    |-- Build completo -> sinal
    |
    v
[TerminalSpawner] spawna @qa
    |-- @qa review-build (10 fases)
    |-- Se FAIL -> @dev fix -> @qa retry
    |-- PASS -> sinal
    |
    v
[TerminalSpawner] spawna @devops
    |-- @devops pre-push quality gate
    |-- @devops push + create PR
    |
    v
[BobStatusWriter] -> "Seu app esta pronto! PR criada: #123"
```

---

## Fluxo 5: Recovery e Stuck Detection

```
Subtask "Implement payment flow" em execucao
    |
    v
Tentativa 1: FALHA (import nao encontrado)
    |-- recovery-tracker registra attempt #1
    |
    v
Tentativa 2: FALHA (mesmo erro)
    |-- recovery-tracker registra attempt #2
    |-- stuck-detector: "WARNING: 2 consecutive failures"
    |
    v
Tentativa 3: FALHA (erro persistente)
    |-- recovery-tracker registra attempt #3
    |-- stuck-detector: "STUCK DETECTED"
    |-- approach-manager documenta abordagem atual
    |-- rollback-manager reverte para ultimo checkpoint
    |
    v
HALT: "Build paused. Subtask 'Implement payment flow' stuck after 3 attempts.
       Last error: Cannot find module 'stripe'.
       Action required: Install stripe dependency and retry."
```

---

## Fluxo 6: Context Bracket Progression

```
Sessao nova (prompt #1):
  Bracket: FRESH (100%)
  Layers: L0, L1, L2, L7 (4 layers, ~800 tokens)

Prompt #15:
  Bracket: FRESH (89%)
  Layers: L0, L1, L2, L7 (4 layers, ~800 tokens)

Prompt #55:
  Bracket: MODERATE (59%)
  Layers: TODOS 8 layers (~1.500 tokens)
  [L3-Workflow, L4-Task, L5-Squad, L6-Keyword agora ativos]

Prompt #100:
  Bracket: DEPLETED (25%)
  Layers: TODOS 8 + memory hints (~2.000 tokens)
  [Memory bridge ativa: 200 tokens de chunks]

Prompt #120:
  Bracket: CRITICAL (10%)
  Layers: TODOS 8 + memory + handoff warning (~2.500 tokens)
  [Warning: "Context window critically low. Consider compacting."]
```

---

## Mapa de Delegacao entre Agentes

```
                    +-------------------+
                    |  aios-master      |
                    |  (Orion)          |
                    | Framework Gov.    |
                    +--------+----------+
                             |
              +--------------+--------------+
              |              |              |
    +---------v---+  +-------v-----+  +----v--------+
    |  pm         |  |  architect  |  |  analyst    |
    |  (Morgan)   |  |  (Aria)     |  |  (Atlas)    |
    | PRD & Epic  |  | Tech Design |  | Research    |
    +------+------+  +------+------+  +-------------+
           |                |
    +------v------+  +------v-----------+
    |  sm         |  |  data-engineer   |
    |  (River)    |  |  (Dara)          |
    | Story Draft |  | Schema & DB      |
    +------+------+  +------------------+
           |
    +------v------+
    |  po         |
    |  (Pax)      |
    | Validate    |
    +------+------+
           |
    +------v------+
    |  dev        |
    |  (Dex)      |
    | Implement   |
    +------+------+
           |
    +------v------+
    |  qa         |
    |  (Quinn)    |
    | Test & Gate |
    +------+------+
           |
    +------v------+
    |  devops     |
    |  (Gage)     |
    | Push & PR   |
    +-------------+
```

---

## Contagem Total de Tokens do Framework

| Camada | Tokens Estimados | Quando Carrega |
|--------|-----------------|---------------|
| Synapse rules (por prompt) | 800 - 2.500 | SEMPRE (hook) |
| CLAUDE.md | ~1.700 | SEMPRE (Claude Code) |
| Rules ativos (glob match) | ~500 - 2.000 | Quando glob match |
| Agent definition | 2.750 - 5.817 | Quando ativado |
| Agent authority rule | 120 - 200 | Quando ativado (glob) |
| Tasks (sob demanda) | 200 - 800 cada | Quando executado |
| **Overhead fixo** | **~2.500 - 4.200** | **Sempre** |
| **Overhead com agente** | **~5.500 - 10.000** | **Com agente ativo** |
| **Overhead total tipico** | **~8.000 - 14.000** | **Uso normal** |

Em um context window de 200K tokens:
- Overhead fixo: **1.25% - 2.1%**
- Com agente ativo: **2.75% - 5%**
- Pico (agente + tasks + context): **4% - 7%**
