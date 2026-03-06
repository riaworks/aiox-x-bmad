# Analise do Autonomous Development Engine (ADE) - AIOS-Core v4

**Data:** 2026-02-26
**Escopo:** Todos os arquivos de `core/execution/`, `core/orchestration/`, tasks de build autonomo e scripts relacionados.

---

## 1. Inventario Completo dos Componentes ADE

### 1.1 Core Execution (`.aios-core/core/execution/`)

| Arquivo | Linhas | Tipo |
|---------|--------|------|
| `autonomous-build-loop.js` | 1067 | JavaScript (Node.js) |
| `build-orchestrator.js` | 1055 | JavaScript (Node.js) |
| `build-state-manager.js` | 1530 | JavaScript (Node.js) |
| `context-injector.js` | 537 | JavaScript (Node.js) |
| `subagent-dispatcher.js` | 847 | JavaScript (Node.js) |

### 1.2 Core Orchestration (`.aios-core/core/orchestration/`)

| Arquivo | Linhas | Tipo |
|---------|--------|------|
| `bob-orchestrator.js` | 1032 | JavaScript (Node.js) |
| `master-orchestrator.js` | 1543 | JavaScript (Node.js) |
| `recovery-handler.js` | 721 | JavaScript (Node.js) |

### 1.3 Tasks de Build Autonomo (`.aios-core/development/tasks/`)

| Arquivo | Tipo |
|---------|------|
| `build-autonomous.md` | Markdown (prompt engineering) |
| `build-resume.md` | Markdown (prompt engineering) |
| `build-status.md` | Markdown (prompt engineering) |
| `build.md` | Markdown (prompt engineering) |
| `yolo-toggle.md` | Markdown (prompt engineering) |

### 1.4 Scripts Auxiliares (`.aios-core/development/scripts/`)

| Arquivo | Linhas | Tipo |
|---------|--------|------|
| `rollback-handler.js` | 531 | JavaScript (Node.js) |
| `workflow-state-manager.js` | 651 | JavaScript (Node.js) |
| `activation-runtime.js` | 68 | JavaScript (Node.js, deprecated) |

---

## 2. Analise Detalhada por Arquivo

### 2.1 `autonomous-build-loop.js` (1067 linhas)

**O que faz:** Classe `AutonomousBuildLoop` que implementa um loop de execucao: carrega spec, cria plano, executa subtasks, verifica e re-tenta. Estende `EventEmitter` para emitir eventos de progresso.

**Codigo funcional ou prompt engineering?** E CODIGO FUNCIONAL REAL. Tem:
- Classe com state management real (`isRunning`, `isPaused`, `stats`)
- Loop `for` iterando sobre fases e subtasks com retry (linhas 293-357, 379-494)
- Timeout global com `Date.now()` (linha 746-751)
- Leitura de planos YAML/JSON do filesystem (linhas 644-673)
- EventEmitter para notificacoes (7 tipos de eventos)
- CLI completa com arg parsing (linhas 885-1050)

**POREM, o metodo critico `executeSubtask()` (linhas 515-556) e um STUB:**
```javascript
// For now, we provide a hook for external execution
if (this.config.executor) {
  return await this.config.executor(subtask, { ... });
}
// Default: simulate execution (for testing)
this.log(`Executing subtask ${subtask.id} (iteration ${iteration})`, 'info');
```
O metodo que REALMENTE faria a execucao de codigo (escrever, testar, corrigir) simplesmente delega para um `executor` externo, ou retorna sucesso automaticamente. O self-critique (linhas 612-634) retorna um objeto vazio. Nao ha logica real de geracao ou analise de codigo.

**Persistencia:** Delega para `BuildStateManager` que grava `build-state.json` no filesystem.

**Deteccao de stuck/erro:** Delega para `RecoveryTracker` (Epic 5) se disponivel. Conta falhas por subtask e para apos `maxIterations`.

**Rollback:** Nao implementa rollback direto. Apenas registra falhas.

**Decisao do proximo step:** Itera linearmente sobre `plan.phases[].subtasks[]`, pula os ja completos.

**Classificacao: ENGENHARIA REAL (estrutura/orquestracao) + ASPIRACIONAL (execucao real de codigo)**

---

### 2.2 `build-orchestrator.js` (1055 linhas)

**O que faz:** Classe `BuildOrchestrator` que orquestra o pipeline completo: init, worktree, plan, execute, QA, merge, cleanup, report. Integra todos os componentes.

**Codigo funcional ou prompt engineering?** E CODIGO FUNCIONAL REAL. Tem:
- Pipeline de 8 fases com event emission e error handling (linhas 152-256)
- Execucao de QA real com `execSync('npm run lint')`, `execSync('npm test')` (linhas 622-676)
- Geracao de reports Markdown no filesystem (linhas 739-818)
- CLI completa (linhas 935-1038)

**A "magica" da execucao (linhas 424-455):**
```javascript
async executeSubtaskWithClaude(subtask, execCtx, buildCtx) {
  const prompt = this.buildSubtaskPrompt(subtask, execCtx, buildCtx);
  const result = await this.runClaudeCLI(prompt, workDir, buildCtx.config);
  const success = this.validateSubtaskResult(result, subtask);
  ...
}
```
Monta um prompt de texto, envia para `claude --print --dangerously-skip-permissions` via `child_process.spawn`, e parseia a saida para verificar se teve sucesso. A "inteligencia" e toda delegada ao Claude CLI externo. O buildOrchestrator apenas:
1. Gera prompt (linhas 460-501) - PROMPT ENGINEERING puro
2. Executa o CLI (linhas 506-559) - shell spawn real
3. Valida resultado por heuristica de texto (linhas 564-595) - busca "error:", "failed" no output

**Persistencia:** Grava `build-report-{story}.md` no filesystem.

**Deteccao de erro:** Heuristica de texto no output do Claude ("error:", "test failed").

**Rollback:** Nao implementa. Confia no worktree isolation do git.

**Classificacao: ENGENHARIA REAL (orquestracao/pipeline) + PROMPT ENGINEERING (execucao via Claude CLI)**

---

### 2.3 `build-state-manager.js` (1530 linhas)

**O que faz:** Classe `BuildStateManager` que gerencia estado de builds autonomos via arquivo JSON. Suporta checkpoints, resume, deteccao de abandono, notificacoes e logging.

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL 100%. Este e um dos arquivos mais solidos:
- CRUD completo de estado em `build-state.json` com validacao de schema (linhas 99-133)
- Checkpoint management com IDs unicos via `crypto.randomBytes` (linhas 339-427)
- Resume de builds com calculo do proximo subtask (linhas 438-505)
- Deteccao de abandono baseada em timestamp (> 1 hora sem atividade) (linhas 633-711)
- Logging de tentativas em arquivo separado com buffer (linhas 920-955)
- CLI completa com 7 comandos (linhas 1296-1511)
- Integracao com StuckDetector para detectar loops (linhas 828-844)
- Formatacao visual com progress bar ASCII (linhas 1155-1236)

**Persistencia:** `plan/build-state.json` e `plan/checkpoints/*.json` no filesystem. Logging em `plan/build-attempts.log`.

**Deteccao de stuck:** Delega para `StuckDetector` (se disponivel) passando array de tentativas.

**Rollback:** Nao implementa rollback de codigo. Apenas cleanup de arquivos de estado.

**Classificacao: ENGENHARIA REAL (100% codigo funcional)**

---

### 2.4 `context-injector.js` (537 linhas)

**O que faz:** Classe `ContextInjector` que monta contexto rico para injecao em prompts de subagentes: projeto, arquivos relevantes, memoria, gotchas, decisoes recentes.

**Codigo funcional ou prompt engineering?** HIBRIDO. O codigo em si e funcional (leitura de filesystem, cache, metricas), mas seu PROPOSITO e gerar texto formatado para o LLM consumir. Funcionalidades:
- Leitura de `codebase-map.json` e `package.json` (linhas 170-199)
- Deteccao de convencoes (TypeScript, ESLint, Prettier) por verificacao de arquivos (linhas 206-237)
- Inferencia de arquivos a partir de descricao via regex (linhas 278-296)
- Token budget management com trim inteligente por secoes (linhas 447-476)
- Cache com TTL de 5 minutos (linhas 128-151)

**Persistencia:** Nenhuma persistencia. Cache em memoria apenas.

**Classificacao: ENGENHARIA REAL (coleta de dados) para PROMPT ENGINEERING (resultado e texto para LLM)**

---

### 2.5 `subagent-dispatcher.js` (847 linhas)

**O que faz:** Classe `SubagentDispatcher` que despacha tarefas para subagentes especializados (@dev, @qa, @architect, etc.) com suporte a multiplos providers (Claude, Gemini).

**Codigo funcional ou prompt engineering?** HIBRIDO:
- Resolucao de agente por tipo de tarefa e descricao (linhas 203-243) - LOGICA REAL
- Resolucao de provider AI com fallback (linhas 251-286) - LOGICA REAL
- Execucao paralela de providers com modos race/consensus/best-of (linhas 496-584) - LOGICA REAL
- Spawn de Claude CLI via `child_process.spawn` (linhas 649-688) - EXECUCAO REAL
- Build de prompt formatado (linhas 593-642) - PROMPT ENGINEERING

A execucao REAL e via `echo 'prompt' | claude --print --dangerously-skip-permissions`. O dispatcher apenas decide QUEM (qual agente), COMO (qual provider), e O QUE dizer (prompt).

**Persistencia:** Log de despachos em memoria (max 100 entradas).

**Classificacao: ENGENHARIA REAL (routing/dispatch) + PROMPT ENGINEERING (prompts montados para LLM)**

---

### 2.6 `bob-orchestrator.js` (1032 linhas)

**O que faz:** Orquestrador principal do agente Bob (PM). Detecta estado do projeto (greenfield, brownfield, existente) e roteia para workflow apropriado. Integra modulos Epic 11 (executor assignment, terminal spawner, workflow executor, surface checker, session state).

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL ROBUSTO:
- Decision tree codificada sem LLM (linhas 697-729): verifica `package.json`, `.git`, `docs/` existem
- State machine de projeto: NO_CONFIG, EXISTING_NO_DOCS, EXISTING_WITH_DOCS, GREENFIELD
- Lock manager para evitar execucoes concorrentes (linha 439)
- Data lifecycle cleanup (linha 464)
- Session state com crash detection (linhas 543-600)
- Resume com 4 opcoes: continue, review, restart, discard (linhas 608-661)
- Toggle de modo educativo por regex em input do usuario (linhas 301-345)
- Observability panel com callbacks (linhas 145-254)
- Integracao com brownfield-handler e greenfield-handler

**Persistencia:** Session state em arquivo `.aios/`, bob-status.json para dashboard.

**Classificacao: ENGENHARIA REAL (100% codigo funcional)**

---

### 2.7 `master-orchestrator.js` (1543 linhas)

**O que faz:** Orquestrador mestre do ADE. Coordena Epics 3 (Spec), 4 (Execution), 5 (Recovery), 6 (QA) em pipeline unificado.

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL com STUBS:
- State machine completa: INITIALIZED -> READY -> IN_PROGRESS -> BLOCKED -> COMPLETE (linhas 260-299)
- Tech stack detection via `TechStackDetector` (linhas 328-395)
- Pipeline sequencial: Epic 3 -> 4 -> 6, com Epic 5 on-demand (linhas 406-528)
- Recovery automatica com retry configurable (linhas 994-1047)
- Gate evaluation entre epics (linhas 819-854)
- Agent invocation (linhas 886-905)
- Dashboard integration (linhas 925-980)
- Persistencia de estado em `.aios/master-orchestrator/{storyId}.json` (linhas 1066-1126)
- Resume de estado com validacao de schema e idade (linhas 1140-1267)

**POREM, os epic executors sao STUBS (linhas 1513-1533):**
```javascript
class StubEpicExecutor {
  async execute(_context) {
    console.log(`Using stub executor for Epic ${this.epicNum}`);
    return { status: 'stub', ... };
  }
}
```
O framework tenta carregar executors reais via `require('./executors')`, mas quando nao existem, usa stubs que retornam sucesso automatico.

**Persistencia:** JSON em `.aios/master-orchestrator/`.

**Deteccao de stuck:** Via RecoveryHandler.

**Classificacao: ENGENHARIA REAL (framework/state machine) + ASPIRACIONAL (epic executors sao stubs)**

---

### 2.8 `recovery-handler.js` (721 linhas)

**O que faz:** Gerencia recuperacao automatica de falhas no pipeline. Seleciona estrategia baseada no tipo de erro e executa.

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL REAL:
- 5 estrategias de recuperacao: RETRY, ROLLBACK_AND_RETRY, SKIP, ESCALATE, TRIGGER_RECOVERY (linhas 33-44)
- Classificacao de erros por regex: transient, state, configuration, dependency, fatal (linhas 320-353)
- Logica de selecao de estrategia baseada em contagem de tentativas e tipo de erro (linhas 242-313)
- Integracao com StuckDetector para detectar loops circulares (linhas 221-236)
- Integracao com RollbackManager para rollback de estado (linhas 442-474)
- Escalacao para humano com geracao de report JSON (linhas 480-519)
- Logging completo de todas as tentativas (linhas 638-709)

**POREM, as integracoes com StuckDetector e RollbackManager usam `require()` com try/catch:**
```javascript
try {
  const { StuckDetector } = require('../../infrastructure/scripts/stuck-detector');
  this._stuckDetector = new StuckDetector({ ... });
} catch (error) {
  this._log(`StuckDetector not available: ${error.message}`, 'warn');
}
```
Se os modulos nao existirem, a recuperacao funciona com logica basica de contagem.

**Classificacao: ENGENHARIA REAL (100% codigo funcional)**

---

### 2.9 `rollback-handler.js` (scripts/rollback-handler.js, 531 linhas)

**O que faz:** Handler de rollback para transacoes de componentes. Gerencia undo, backups, restauracao e validacao de modificacoes.

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL REAL:
- Undo de ultima transacao com confirmacao interativa via `inquirer` (linhas 27-101)
- Rollback seletivo de operacoes especificas (linhas 148-211)
- Backup de conteudo em filesystem com timestamps (linhas 236-268)
- Restore de backups (linhas 276-293)
- Validacao de modificacoes via `ModificationValidator` (linhas 302-334)
- Cleanup de backups antigos (linhas 417-453)
- Listagem de transacoes e backups (linhas 108-140, 382-410)

**Dependencia:** Requer `TransactionManager` e `ModificationValidator` para funcionar.

**Persistencia:** Backups em `aios-core/.backups/`.

**Classificacao: ENGENHARIA REAL (100% codigo funcional)**

---

### 2.10 `workflow-state-manager.js` (651 linhas)

**O que faz:** Gerenciador de estado de workflows baseado em arquivo YAML. Marcado como `@deprecated` em favor de `session-state.js`.

**Codigo funcional ou prompt engineering?** CODIGO FUNCIONAL REAL:
- CRUD de estado de workflow em `.aios/{instance-id}-state.yaml` (linhas 61-141, 272-300)
- Avaliacao deterministica de proximo passo baseada em sinais runtime (linhas 157-265)
- Avanco de steps com marcacao de completados/pulados (linhas 345-415)
- Geracao de contexto de handoff para nova sessao (linhas 469-525)
- Progress bar visual e report formatado (linhas 532-588)
- Resolucao de caminhos de agentes (linhas 599-618)

**Persistencia:** YAML no filesystem em `.aios/`.

**Classificacao: ENGENHARIA REAL (100% codigo funcional, mas deprecated)**

---

### 2.11 `activation-runtime.js` (68 linhas)

**O que faz:** Wrapper de ativacao de agentes AIOS. Marcado como `@deprecated`, delega para `UnifiedActivationPipeline`.

**Classificacao: ENGENHARIA REAL (wrapper minimo, deprecated)**

---

### 2.12 Tasks Markdown (build-autonomous.md, build-resume.md, build-status.md, build.md, yolo-toggle.md)

**O que fazem:** Documentos Markdown que descrevem workflows para o LLM seguir. Contem:
- Descricao do comando (`*build`, `*build-autonomous`, `*build-resume`, `*build-status`, `*yolo`)
- Steps em YAML descritivo (nao executavel)
- Tabelas de argumentos e opcoes
- Exemplos de output esperado
- Tabelas de error handling

**Codigo funcional ou prompt engineering?** PROMPT ENGINEERING 100%. Nao ha codigo executavel. Sao instrucoes para o LLM interpretar e seguir. Exemplo de `build-autonomous.md`:
```yaml
steps:
  - name: Execute Build Loop
    action: |
      FOR EACH subtask in implementation.yaml:
        1. Track attempt start (RecoveryTracker)
        2. Execute subtask (plan-execute-subtask.md workflow)
        3. Self-critique at steps 5.5 and 6.5
        ...
```
Isso e pseudocodigo descritivo, nao codigo que um runtime executa.

**Classificacao: PROMPT ENGINEERING (100%)**

---

## 3. Fluxo Completo do ADE

### 3.1 Comando Inicial

O usuario executa um comando como `*build story-8.5` ou `*build-autonomous story-8.1`.

### 3.2 O Que Acontece (Pipeline do BuildOrchestrator)

```
Fase 1: INIT
  - Verifica se story existe em docs/stories/
  - Carrega gotchas da memoria
  -> CODIGO REAL (verificacao de filesystem)

Fase 2: WORKTREE
  - Cria git worktree isolado
  -> CODIGO REAL (depende de WorktreeManager externo)

Fase 3: PLAN
  - Carrega plan/implementation.yaml ou gera plano basico
  - Gerador de plano: extrai ACs do story via regex
  -> CODIGO REAL (leitura de arquivos + regex)
  -> PARCIAL (gerador de plano e simplista, so extrai ACs)

Fase 4: EXECUTE (o core da "autonomia")
  - Cria AutonomousBuildLoop com executor customizado
  - Para cada subtask:
    a. Monta prompt descrevendo o subtask
    b. Envia para `claude --print --dangerously-skip-permissions`
    c. Parseia output procurando "error:", "test failed"
    d. Se falhou: re-tenta ate maxIterations
  -> PROMPT ENGINEERING (monta texto e envia para Claude CLI)
  -> CODIGO REAL (loop de retry, timeout, state management)
  -> A "inteligencia" e 100% do Claude CLI externo

Fase 5: QA
  - Executa npm run lint, npm test, npm run typecheck
  -> CODIGO REAL (execSync de comandos reais)

Fase 6: MERGE
  - Merge do worktree branch para main
  -> CODIGO REAL (depende de WorktreeManager)

Fase 7: CLEANUP
  - Remove worktree
  -> CODIGO REAL

Fase 8: REPORT
  - Gera build-report-{story}.md com tabela de fases
  -> CODIGO REAL (escrita de arquivo)
```

### 3.3 Como Continua Sem Humano

1. O loop de retry (`for iteration = 1; iteration <= maxIterations`) re-tenta subtasks automaticamente
2. Timeout global (`globalTimeout: 30min`) interrompe se demorar demais
3. Build state e salvo em JSON apos cada subtask para permitir resume
4. Eventos sao emitidos para monitoramento

### 3.4 Como Detecta Problemas

| Mecanismo | Implementacao | Tipo |
|-----------|---------------|------|
| Timeout global | `Date.now() - startTime > globalTimeout` | CODIGO REAL |
| Max iterations | `iteration <= config.maxIterations` | CODIGO REAL |
| Deteccao de abandono | Timestamp > 1 hora sem atividade | CODIGO REAL |
| Stuck detector | Analise de tentativas via `StuckDetector` externo | CODIGO REAL (se modulo existe) |
| Validacao de output | Busca "error:", "test failed" no texto | HEURISTICA FRAGIL |
| QA real | `npm run lint`, `npm test` | CODIGO REAL |

### 3.5 Como Recupera

| Mecanismo | Implementacao | Tipo |
|-----------|---------------|------|
| Retry simples | Re-executa mesma subtask | CODIGO REAL |
| Rollback + retry | Via RollbackManager externo | CODIGO REAL (se modulo existe) |
| Skip phase | Pula fase nao-critica | CODIGO REAL |
| Escalacao humana | Gera report JSON e para | CODIGO REAL |
| Build resume | Carrega state JSON e continua de checkpoint | CODIGO REAL |
| Self-critique | Retorna objeto vazio (placeholder) | ASPIRACIONAL |

---

## 4. Classificacao por Feature

### 4.1 ENGENHARIA REAL (codigo .js funcional que executa)

| Feature | Arquivo | Evidencia |
|---------|---------|-----------|
| State management (build state) | `build-state-manager.js` | CRUD completo em JSON, checkpoints, validacao |
| Pipeline orchestration | `build-orchestrator.js` | 8 fases com event emission, error handling |
| Build loop com retry | `autonomous-build-loop.js` | Loop for com retry, timeout, pause/resume |
| Recovery strategy selection | `recovery-handler.js` | 5 estrategias, classificacao de erro, escalacao |
| QA automation | `build-orchestrator.js` | execSync de lint, test, typecheck |
| Abandoned build detection | `build-state-manager.js` | Timestamp > 1h |
| Subagent routing | `subagent-dispatcher.js` | Mapping task-type -> agent-id |
| Multi-provider support | `subagent-dispatcher.js` | Claude/Gemini com fallback |
| Project state detection | `bob-orchestrator.js` | Decision tree sem LLM |
| Session state/resume | `bob-orchestrator.js` | Crash detection, 4 resume options |
| Workflow state tracking | `workflow-state-manager.js` | YAML state files |
| Master orchestrator state machine | `master-orchestrator.js` | 5 estados com transicoes validas |
| Rollback de transacoes | `rollback-handler.js` | Backup/restore de arquivos |
| Context injection | `context-injector.js` | Coleta de dados do projeto |
| Report generation | `build-orchestrator.js` | Markdown com metricas |
| CLI interfaces | Todos .js | arg parsing, help, formatacao |

### 4.2 PROMPT ENGINEERING (instrucao .md para o LLM seguir)

| Feature | Arquivo | Evidencia |
|---------|---------|-----------|
| Workflow *build-autonomous | `build-autonomous.md` | YAML descritivo, nao executavel |
| Workflow *build-resume | `build-resume.md` | YAML descritivo |
| Workflow *build-status | `build-status.md` | YAML descritivo |
| Workflow *build | `build.md` | YAML descritivo |
| Workflow *yolo | `yolo-toggle.md` | YAML descritivo |
| Prompt de subtask | `build-orchestrator.js:460-501` | Texto montado para Claude |
| Prompt de subagente | `subagent-dispatcher.js:593-642` | Texto montado para Claude |

### 4.3 ASPIRACIONAL (existe referencia mas sem implementacao completa)

| Feature | Arquivo | Evidencia |
|---------|---------|-----------|
| Self-critique real | `autonomous-build-loop.js:612-634` | Retorna objeto vazio com comentario "In a full implementation" |
| Execucao real de subtask | `autonomous-build-loop.js:515-556` | Comentario "For now, we provide a hook" + simulacao |
| Epic executors | `master-orchestrator.js:1513-1533` | StubEpicExecutor retorna `{ status: 'stub' }` |
| Plan generation inteligente | `build-orchestrator.js:857-885` | Apenas extrai ACs com regex, nao gera plano real |
| Code intelligence IDS | `build-autonomous.md:77-81` | Mencionado no task mas nao presente no .js |
| Worktree integration | `autonomous-build-loop.js:186-205` | Tenta carregar WorktreeManager com try/catch |

---

## 5. Comparacao: Real vs Instruido

### O que e REAL (codigo executa):

1. **Gerenciamento de estado**: `build-state-manager.js` e completamente funcional. Cria, salva, carrega, valida e faz cleanup de estados de build em JSON. Checkpoints reais com IDs unicos. Deteccao de abandono por timestamp. Logging de tentativas. Isso FUNCIONA.

2. **Pipeline de fases**: `build-orchestrator.js` tem um pipeline real com 8 fases. A QA (lint/test) e real. O report e real. O error handling e real. A estrutura FUNCIONA.

3. **Loop de retry**: `autonomous-build-loop.js` tem um loop real com contagem de iteracoes, timeout global, pause/resume, skip de subtasks completados. A ESTRUTURA funciona.

4. **Recovery**: `recovery-handler.js` tem logica real de classificacao de erros e selecao de estrategia. Funciona de verdade.

5. **Routing de agentes**: `subagent-dispatcher.js` decide para qual agente enviar baseado em tipo de tarefa. Logica real.

6. **Decision tree do Bob**: `bob-orchestrator.js` detecta estado do projeto sem LLM. Codigo real.

### O que e INSTRUIDO (prompt diz "faca assim"):

1. **A execucao de codigo propriamente dita**: Quando o sistema precisa ESCREVER CODIGO, ele monta um prompt de texto e envia para `claude --print`. Nao ha nenhuma logica propria de geracao de codigo. O LLM externo faz TUDO.

2. **Self-critique**: Mencionado em multiplos lugares mas o metodo real retorna `{}`.

3. **Compreensao de resultado**: A validacao se um subtask "funcionou" e feita por busca de texto ("error:", "test failed") no output do Claude. Nenhuma analise semantica real.

4. **Geracao de plano**: O "gerador de plano" apenas extrai linhas que comecam com `- [ ] AC` do story file e coloca em um array.

5. **Os task files (.md)**: Descrevem workflows em YAML narrativo que o LLM deve "interpretar" e seguir. Nao sao executados por nenhum runtime.

### Proporcao Estimada

| Camada | Engenharia Real | Prompt Engineering | Aspiracional |
|--------|----------------|-------------------|-------------|
| State Management | 100% | 0% | 0% |
| Pipeline/Orchestration | 90% | 10% | 0% |
| Retry/Recovery | 85% | 0% | 15% |
| Execucao de Codigo | 5% | 95% | 0% |
| Self-Critique | 0% | 0% | 100% |
| Plano de Build | 20% | 30% | 50% |
| Task Workflows | 0% | 100% | 0% |

---

## 6. Conclusao

### O ADE e real ou e prompt engineering sofisticado?

**A resposta e: AMBOS, em camadas distintas.**

**A infraestrutura de orquestracao e REAL e bem construida.** O sistema tem:
- State management solido com persistencia em JSON
- Pipeline de fases com events e error handling
- Loop de retry com timeout e checkpoint
- Recovery com classificacao de erros
- Deteccao de abandono e stuck
- CLI funcional com arg parsing
- Routing de agentes e providers

Isso totaliza ~7.000 linhas de codigo JavaScript funcional, testavel, que executa de verdade.

**POREM, o "coracao" da autonomia -- a parte que realmente ESCREVE CODIGO -- e 100% prompt engineering.** O sistema:
1. Monta uma string de prompt descrevendo o subtask
2. Faz `echo 'prompt' | claude --print --dangerously-skip-permissions`
3. Olha se a resposta contem "error:" ou "test failed"
4. Se sim, re-tenta com um prompt ligeiramente diferente

**O ADE e um ORQUESTRADOR SOFISTICADO que delega toda a inteligencia para o Claude CLI externo.** Ele nao "sabe" programar -- ele sabe PEDIR para o Claude programar, e sabe GERENCIAR o estado dessa conversa.

**Analogia precisa:** O ADE e como um gerente de projeto muito organizado (tem planilhas, checkpoints, timers, reports) que contrata um desenvolvedor freelancer (Claude CLI) para fazer todo o trabalho tecnico. O gerente nao sabe programar, mas sabe cobrar, re-tentar quando da erro, e documentar tudo.

**Os task files .md sao as "instrucoes do gerente"** -- textos que dizem ao LLM o que fazer. Nao sao codigo executavel.

**As features aspiracionais (self-critique, code intelligence, epic executors reais)** existem como stubs com comentarios "In a full implementation, this would..." -- indicando que foram PLANEJADAS mas nao implementadas.

### Veredicto Final

O ADE do AIOS-Core v4 e **prompt engineering sofisticado com infraestrutura de orquestracao real**. A autonomia genuina (decidir o que fazer, escrever codigo, verificar qualidade) depende inteiramente do Claude CLI externo. O sistema proprio e um framework de orquestracao, state management e retry -- util, funcional, mas sem inteligencia autonoma propria.
