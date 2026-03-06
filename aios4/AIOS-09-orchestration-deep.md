# Orchestration System — Analise Profunda

## O que e

O sistema de orquestracao do AIOS e o modulo mais massivo: **35 arquivos, ~500KB de JavaScript**. Coordena multiplos agentes, gerencia estado, spawna terminais, e implementa o "Projeto Bob" — um assistente de alto nivel que abstrai complexidade para usuarios nao-tecnicos.

**Equivalente BMAD:** PARCIAL. O BMAD tem `core/tasks/workflow.xml` (235 linhas) como motor universal de workflows, mas nao tem orquestracao multi-agente com estado persistido.

---

## Componentes Principais (do index.js barrel export)

### Core Orchestration (Stories base)

| Componente | Funcao |
|-----------|--------|
| `WorkflowOrchestrator` | Executa workflows definidos em YAML |
| `MasterOrchestrator` | Maquina de estados: INITIALIZED -> READY -> IN_PROGRESS -> BLOCKED -> COMPLETE |
| `SubagentPromptBuilder` | Monta prompts para subagentes |
| `ContextManager` | Gerencia contexto compartilhado entre agentes |
| `ChecklistRunner` | Executa checklists automaticamente |
| `ParallelExecutor` | Execucao paralela de tasks |

### V3.1 Intelligence

| Componente | Funcao |
|-----------|--------|
| `TechStackDetector` | Detecta tech stack do projeto automaticamente |
| `ConditionEvaluator` | Avalia condicoes para branch de workflow |
| `SkillDispatcher` | Roteia skills para agentes competentes |
| `ExecutionProfileResolver` | Resolve perfil de execucao (yolo/interactive/preflight) |

### Epic 0 — Recovery & Gates

| Componente | Funcao |
|-----------|--------|
| `RecoveryHandler` | 5 estrategias de recovery: RETRY, ROLLBACK_AND_RETRY, SKIP, ESCALATE, TRIGGER_RECOVERY |
| `GateEvaluator` | Avalia quality gates antes de prosseguir |
| `AgentInvoker` | Invoca agentes programaticamente |
| `DashboardIntegration` | Integracao com dashboard de metricas |

### Projeto Bob (Stories 11.x-12.x) — Assistente de Alto Nivel

**Bob** e o modo "usuario nao-tecnico" do AIOS:

| Componente | Funcao |
|-----------|--------|
| `BobOrchestrator` | Orquestrador principal do modo Bob |
| `TerminalSpawner` | Spawna agentes em terminais separados |
| `WorkflowExecutor` | Executa workflows no contexto Bob |
| `SessionState` | Estado de sessao para modo Bob |
| `LockManager` | Evita execucao concorrente conflitante |
| `DataLifecycleManager` | Gerencia ciclo de vida de dados |
| `EpicContextAccumulator` | Acumula contexto ao longo de epics |
| `BobStatusWriter` | Escreve status para usuario |
| `MessageFormatter` | Formata mensagens amigaveis |
| `BrownfieldHandler` | Lida com projetos existentes |
| `GreenfieldHandler` | Lida com projetos novos |
| `SurfaceChecker` | Verifica superficie de impacto |
| `ObservabilityPanel` | Painel de observabilidade |
| `ExecutorAssignment` | Assigna executores a tasks |

---

## MasterOrchestrator — Maquina de Estados

```
INITIALIZED
    |
    v  (all agents loaded, config valid)
  READY
    |
    v  (workflow started)
IN_PROGRESS  <--+
    |           |  (retry/recovery)
    v           |
  BLOCKED  -----+
    |
    v  (all tasks complete)
 COMPLETE
```

**5 estados** com transicoes bem definidas. O MasterOrchestrator e responsavel por:
- Carregar e validar configuracoes
- Inicializar agentes necessarios
- Executar workflow (sequencial ou paralelo)
- Detectar bloqueios e aplicar recovery
- Coletar metricas e gerar reports

---

## RecoveryHandler — 5 Estrategias

| Estrategia | Quando | O que faz |
|-----------|--------|-----------|
| RETRY | Falha transiente | Retry com backoff |
| ROLLBACK_AND_RETRY | Falha por estado corrompido | Rollback para checkpoint + retry |
| SKIP | Task nao-critica falha | Marca como skipped, continua |
| ESCALATE | Falha persistente | Escala para humano |
| TRIGGER_RECOVERY | Falha sistemica | Executa recovery script |

---

## Projeto Bob — Abstracoes para Usuario Nao-Tecnico

O "Projeto Bob" e uma camada de abstracoes sobre o AIOS para usuarios que nao querem lidar com detalhes tecnicos:

**Conceito:** O usuario fala "quero um app de delivery" e Bob:
1. Ativa @pm para criar PRD
2. Ativa @architect para definir arquitetura
3. Ativa @sm para criar stories
4. Ativa @po para validar stories
5. Ativa @dev para implementar (autonomo)
6. Ativa @qa para testar
7. Ativa @devops para deployar

**TerminalSpawner:** Spawna cada agente em terminal separado, permitindo execucao paralela real.

**LockManager:** Evita que dois agentes modifiquem o mesmo arquivo simultaneamente.

**SessionState:** Persiste estado entre sessoes para continuidade.

---

## Fluxo Completo de Orquestracao

```
Usuario -> BobOrchestrator
              |
              v
         BrownfieldHandler / GreenfieldHandler
              |
              v
         EpicContextAccumulator (acumula contexto do epic inteiro)
              |
              v
         MasterOrchestrator (maquina de estados)
              |
              v
         WorkflowExecutor (executa workflow definido)
              |
              v
         TerminalSpawner (spawna agentes em terminais)
              |      |       |       |
              v      v       v       v
           @pm    @arch   @dev    @qa    @devops
              |      |       |       |       |
              v      v       v       v       v
         SubagentPromptBuilder (monta prompts)
              |
              v
         ContextManager (contexto compartilhado)
              |
              v
         RecoveryHandler (se falha)
              |
              v
         GateEvaluator (quality gates)
              |
              v
         DashboardIntegration (metricas)
```

---

## Comparacao com BMAD

| Dimensao | AIOS Orchestration | BMAD Core |
|----------|-------------------|-----------|
| Arquivos | 35 JS files (~500KB) | 1 XML (235 linhas) |
| State machine | 5 estados com transicoes | Sem state machine |
| Multi-agent | TerminalSpawner, parallel execution | Sequencial, 1 agente por vez |
| Recovery | 5 estrategias automaticas | Manual |
| Locks | LockManager para concorrencia | N/A |
| Session | Persistencia cross-session | N/A |
| Bob mode | Abstracoes para nao-tecnicos | N/A |
| Brownfield | Handler dedicado | Via workflow |
| Dashboard | Metricas e observabilidade | N/A |
| Complexidade | MUITO alta (~500KB JS) | Muito baixa (235 linhas XML) |
| Valor | Orquestracao real multi-agente | Simplicidade e previsibilidade |

**Veredicto:** O sistema de orquestracao do AIOS e genuinamente sofisticado — e um mini-framework de orquestracao de processos. O BMAD deliberadamente evita essa complexidade, confiando no Claude Code como orquestrador natural.
