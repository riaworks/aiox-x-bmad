# Execution Engine (ADE) — Analise Profunda do Codigo-Fonte

## O que e

O ADE (Autonomous Development Engine) e o sistema que permite ao AIOS executar stories AUTONOMAMENTE — sem intervencao humana apos o comando inicial. Composto por 6 arquivos JS que totalizam ~4.000 linhas de codigo real.

**Equivalente BMAD:** NAO EXISTE. O BMAD nao tem pipeline de build autonomo. O dev agent Amelia executa continuamente mas nao tem retry, checkpoint, rollback, ou worktree isolation.

---

## Arquitetura

```
*build {story-id}
        |
        v
[BuildOrchestrator] — 8 fases sequenciais
  |
  +-- INIT: Verifica story, carrega gotchas
  +-- WORKTREE: Cria worktree isolada (ou reutiliza)
  +-- PLAN: Carrega YAML plan ou gera do story
  +-- EXECUTE: >>> [AutonomousBuildLoop] <<<
  |     |
  |     +-- Para cada subtask:
  |     |     |
  |     |     v
  |     |   executeSubtaskWithClaude()
  |     |     |-- Monta prompt com contexto
  |     |     |-- Spawna: echo 'prompt' | claude --print --dangerously-skip-permissions
  |     |     |-- Valida resultado
  |     |     |-- Se falhou: retry (max 10 iteracoes, 30min timeout)
  |     |     |-- Se stuck: HALT
  |     |     +-- Checkpoint apos sucesso
  |     |
  |     +-- [BuildStateManager] persiste estado em JSON
  |
  +-- QA: npm run lint + npm test + npm run typecheck
  +-- MERGE: Merge worktree branch -> main
  +-- CLEANUP: Remove worktree
  +-- REPORT: Gera markdown com metricas
```

---

## Arquivos e Codigo Real

### 1. build-orchestrator.js (1.055 linhas) — Pipeline Master

**Status:** CODIGO REAL, FUNCIONAL

**Classe:** `BuildOrchestrator extends EventEmitter`

**8 Fases:**

| Fase | O que faz | Real? |
|------|-----------|-------|
| INIT | Verifica se story existe, carrega gotchas | REAL |
| WORKTREE | Cria git worktree isolada via `WorktreeManager` | REAL |
| PLAN | Carrega `implementation.yaml` ou gera plano de ACs via regex | SEMI-REAL (geracao simplista) |
| EXECUTE | Cria `AutonomousBuildLoop` com executor real | REAL |
| QA | Roda `npm run lint`, `npm test`, `npm run typecheck` | REAL |
| MERGE | Merge worktree branch para main | REAL |
| CLEANUP | Remove worktree | REAL |
| REPORT | Gera markdown report com metricas | REAL |

**Metodo critico — `executeSubtaskWithClaude()`:**
```javascript
// Monta prompt com:
// - Story context (AC, files)
// - Gotchas relevantes
// - Subtask description
// - Instructions: "implement, write tests, verify"
//
// Spawna processo:
// echo 'prompt' | claude --print --dangerously-skip-permissions
//
// Valida output para failure patterns
```

**Flags CLI:** `--dry-run`, `--no-merge`, `--keep-worktree`, `--verbose`

### 2. autonomous-build-loop.js (1.067 linhas) — Loop Principal

**Status:** CODIGO REAL com 1 stub

**Classe:** `AutonomousBuildLoop extends EventEmitter`

**Metodos-chave:**
- `run(storyId)` — Init state -> load plan -> execute loop -> finalize
- `executeLoop(plan, state)` — Itera fases/subtasks, verifica timeout/pause
- `executeSubtaskWithRetry(subtask, phase)` — Retry loop (max 10 iteracoes)
- `executeSubtask(subtask, iteration)` — **Ponto de injecao**: se `config.executor` existe, delega. Senao, simula.
- `runVerification(subtask)` — **REAL**: roda shell commands via `execSync`
- `performSelfCritique()` — **STUB**: emite evento, retorna critique vazio
- `loadPlan(storyId)` — **REAL**: tenta multiplos locais (YAML/JSON)
- `pause()`, `resume()`, `stop()` — **REAL**: controles

**Constraints:**
- Max 10 iteracoes por subtask
- 30 minutos timeout global
- Checkpoint apos cada subtask bem-sucedida

### 3. build-state-manager.js (~600+ linhas) — Persistencia de Estado

**Status:** CODIGO REAL, ROBUSTO

**Classe:** `BuildStateManager`

**Features:**
- Persiste estado em `plan/build-state.json`
- Schema version com validacao
- Checkpoints individuais com IDs unicos (`crypto.randomBytes`)
- Resume de ultimo checkpoint
- Deteccao de builds abandonados (> 1 hora inativo)
- Enum `BuildStatus`: PENDING, IN_PROGRESS, PAUSED, ABANDONED, FAILED, COMPLETED

### 4. context-injector.js (537 linhas) — Enriquecimento de Contexto

**Status:** CODIGO REAL

**Classe:** `ContextInjector`

**Monta 6 secoes de contexto para subagents:**
1. Project context (codebase-map.json, package.json, convencoes)
2. Relevant files (da task + inferidos por regex)
3. Relevant memory (queries ao MemoryQuery)
4. Relevant gotchas (GotchasMemory)
5. Recent decisions (SessionMemory)
6. Base context do chamador

**Token budget management:** Truncacao inteligente por secao (mantém task, corta extras)

### 5. subagent-dispatcher.js (847 linhas) — Roteador Multi-Provider

**Status:** CODIGO REAL

**Classe:** `SubagentDispatcher extends EventEmitter`

**Roteamento de agentes por tipo de task:**
- database -> @data-engineer
- api/frontend -> @dev
- test -> @qa
- deploy -> @devops
- architecture -> @architect
- docs -> @pm
- analysis -> @analyst

**Roteamento de providers por agente:**
- @architect/@analyst -> Claude (raciocinio profundo)
- @qa/@pm -> Gemini (processamento rapido)
- @dev -> Auto (melhor disponivel)

**Modos de execucao paralela:**
- `race` — Primeiro resultado ganha
- `consensus` — Ambos devem concordar
- `best-of` — Seleciona melhor resultado
- `fallback` — Tenta Claude, falha -> Gemini

**Metodo de execucao real:**
```javascript
executeClaude(prompt) {
  // echo 'prompt' | claude --print --dangerously-skip-permissions
  return spawn('echo', [prompt], { pipe: ['claude', '--print', '--dangerously-skip-permissions'] })
}
```

---

## Classificacao: Real vs Prompt Engineering vs Aspiracional

| Componente | Classificacao | Evidencia |
|-----------|--------------|-----------|
| BuildOrchestrator (8 fases) | **95% REAL** | Spawna Claude CLI, roda npm, merge git |
| AutonomousBuildLoop (retry) | **90% REAL** | Loop funcional, 1 stub (self-critique) |
| BuildStateManager (checkpoint) | **100% REAL** | JSON persistence, resume, abandonment detection |
| ContextInjector (enrich) | **100% REAL** | Token budget, file inference, memory query |
| SubagentDispatcher (routing) | **85% REAL** | Multi-provider, fallback. Gemini dep pode nao existir |
| Self-Critique | **STUB** | Emite evento mas retorna vazio |
| Plan Generation | **SIMPLISTA** | Regex para `- [ ] AC\d+:` patterns |

**Veredicto geral: ~85% codigo real, funcional.**

---

## Fluxo Completo de um Build Autonomo

```
1. Humano: *build STORY-42
   |
2. BuildOrchestrator.build("STORY-42")
   |
3. [INIT] Le docs/stories/active/STORY-42.md, carrega gotchas
   |
4. [WORKTREE] git worktree add .worktrees/STORY-42 -b auto-claude/STORY-42
   |
5. [PLAN] Le plan/STORY-42-implementation.yaml
   |    Se nao existe: gera do story (regex ACs)
   |
6. [EXECUTE] AutonomousBuildLoop.run()
   |    Para cada subtask (ex: "Implement login form"):
   |      a. ContextInjector enriquece prompt
   |      b. echo 'prompt' | claude --print --dangerously-skip-permissions
   |      c. Valida output
   |      d. Se falhou: retry (max 10x)
   |      e. Se stuck (3 falhas consecutivas): HALT
   |      f. BuildStateManager.saveCheckpoint()
   |
7. [QA] npm run lint && npm test && npm run typecheck
   |    Se falhou: volta para EXECUTE com fixes
   |
8. [MERGE] git merge auto-claude/STORY-42 -> main
   |
9. [CLEANUP] git worktree remove .worktrees/STORY-42
   |
10. [REPORT] Gera plan/build-report-STORY-42.md
```

---

## Recovery System (Epic 5)

**Scripts em `.aios-core/development/scripts/`:**

| Script | Linhas | O que faz |
|--------|--------|-----------|
| `recovery-tracker.js` | ~200 | Registra tentativas em `recovery/attempts.json` |
| `stuck-detector.js` | ~150 | Detecta 3 falhas consecutivas no mesmo subtask |
| `approach-manager.js` | ~180 | Documenta abordagem atual para debugging |
| `rollback-manager.js` | ~200 | Rollback para ultimo estado bom |

**Fluxo de recovery:**
1. Subtask falha -> `recovery-tracker` registra tentativa
2. 2a falha -> `stuck-detector` alerta
3. 3a falha -> `approach-manager` documenta, `rollback-manager` reverte
4. HALT e reporta para humano

---

## O que o BMAD Precisaria para Equivaler

Para ter o mesmo nivel de autonomia que o ADE do AIOS:

1. **Hook de injecao de contexto** (~2.000 linhas JS) — Synapse Engine
2. **Build loop com retry** (~1.000 linhas JS) — AutonomousBuildLoop
3. **State persistence** (~600 linhas JS) — BuildStateManager
4. **CLI executor** (~1.000 linhas JS) — BuildOrchestrator
5. **Context enrichment** (~500 linhas JS) — ContextInjector
6. **Recovery system** (~700 linhas JS) — 4 scripts
7. **Worktree management** (~300 linhas JS) — WorktreeManager

**Total estimado: ~6.100 linhas de JavaScript.**

O BMAD teria que mudar sua filosofia de "facilitation-first" para "automation-first", o que e uma decisao arquitetural fundamental, nao apenas uma questao de codigo.
