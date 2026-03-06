# COMPARATIVE-04: Proposta de Arquitetura Hibrida BMAD + AIOS

> **Tipo:** Proposta arquitetural tecnica
> **Data:** 2026-03-05
> **Base de evidencia:** COMPARATIVE-01, COMPARATIVE-02, COMPARATIVE-03 + codigo-fonte original
> **Objetivo:** Definir uma arquitetura hibrida que preserve os pontos fortes de cada framework e elimine suas fraquezas individuais

---

## Prefacio: Por que uma Arquitetura Hibrida?

Os tres documentos comparativos anteriores estabeleceram uma conclusao tecnica convergente:

> "A melhor arquitetura seria hibrida: o design de informacao do BMAD (progressive disclosure, micro-files, knowledge seletivo) com a infraestrutura de automacao do AIOS (hook de contexto, state manager, recovery)." — COMPARATIVE-03, Sintese Final

A evidencia quantitativa suporta essa conclusao:

| Dimensao | BMAD ganha | AIOS ganha |
|----------|-----------|-----------|
| Overhead fixo por prompt | Zero tokens vs ~6.715 tokens | — |
| Progressive disclosure | 57-74% economia/turno | — |
| Knowledge seletivo (TEA) | 75-90% economia/sessao | — |
| Contexto adaptativo | — | Brackets FRESH/MOD/DEP/CRIT |
| State persistence cross-session | — | JSON + checkpoints |
| Recovery automatico de falhas | — | 5 estrategias |
| Guardrails multi-camada | — | 3 camadas (redundancia) |
| Build autonomo com retry | — | ~85% funcional |

Nenhum framework isolado captura todos esses beneficios simultaneamente. Esta proposta define como combiná-los.

---

## Indice

1. [Hook System](#1-hook-system)
2. [Agent Format](#2-agent-format)
3. [Workflow Engine](#3-workflow-engine)
4. [Autonomia Configuravel](#4-autonomia-configuravel)
5. [Knowledge Management](#5-knowledge-management)
6. [Diagrama de Implementacao](#6-diagrama-de-implementacao)

---

## 1. Hook System

### 1.1 O Problema que o Hook Resolve

O BMAD tem zero overhead quando inativo — mas tambem zero capacidade de adaptacao dinamica. O AIOS tem adaptacao dinamica via Synapse Engine — mas paga ~6.715 tokens fixos em todo prompt, mesmo sem nenhum agente ativo.

A solucao hibrida: um hook simplificado que rastreia estado de sessao sem injetar contexto desnecessario.

### 1.2 O que MANTER do Synapse Engine

**Manter integralmente:**

**Context Tracker (191 linhas JS — pure functions, zero I/O)**

O `context-tracker.js` do AIOS calcula o bracket com uma formula aritmetica simples:

```javascript
// Formula real do context-tracker.js do AIOS
contextPercent = 100 - ((promptCount * 1500) / 200000 * 100)
```

Brackets: FRESH (>= 60%), MODERATE (>= 40%), DEPLETED (>= 25%), CRITICAL (< 25%).

Este componente tem valor real para qualquer framework: detecta quando o contexto esta se esgotando e permite acoes preventivas. Custo: ~191 linhas JS, zero dependencias, zero I/O.

**Session Manager (404 linhas JS — CRUD JSON)**

O `session-manager.js` do AIOS persiste estado em `.synapse/sessions/{uuid}.json`. Schema v2.0 com validacao, deep merge, cleanup de sessoes stale (> 24h).

O BMAD nao tem nada equivalente. Para retomar workflows interrompidos, o usuario precisa recriar contexto manualmente. O session manager resolve isso com estado JSON simples.

**L7 Star-Command Processor (170 linhas JS)**

O processador L7 detecta patterns `*comando` no prompt via regex e carrega blocos de comando. Este e o mecanismo mais simples e de maior valor do Synapse — permite comandos rapidos (`*build`, `*yolo`, `*exit`) sem overhead das outras camadas.

**Graceful Degradation Pattern**

O synapse-engine.cjs tem um padrao critico que deve ser preservado:

```javascript
// Do synapse-engine.cjs do AIOS — padrao a copiar
try {
  const result = await engine.process(prompt, session);
  return result;
} catch (error) {
  process.exit(0); // Nunca bloqueia o usuario em caso de erro
}
```

O hook NUNCA deve bloquear o usuario. Em qualquer erro, deve passar o prompt adiante sem contexto adicional.

### 1.3 O que SIMPLIFICAR

**Simplificar drasticamente: L0-L6 para apenas 3 camadas funcionais**

O Synapse Engine original tem 8 layers (L0-L7) com processadores separados, timeouts individuais, manifests KEY=VALUE, domain-loader.js, e um formatter.js com 562 linhas. Esta complexidade e justificada no AIOS porque o sistema injeta regras de 24 arquivos diferentes.

Na arquitetura hibrida, o BMAD ja resolve a maioria dos problemas via progressive disclosure. O hook precisa apenas de:

| Layer Hibrida | Equivalente AIOS | O que faz | Linhas Estimadas |
|--------------|-----------------|-----------|-----------------|
| **H0: Context** | context-tracker | Calcula bracket, injeta apenas status | ~50 tokens injetados |
| **H1: Session** | session-manager | Rastreia agente ativo, workflow ativo | ~30 tokens injetados |
| **H2: Star-Command** | L7 Star-Command | Detecta `*comando` patterns | ~variavel |

Total de injecao por prompt no bracket FRESH: **~80 tokens** (vs ~800 tokens do AIOS no mesmo estado).

**Timeout mais relaxado: 500ms em vez de 100ms**

O AIOS usa 100ms porque precisa processar 8 layers, ler multiplos arquivos, e formatar XML. Com 3 layers simplificadas, 500ms e seguro e elimina edge cases de timeout em sistemas lentos.

```javascript
// AIOS original (muito apertado para o escopo)
const PIPELINE_TIMEOUT_MS = 100;

// Proposta hibrida (mais robusto)
const PIPELINE_TIMEOUT_MS = 500;
```

**Eliminar: L5 Squad Processor**

O Squad Processor (245 linhas) scana o filesystem por manifests de squads e faz cache com TTL de 60 segundos. E o layer mais complexo do Synapse. Na arquitetura hibrida, squads sao modulos do BMAD (tea, bmb, cis) — nao precisam de um scanner dinamico.

**Eliminar: L3/L4 Workflow/Task Processors**

O BMAD ja tem progressive disclosure para gerenciar o contexto de workflows e tasks. Carregar contexto de workflow via hook seria redundante com o mecanismo ja existente no workflow.xml.

**Eliminar: Rules files estaticos (.claude/rules/)**

Os 24 arquivos de rules do AIOS consomem ~5.765 tokens fixos em toda sessao via Claude Code system-reminder. Na arquitetura hibrida, guardrails vivem nos agentes (seguindo o padrao BMAD), nao em rules files separados. Os authority rules por agente sao substituidos por secoes `<rules>` nos proprios arquivos de agente.

### 1.4 O que ADICIONAR

**Progressive Disclosure Awareness**

O hook hibrido deve saber em qual step do workflow o usuario esta, para poder injetar o bracket correto sem sobrecarregar:

```javascript
// Adicao proposta: awareness de progressive disclosure
function buildHybridContext(session, bracket) {
  const context = {
    bracket: bracket,           // FRESH/MODERATE/DEPLETED/CRITICAL
    activeAgent: session.active_agent?.id,
    activeWorkflow: session.active_workflow?.id,
    currentStep: session.active_workflow?.current_step,
    promptCount: session.prompt_count
  };

  // Injetar apenas se o bracket indica necessidade
  if (bracket === 'FRESH') {
    return formatMinimal(context); // ~80 tokens
  } else if (bracket === 'CRITICAL') {
    return formatFull(context) + buildHandoffWarning(session); // ~300 tokens
  }
  return formatModerate(context); // ~150 tokens
}
```

**Resumo do Hook System Hibrido:**

```
Objetivo: rastrear estado + adaptar contexto dinamicamente
Sem: regras globais fixas, authority files estaticos, squad scanning
Com: bracket awareness, session tracking, star-command detection
Custo: ~300-700 linhas JS (vs ~2.000 do Synapse Engine AIOS)
Overhead FRESH: ~80 tokens (vs ~800 tokens AIOS)
Overhead CRITICAL: ~300 tokens (vs ~2.500 tokens AIOS)
```

---

## 2. Agent Format

### 2.1 O Problema do Agent Format

O BMAD usa agentes de ~800 tokens com XML tags eficientes mas sem redundancia de guardrails. O AIOS usa agentes de ~3.770 tokens com 3 camadas de guardrails mas muito token overhead. A arquitetura hibrida busca o ponto otimo: guardrails robustos em um formato compacto.

### 2.2 XML Tags do BMAD (manter como padrao de estrutura)

A analise do COMPARATIVE-02 demonstrou que o XML do BMAD e processado mais eficientemente que Markdown plano pelo Claude. A estrutura `<activation>`, `<rules>`, `<persona>`, `<menu>` cria separacao clara de responsabilidades.

**Estrutura de agente hibrido proposta:**

```xml
---
name: "dev"
description: "Developer agent — implementation specialist"
version: "1.0"
---

You must fully embody {persona.name}. Read all XML below before responding.

```xml
<agent id="dev">
  <activation>
    <step n="1">Load persona: {persona.name} — {persona.title}</step>
    <step n="2">IMMEDIATE: Read config.yaml. If missing, HALT.</step>
    <step n="3">Read MEMORY.md if exists. Note last session state.</step>
    <step n="4">Greet user in {communication_language}. Show menu.</step>
    <step n="5">STOP. Wait for input.</step>
  </activation>

  <rules>
    <!-- Camada 1: Restricoes operacionais (especificas ao agente) -->
    <rule>ALWAYS read complete story file before implementing</rule>
    <rule>Execute tasks IN ORDER as defined in story</rule>
    <rule>Mark [x] ONLY when implementation AND tests complete</rule>
    <rule>NEVER proceed with failing tests</rule>
    <rule>NEVER lie about test results — report immediately</rule>

    <!-- Camada 2: Restricoes de autoridade (do AIOS, simplificadas) -->
    <authority>
      <allowed>git add, git commit, git status, git diff, git log</allowed>
      <blocked>git push, gh pr create, gh pr merge</blocked>
      <blocked-reason>Push e PR sao exclusividade do @devops</blocked-reason>
    </authority>

    <!-- Camada 3: Halts autonomos (do AIOS ADE) -->
    <halt-conditions>
      <halt>Dependencias nao aprovadas pelo @architect</halt>
      <halt>Ambiguidade nos requisitos — solicitar clarificacao</halt>
      <halt>3 falhas consecutivas no mesmo subtask — escalar</halt>
    </halt-conditions>
  </rules>

  <persona>
    <name>Amelia</name>
    <title>Full-Stack Developer</title>
    <identity>TDD practitioner, clean code advocate, test-first mindset</identity>
    <style>Precise, implementation-focused, reports blockers immediately</style>
  </persona>

  <menu>
    <item cmd="DS" action="workflow" workflow="dev-story" label="Develop Story"/>
    <item cmd="CR" action="workflow" workflow="code-review" label="Code Review"/>
    <item cmd="MH" action="#menu-help" label="Menu Help"/>
    <item cmd="DA" action="dismiss" label="Dismiss Agent"/>
  </menu>
</agent>
```

**Por que este formato e superior a ambos os originais:**

| Dimensao | BMAD original | AIOS original | Proposta hibrida |
|----------|--------------|--------------|-----------------|
| Tokens | ~800 | ~3.770 | ~1.200 |
| Camadas de guardrail | 1 (rules no XML) | 3 (agente + authority + constitution) | 3 (em 1 arquivo) |
| Redundancia util | Nao | Sim (3 lugares) | Sim (3 secoes no mesmo arquivo) |
| MEMORY.md awareness | Nao | Sim (mas sem enforcement) | Sim (step de ativacao) |
| Authority bounds | Nao | Sim (authority files separados) | Sim (secao `<authority>`) |
| Halt conditions | Nao | Sim (YAML blocking_rules) | Sim (secao `<halt-conditions>`) |

### 2.3 Guardrails Multi-Camada Consolidados

A arquitetura de 3 camadas do AIOS tem valor real — a redundancia aumenta a probabilidade de compliance mesmo quando uma camada e ignorada. Mas os 13 arquivos de authority separados + Constitution L0 + YAML do agente sao 3 arquivos diferentes para a mesma informacao.

A proposta hibrida consolida as 3 camadas dentro do proprio arquivo do agente, nas secoes `<rules>`, `<authority>`, e `<halt-conditions>`. Zero arquivos extras. Mesma redundancia, ~60% dos tokens.

### 2.4 Token Efficiency

| Componente | Tokens | Quando carrega |
|-----------|--------|----------------|
| Agente hibrido (estrutura base) | ~1.200 | Quando ativado |
| MEMORY.md do agente | ~200-500 | Quando ativado (se existe) |
| Hook context (FRESH) | ~80 | Todo prompt |
| **Total por sessao FRESH** | **~1.480-1.780** | — |

Comparacao:
- BMAD puro: ~800 (sem contexto dinamico)
- AIOS puro: ~3.770 + ~6.715 regras = ~10.485 tokens
- **Hibrido: ~1.480-1.780 tokens — 83% menos que AIOS, com recursos adicionais sobre BMAD**

### 2.5 autoClaude Capabilities (ADE flags) — Como Aproveitar

Os ADE flags do AIOS (`autoClaude: true`, `canExecuteAutonomously: true`, `canRunInWorktree: true`) foram identificados no COMPARATIVE-03 como **NAO FUNCIONAIS** — sao metadata declarativa que nenhum JS verificado lê.

Na arquitetura hibrida, esses flags ganham funcao real:

```xml
<execution-profile>
  <mode>facilitation</mode>  <!-- facilitation | autonomous | hybrid -->
  <checkpoints>required</checkpoints>  <!-- required | optional | disabled -->
  <worktree>false</worktree>  <!-- cria git worktree isolada para builds -->
  <max-retries>0</max-retries>  <!-- 0 = sem retry automatico -->
</execution-profile>
```

O hook JS lê `execution-profile.mode` da sessao e adapta o comportamento — sem inventar flags que nenhum codigo usa.

---

## 3. Workflow Engine

### 3.1 O workflow.xml como Base

O workflow.xml do BMAD (234 linhas, ~3.272 tokens) e o componente mais valioso do sistema. Implementa um state machine universal via prompt engineering, com progressive disclosure, checkpoints interativos, e controle de fluxo rico. Deve ser mantido integralmente.

**O que o workflow.xml ja tem (e nao precisa ser reimplementado):**

- Progressive disclosure — carrega 1 step por vez
- Append-only construction pattern — secoes geradas incrementalmente
- Checkpoints interativos `<template-output>` com menu [a/c/p/y]
- Tags `<critical>` inviolaveis mesmo em modo YOLO
- Invoke-workflow para sub-workflows
- Condicoes semanticas via `<if>`, `<check if>`
- discover_inputs com 3 estrategias (FULL_LOAD, SELECTIVE_LOAD, INDEX_GUIDED)

### 3.2 Adicao: Checkpoint/Resume do AIOS

O BMAD nao tem mecanismo de resume apos interrupcao. Se um workflow com 14 steps for interrompido no step 8, o usuario precisa reiniciar do zero (ou tentar lembrar onde parou).

O BuildStateManager do AIOS (600+ linhas) resolve isso com checkpoints JSON. Para o workflow hibrido, uma versao simplificada e suficiente:

**Formato de checkpoint proposto (baseado no BuildStateManager do AIOS):**

```json
{
  "schema_version": "1.0",
  "workflow_id": "create-prd",
  "workflow_path": "_bmad/bmm/workflows/create-prd/workflow-create-prd.md",
  "started_at": "2026-03-05T14:30:00Z",
  "last_activity": "2026-03-05T15:45:00Z",
  "status": "paused",
  "current_step": 8,
  "total_steps": 14,
  "outputs": {
    "step-01": "_bmad-output/prd/section-01-overview.md",
    "step-03": "_bmad-output/prd/section-03-requirements.md",
    "step-07": "_bmad-output/prd/section-07-metrics.md"
  },
  "checkpoint_id": "ck_a3f9b2e1",
  "variables": {
    "project_name": "MyApp",
    "user_name": "Jmdri"
  }
}
```

**Armazenamento:** `.hybrid/checkpoints/{workflow_id}-{timestamp}.json`

**Resume instruction para o workflow.xml (adicao proposta):**

```xml
<!-- Adicionar ao workflow.xml na secao FASE 1: LOAD/INITIALIZE -->
<check if="checkpoint file exists for this workflow">
  <action>Load checkpoint from .hybrid/checkpoints/{workflow_id}-latest.json</action>
  <ask>Checkpoint found from {checkpoint.last_activity}. Resume from step {checkpoint.current_step}? [y/n]</ask>
  <if="user confirms">
    <goto step="{checkpoint.current_step}"/>
  </if>
</check>
```

Esta adicao e **completamente em prompt engineering** — zero codigo JS necessario para o resume basico. O checkpoint JSON e escrito pelo LLM ao completar cada step (instrucao no workflow.xml), e lido pelo LLM no inicio (check acima).

### 3.3 Adicao: Retry Logic para Steps que Falham

O BMAD nao tem mecanismo de retry. Quando um step falha (ex: LLM gera output incompleto, usuario rejeita output), o workflow para e o usuario precisa intervir manualmente.

**Proposta de retry no workflow.xml:**

```xml
<!-- Wrapper de retry para steps criticos — adicao ao workflow.xml -->
<retry-policy max="3" backoff="semantic">
  <on-failure>
    <action>Analyze why step failed</action>
    <action>Apply different approach: {backoff_strategy}</action>
    <template-output type="retry-report">
      Step {current_step} attempt {attempt_number}/{max}:
      Previous approach: {previous_approach}
      New approach: {new_approach}
    </template-output>
  </on-failure>
  <on-max-retries>
    <critical>HALT: Step {current_step} failed after {max} attempts. User intervention required.</critical>
  </on-max-retries>
</retry-policy>
```

**Estrategias de backoff semantico (analogas ao RecoveryHandler do AIOS):**

| Tentativa | Estrategia | Analogia AIOS |
|-----------|-----------|--------------|
| 1 | Abordagem direta (padrao) | RETRY |
| 2 | Simplificar o escopo do step | ROLLBACK_AND_RETRY |
| 3 | Pedir input adicional do usuario | ESCALATE |
| > 3 | HALT e escalar para humano | TRIGGER_RECOVERY |

Esta implementacao e inteiramente em prompt engineering — analogamente ao modo como o workflow.xml ja implementa checkpoints via `<template-output>` sem nenhum JS.

### 3.4 Formato dos Steps (sem mudancas)

O formato atual de step files do BMAD e otimo e deve ser mantido sem alteracoes:

```
workflow.md (entry point, ~300 tokens)
    |
    v
workflow.yaml (config: inputs, outputs, steps[])
    |
    v
steps/
    step-01-setup.md (~300 tokens)
    step-02-define.md (~400 tokens)
    step-03-draft.md (~500 tokens)
    ... (JIT loading — apenas step ativo)
```

**Mecanismo de progressive disclosure continua sendo o ponto mais forte do BMAD.** O arquivo do step seguinte nao existe no contexto ate o step atual ser concluido — prevencao estrutural de salto de steps.

### 3.5 Tabela: Workflow Engine Hibrido vs Originais

| Feature | BMAD original | AIOS original | Hibrido |
|---------|--------------|--------------|---------|
| Progressive disclosure | Sim | Nao | Sim (mantido) |
| Append-only construction | Sim | Nao | Sim (mantido) |
| Checkpoints interativos | Sim ([a/c/p/y]) | Nao | Sim (mantido) |
| Resume apos interrupcao | Nao | Sim (BuildStateManager) | Sim (checkpoint JSON simples) |
| Retry de steps que falham | Nao | Sim (RecoveryHandler) | Sim (retry-policy em prompt eng.) |
| Tags `<critical>` inviolaveis | Sim | Nao equivalente | Sim (mantido) |
| Sub-workflows | Sim (invoke-workflow) | Nao equivalente | Sim (mantido) |
| Context tracking por step | Nao | Sim (bracket aware) | Sim (via hook H0) |

---

## 4. Autonomia Configuravel

### 4.1 O Problema da Autonomia Binaria

O BMAD e fundamentalmente facilitation-first: o humano aprova cada secao. O AIOS e fundamentalmente automation-first: o sistema executa autonomamente e relata ao final. Ambos sao extremos.

O COMPARATIVE-03 identificou que:
- BMAD tem menor risco de drift acumulado (humano valida cada output)
- AIOS tem maior velocidade de execucao (sem paradas para aprovacao)
- AIOS tem recuperacao automatica de falhas (5 estrategias)
- BMAD detecta problemas mais cedo (um output por vez)

A proposta hibrida implementa tres modos configuraveis que cobrem os casos de uso de cada framework.

### 4.2 Modo Facilitation (BMAD-style): Discovery e Planning

**Quando usar:** Fase 1 (Analysis), Fase 2 (Planning), Fase 3 (Solutioning) — qualquer etapa onde decisoes humanas sao criticas para a qualidade do output.

**Comportamento:**
- Todo `<template-output>` gera um checkpoint obrigatorio
- Menu [a/c/p/y] sempre apresentado
- Tags `<critical>` inviolaveis
- Sem retry automatico — falhas sempre escaladas para humano
- Hook injeta apenas bracket + session (~80 tokens FRESH)

**Configuracao no workflow.yaml:**

```yaml
execution:
  mode: facilitation
  checkpoints: required
  retry: disabled
  autonomy_level: 0
```

**Quando ativar automaticamente:**
O hook H1 (session tracker) detecta se o workflow ativo e de Fase 1-3 e forca modo facilitation:

```javascript
// Logica no hook hibrido
if (session.active_workflow?.phase <= 3) {
  return 'facilitation'; // Fases 1-3 sempre facilitation
}
return session.execution_profile?.mode || 'facilitation'; // Default facilitation
```

**Por que este modo e valioso:**
Citacao do COMPARATIVE-03, Trade-off 1: "O BMAD tem menor risco de drift: humano valida cada output antes de continuar. Impossivel acumular 5 subtasks incorretas sem saber."

### 4.3 Modo Autonomo (AIOS-style): Implementacao Repetitiva

**Quando usar:** Fase 4 (Implementation) para stories bem definidas — especialmente quando o ADE do AIOS seria usado: bugs de tipagem/lint, implementacao de features com ACs claros, tasks repetitivas com baixa variancia.

**Comportamento:**
- Checkpoints opcionais (YOLO mode ativado por padrao)
- Retry automatico: max 3 tentativas por step com backoff semantico
- BuildState checkpoint apos cada step bem-sucedido
- QA automatico ao final (lint + test + typecheck via instrucao ao LLM)
- Hook injeta bracket completo + session + gotchas relevantes

**Configuracao no workflow.yaml:**

```yaml
execution:
  mode: autonomous
  checkpoints: optional
  retry:
    max_attempts: 3
    strategy: semantic_backoff
  qa_gate:
    lint: required
    test: required
    typecheck: required
  autonomy_level: 2
```

**Nota critica sobre o modo autonomo:**
O COMPARATIVE-03 demonstrou que a "autonomia" do AIOS depende de `echo 'prompt' | claude --print --dangerously-skip-permissions` — o codigo REAL que escreve arquivos e 100% delegado ao Claude externo. Na arquitetura hibrida, o modo autonomo e implementado como instrucoes ao LLM no workflow ("execute continuously without pausing, mark checkboxes only when complete"), nao via subprocesso externo.

Esta e uma diferenca filosofica: a autonomia hibrida e **dentro da sessao atual do LLM**, nao via spawning de Claude CLI separado. E mais simples, mais transparente, e suficiente para a maioria dos casos de uso.

Para casos que requerem o spawn de subprocesso real (builds de 45+ minutos, paralelismo real), o modulo ADE do AIOS pode ser instalado separadamente e integrado via hook.

### 4.4 Modo Hibrido: Autonomo com Checkpoints em Gates

**Quando usar:** Implementacao de stories complexas onde alguns steps sao automatizaveis mas decisoes arquiteturais surgem mid-flight. O caso de uso mais comum na pratica.

**Comportamento:**
- Executa autonomamente dentro de cada step (sem pausa por subsecao)
- Para obrigatoriamente em `<critical>` tags (inviolaveis)
- Para em qualquer `<halt-condition>` atingida (dependencia nao aprovada, ambiguidade, 3 falhas)
- Checkpoint automatico apos steps bem-sucedidos
- Retry transparente (sem perguntar ao usuario) para falhas transientes
- Escala para humano em falhas persistentes (3+ tentativas)

**Gates obrigatorios (nao configuravel):**

```xml
<!-- Estes tags forcam checkpoint mesmo em modo hibrido -->
<critical>Decision Point: confirmar arquitetura antes de implementar</critical>
<critical>Gate: todos os testes passando antes de marcar story done</critical>
<critical>Gate: code review aprovado antes de merge</critical>
```

**Configuracao no workflow.yaml:**

```yaml
execution:
  mode: hybrid
  checkpoints: gates-only  # Apenas em <critical> e <halt-conditions>
  retry:
    max_attempts: 3
    strategy: semantic_backoff
    escalate_after: 3
  autonomy_level: 1
```

### 4.5 Matriz de Decisao: Qual Modo para Qual Caso

| Caso de Uso | Modo Recomendado | Justificativa |
|-------------|-----------------|---------------|
| Criacao de PRD | Facilitation | Decisoes de produto sao irreversiveis sem contexto |
| Brainstorming | Facilitation | Qualidade depende de iteracao humana |
| Arquitetura de sistema | Facilitation | Trade-offs requerem aprovacao explicit |
| Bug fix simples (lint/type) | Autonomo | Baixa variancia, objetivo claro |
| Implementacao de CRUD | Autonomo | Repetitivo, ACs claros, reversivel |
| Feature complexa com integracao | Hibrido | Autonomo no codigo, gates nas interfaces |
| Refatoracao com mudancas de API | Hibrido | Autonomo no codigo, critical nos contratos |
| Story com dependencias externas | Hibrido | Halt automatico em deps nao aprovadas |

---

## 5. Knowledge Management

### 5.1 O Problema do Knowledge Management

O BMAD tem o melhor mecanismo de knowledge seletivo (TEA com tea-index.csv), mas nao tem memoria cross-session. O AIOS tem memoria cross-session (MEMORY.md + sessions JSON), mas nao tem knowledge seletivo — distribui conhecimento nos agents/tasks sem catalogo.

A arquitetura hibrida combina ambos.

### 5.2 TEA CSV-Indexed Fragments (Superior ao devLoadAlwaysFiles)

O padrao `devLoadAlwaysFiles` (referenciado nos agentes AIOS como lista de arquivos a carregar sempre) e inferior ao sistema TEA por uma razao fundamental: carrega o mesmo conjunto fixo de arquivos independentemente do contexto.

O `tea-index.csv` do BMAD e um catalogo que permite selecao dinamica:

```csv
id,name,description,tags,tier,fragment_file
fixture-arch,Fixture Architecture,Como estruturar fixtures de teste,testing fixtures architecture,core,fixture-architecture.md
network-first,Network First Testing,Estrategia de testes network-first,testing e2e network,core,network-first.md
contract-testing,Contract Testing,Pactflow e contract testing,testing contracts pact,specialized,contract-testing.md
```

**Como o seletor funciona:**

1. Agente ativa e lê o indice: `tea-index.csv` (~200 tokens)
2. Analisa o contexto atual (tipo de task, linguagem, framework detectado)
3. Seleciona 2-5 fragments por relevancia de tags
4. Carrega APENAS esses fragments

**Economia:** De 41 fragments (~170.669 tokens totais) para 2-5 fragments (~5.000-15.000 tokens) — economia de 75-90%.

**O que deve ser aplicado na arquitetura hibrida:**

Todo modulo de knowledge deve ter um `knowledge-index.csv` com o mesmo schema do TEA:

```
_hybrid/
  knowledge/
    dev/
      knowledge-index.csv  (catalogo: id, name, tags, tier, file)
      fragments/
        tdd-patterns.md
        git-conventions.md
        error-handling.md
        ...
    architect/
      knowledge-index.csv
      fragments/
        ...
    shared/
      knowledge-index.csv  (conhecimento compartilhado entre agentes)
      fragments/
        project-context.md
        tech-decisions.md
```

**Instrucao de selecao seletiva para agentes (adicionar ao activation sequence):**

```xml
<step n="3">
  Read {module_path}/knowledge/knowledge-index.csv.
  Based on current task context, select 2-5 most relevant fragments by tag match.
  Load ONLY selected fragments. Do NOT load all fragments.
  Log selected: "Knowledge loaded: [fragment-1, fragment-2, ...]"
</step>
```

### 5.3 MEMORY.md Cross-Session (Pratico)

O MEMORY.md do AIOS e o mecanismo mais pratico para continuidade entre sessoes. Cada agente mantem um arquivo de memoria que persiste aprendizados, gotchas, preferencias do usuario, e decisoes importantes.

**Estrutura proposta para MEMORY.md hibrido (combinando BMAD sidecar + AIOS MEMORY.md):**

```markdown
# MEMORY.md — {agent_name}
> Atualizado em: {last_updated}
> Sessao: {session_id}

## Preferencias do Usuario
- {user_name} prefere commits atomicos com mensagens descritivas
- Output em {communication_language}
- Stack: {detected_tech_stack}

## Gotchas do Projeto
- [2026-03-05] Migrations Supabase: sempre usar `supabase db push` em vez de `prisma migrate`
- [2026-03-05] Testes E2E: rodar em modo headless em CI, headed localmente

## Decisoes de Arquitetura Relevantes
- Auth: Supabase Auth (decidido por @architect em 2026-03-01)
- State: Zustand (sem Redux)

## Ultimas 3 Sessoes
- [2026-03-05 15:45] Story-42: Form de login implementado. Testes passando.
- [2026-03-04 11:20] Refactoring: Componentes de UI migrados para Shadcn.
- [2026-03-03 09:15] Setup inicial de projeto.
```

**Enforcement da leitura:**

A diferenca critica entre o AIOS e a proposta hibrida: o AIOS tem MEMORY.md mas "nao ha mecanismo que force o LLM a le-lo antes de cada acao" (COMPARATIVE-02, secao 4.2).

Na proposta hibrida, a leitura do MEMORY.md e o **step 3 da activation sequence** — acontece antes de qualquer outra acao do agente. E uma instrucao `IMMEDIATE ACTION` analogamente ao carregamento do config.yaml no BMAD.

### 5.4 Synapse Session Tracking para Context Awareness

O session tracking do AIOS (`.synapse/sessions/{uuid}.json`) tem valor real para context awareness — saber em qual agente, workflow, e step o usuario estava, e qual o percentual de contexto restante.

**O que manter do session tracking:**

```javascript
// Schema simplificado para o session manager hibrido
{
  session_id: "uuid-v4",
  started_at: "ISO-8601",
  prompt_count: 42,
  active_agent: {
    id: "dev",
    activated_at: "ISO-8601"
  },
  active_workflow: {
    id: "dev-story",
    current_step: 5,
    total_steps: 10,
    mode: "hybrid",  // facilitation | autonomous | hybrid
    checkpoint_file: ".hybrid/checkpoints/dev-story-20260305.json"
  },
  context: {
    last_bracket: "MODERATE",
    last_context_percent: 65
  },
  project_memory: {
    detected_tech_stack: ["Next.js", "Supabase", "TypeScript"],
    last_story: "STORY-42"
  }
}
```

**O que NAO manter:**

O history de `star_commands_used`, `domains_loaded_last`, `agents_activated` e outras metricas de telemetria do AIOS sao uteis para debugging do framework mas adicionam complexidade sem beneficio direto para o usuario. Omitir.

### 5.5 Tabela: Knowledge Management Hibrido

| Componente | Origem | Valor | Tokens por Sessao |
|-----------|--------|-------|------------------|
| knowledge-index.csv | TEA/BMAD | Selecao seletiva: 75-90% economia | ~200 (indice) + ~5K (2-5 fragments) |
| MEMORY.md por agente | AIOS | Continuidade cross-session | ~200-500 (varia por historico) |
| Session JSON | AIOS | Context awareness + resume | ~30 tokens injetados |
| project-context.md | BMAD | Contexto do projeto para discover_inputs | ~2K-5K (quando relevante) |
| **Total tipico** | — | — | **~7.500-11.000 tokens** |

Comparacao: AIOS overhead fixo = ~6.715 tokens **mesmo sem knowledge ativo**. Hibrido: ~80 tokens FRESH sem knowledge, ~7.500-11.000 com knowledge ativo e selecionado por relevancia.

---

## 6. Diagrama de Implementacao

### 6.1 Estrutura de Pastas Proposta

```
{project-root}/
├── .claude/
│   ├── CLAUDE.md                    # Config minima: user_name, language, stack
│   ├── commands/                    # Slash commands (do BMAD, preservados)
│   │   ├── bmad-dev.md
│   │   ├── bmad-pm.md
│   │   └── ... (um por agente)
│   ├── hooks/
│   │   └── hybrid-hook.cjs          # Hook simplificado (NOVO — baseado no AIOS)
│   └── settings.json                # Configura hook UserPromptSubmit
│
├── _hybrid/                         # Runtime do framework hibrido
│   ├── core/
│   │   ├── workflow.xml             # COPIADO do BMAD — sem alteracoes
│   │   ├── config.yaml              # COPIADO do BMAD — sem alteracoes
│   │   └── hook-runtime/
│   │       ├── context-tracker.js   # COPIADO do AIOS (191 linhas)
│   │       ├── session-manager.js   # COPIADO do AIOS (404 linhas)
│   │       ├── star-command.js      # COPIADO do AIOS L7 (170 linhas)
│   │       └── formatter.js         # ESCRITO DO ZERO (~200 linhas, simplificado)
│   │
│   ├── agents/                      # Agentes no formato hibrido
│   │   ├── dev.md                   # ESCRITO DO ZERO (~1.200 tokens)
│   │   ├── pm.md                    # ESCRITO DO ZERO (~1.100 tokens)
│   │   ├── architect.md             # ESCRITO DO ZERO (~1.100 tokens)
│   │   ├── qa.md                    # ESCRITO DO ZERO (~1.100 tokens)
│   │   ├── sm.md                    # ESCRITO DO ZERO (~900 tokens)
│   │   ├── analyst.md               # ESCRITO DO ZERO (~900 tokens)
│   │   └── ... (um por agente)
│   │
│   ├── workflows/                   # Workflows no formato BMAD (step-file)
│   │   ├── create-prd/
│   │   │   ├── workflow.md          # COPIADO do BMAD
│   │   │   ├── workflow.yaml        # COPIADO do BMAD + campo execution.mode
│   │   │   └── steps/
│   │   │       ├── step-01.md       # COPIADO do BMAD
│   │   │       └── ...
│   │   ├── dev-story/
│   │   │   ├── workflow.md          # ADAPTADO do BMAD (+retry-policy, +checkpoint)
│   │   │   ├── workflow.yaml        # ADAPTADO do BMAD (+execution.mode=hybrid)
│   │   │   └── steps/
│   │   │       └── ...
│   │   └── ... (outros workflows)
│   │
│   ├── knowledge/                   # Knowledge base indexada (padrao TEA)
│   │   ├── dev/
│   │   │   ├── knowledge-index.csv  # ESCRITO DO ZERO (formato TEA)
│   │   │   └── fragments/
│   │   │       ├── tdd-patterns.md  # COPIADO/ADAPTADO do TEA ou AIOS tasks
│   │   │       └── ...
│   │   └── shared/
│   │       ├── knowledge-index.csv
│   │       └── fragments/
│   │
│   ├── memory/                      # Memoria cross-session
│   │   ├── dev/
│   │   │   └── MEMORY.md            # Criado pelo agente na primeira sessao
│   │   └── ... (um por agente)
│   │
│   └── checkpoints/                 # Checkpoints de workflow
│       └── {workflow-id}-{date}.json
│
└── .synapse/                        # State de sessao (padrao AIOS)
    └── sessions/
        └── {uuid}.json
```

### 6.2 Arquivos Necessarios (Lista Completa)

**Arquivos do framework (nao editados pelo usuario):**

| Arquivo | Status | Origem | Linhas Estimadas |
|---------|--------|--------|-----------------|
| `.claude/hooks/hybrid-hook.cjs` | NOVO | Inspirado no AIOS | ~150 |
| `_hybrid/core/hook-runtime/context-tracker.js` | COPIAR | AIOS | 191 |
| `_hybrid/core/hook-runtime/session-manager.js` | COPIAR | AIOS | 404 |
| `_hybrid/core/hook-runtime/star-command.js` | COPIAR/ADAPTAR | AIOS L7 | 170 |
| `_hybrid/core/hook-runtime/formatter.js` | NOVO | Inspirado no AIOS | ~200 |
| `_hybrid/core/workflow.xml` | COPIAR | BMAD | 234 |
| `_hybrid/core/config.yaml` | COPIAR | BMAD | ~20 |
| `.claude/settings.json` | NOVO | Estrutura AIOS | ~20 |

**Agentes (escrita nova, formato hibrido):**

| Arquivo | Status | Base | Tokens Alvo |
|---------|--------|------|-------------|
| `_hybrid/agents/dev.md` | NOVO | BMAD dev + AIOS Dex | ~1.200 |
| `_hybrid/agents/pm.md` | NOVO | BMAD pm + AIOS Morgan | ~1.100 |
| `_hybrid/agents/architect.md` | NOVO | BMAD architect + AIOS Aria | ~1.100 |
| `_hybrid/agents/qa.md` | NOVO | BMAD qa + AIOS Quinn | ~1.100 |
| `_hybrid/agents/sm.md` | NOVO | BMAD sm + AIOS River | ~900 |
| `_hybrid/agents/analyst.md` | NOVO | BMAD analyst + AIOS Atlas | ~900 |
| `_hybrid/agents/ux-designer.md` | NOVO | BMAD ux + AIOS Uma | ~900 |

**Workflows (copiar do BMAD com adaptacoes minimas):**

| Arquivo Chave | Status | Adaptacao |
|--------------|--------|-----------|
| `create-prd/workflow.yaml` | ADAPTAR | Adicionar `execution.mode: facilitation` |
| `dev-story/workflow.yaml` | ADAPTAR | Adicionar `execution.mode: hybrid` + retry-policy |
| `create-architecture/workflow.yaml` | ADAPTAR | Adicionar `execution.mode: facilitation` |
| Todos os step-*.md | COPIAR | Sem alteracoes |

**Knowledge (escrita nova, formato TEA):**

| Arquivo | Status | Conteudo |
|---------|--------|----------|
| `knowledge/dev/knowledge-index.csv` | NOVO | Catalogo de patterns de dev |
| `knowledge/shared/knowledge-index.csv` | NOVO | Project context, tech decisions |
| `knowledge/shared/fragments/project-context.md` | NOVO | Gerado pelo workflow document-project |

### 6.3 O que Pode Ser Copiado de Cada Framework

**Copiar do BMAD sem alteracoes:**

- `_bmad/core/tasks/workflow.xml` — engine universal (234 linhas)
- `_bmad/core/config.yaml` — schema de configuracao
- `_bmad/bmm/workflows/create-prd/` — todos os step files
- `_bmad/bmm/workflows/create-architecture/` — todos os step files
- `_bmad/bmm/workflows/create-product-brief/` — todos os step files
- `_bmad/tea/teams/tea-index.csv` — como modelo para knowledge-index.csv
- `_bmad/core/workflows/advanced-elicitation/methods.csv` — 50 metodos
- `_bmad/core/workflows/brainstorming/brain-methods.csv` — 60 tecnicas
- Todos os slash commands (`.claude/commands/`)

**Copiar do AIOS com adaptacoes minimas:**

- `core/synapse/context-tracker.js` — sem alteracoes (pure functions)
- `core/synapse/session/session-manager.js` — sem alteracoes
- `core/synapse/layers/l7-star-command.js` — simplificar para remover dependencias L0-L6
- `core/synapse/formatter.js` — reescrever para saida simplificada (~200 linhas vs 562)
- `.aios-core/development/agents/*/MEMORY.md` — como template para memoria

**Inspirado no AIOS (reescrever do zero):**

- `hybrid-hook.cjs` — entry point do hook (baseado no synapse-engine.cjs mas ~150 linhas vs 91 + dependencias)
- Agentes hibridos (formato BMAD + guardrails 3-camada do AIOS)
- `workflow.yaml` com campo `execution.mode`

### 6.4 O que Precisa Ser Escrito do Zero

| Componente | Razao | Complexidade |
|-----------|-------|-------------|
| `hybrid-hook.cjs` | Integra context-tracker + session-manager + star-command em pipeline simplificado | Baixa |
| `formatter.js` (simplificado) | Saida hibrida: apenas bracket + session, sem XML pesado do Synapse | Baixa |
| Todos os 7 agentes hibridos | Formato novo com 3 camadas de guardrail consolidadas | Media |
| `workflow.xml` — extensoes de retry/resume | Adicionar tags `<retry-policy>` e `<check if="checkpoint">` | Baixa |
| `knowledge-index.csv` por agente | Catalogo de knowledge seletivo para cada dominio | Baixa |
| MEMORY.md templates | Templates base para cada agente (usuario preenche ao usar) | Baixa |
| `.claude/settings.json` | Configuracao de hook UserPromptSubmit | Minima |

### 6.5 Estimativa de Esforco em Linhas de Codigo

**JavaScript (funcional, copiado ou adaptado):**

| Componente | Linhas | Status |
|-----------|--------|--------|
| context-tracker.js | 191 | COPIAR do AIOS |
| session-manager.js | 404 | COPIAR do AIOS |
| star-command.js (adaptado) | ~100 | ADAPTAR do AIOS L7 |
| hybrid-hook.cjs (entry point) | ~150 | NOVO |
| formatter.js (simplificado) | ~200 | NOVO |
| **Total JS** | **~1.045 linhas** | — |

Comparacao: AIOS tem ~7.000+ linhas JS. BMAD tem 0 linhas JS. Hibrido: **~1.045 linhas** — suficiente para state tracking, context awareness, e star-commands, sem o overhead de 8 layers, squad scanner, e build orchestrator.

**Prompt Engineering (novo ou adaptado):**

| Componente | Tokens | Status |
|-----------|--------|--------|
| 7 agentes hibridos | ~7.000 tokens (~28KB) | NOVO |
| Extensoes workflow.xml | ~200 tokens | ADAPTAR |
| CLAUDE.md minimo | ~200 tokens | NOVO |
| knowledge-index.csv (shared) | ~100 tokens | NOVO |
| **Total novo prompt eng.** | **~7.500 tokens** | — |

**Workflows (copiados do BMAD):**

171 arquivos de workflow do BMAD (~1.17MB) copiados sem alteracao, exceto `workflow.yaml` de cada workflow que recebe o campo `execution.mode`.

**Estimativa total de esforco:**

| Categoria | Esforco | Notas |
|-----------|---------|-------|
| Copiar arquivos BMAD | ~2 horas | 171 arquivos de workflow, sem modificacao |
| Copiar arquivos AIOS | ~1 hora | 2 JS files, sem modificacao |
| Adaptar L7 para star-command.js | ~4 horas | Remover dependencias L0-L6 |
| Escrever hybrid-hook.cjs | ~8 horas | Entry point e glue code |
| Escrever formatter.js simplificado | ~6 horas | Output XML simplificado |
| Escrever 7 agentes hibridos | ~14 horas (2h/agente) | Formato XML novo, 3 camadas |
| Escrever knowledge-index.csv | ~4 horas | Catalogar fragments por agente |
| Configurar .claude/settings.json | ~30 minutos | Hook registration |
| Testes e ajustes | ~16 horas | Validar em projetos reais |
| **TOTAL ESTIMADO** | **~55-60 horas** | **~7-8 dias de trabalho** |

### 6.6 Diagrama de Fluxo da Arquitetura Hibrida

```
+=================================================================+
|              ARQUITETURA HIBRIDA (PROPOSTA)                     |
+=================================================================+
|                                                                 |
|  CAMADA IDE                                                     |
|  +---------------------------------------------------------+   |
|  | .claude/commands/ (slash commands — COPIADO DO BMAD)    |   |
|  | .claude/CLAUDE.md (config minima — ~200 tokens fixos)   |   |
|  | .claude/hooks/hybrid-hook.cjs (NOVO, ~150 linhas)       |   |
|  +---------------------------------------------------------+   |
|                          |                                      |
|  CAMADA HOOK (JS REAL — ~1.045 linhas total)                   |
|  +---------------------------------------------------------+   |
|  | H0: context-tracker  -> bracket (FRESH/MOD/DEP/CRIT)   |   |
|  | H1: session-manager  -> agente ativo, workflow, step    |   |
|  | H2: star-command     -> *comando patterns               |   |
|  | formatter (simpl.)   -> <hybrid-context> ~80-300 tokens |   |
|  +---------------------------------------------------------+   |
|                          |                                      |
|  CAMADA AGENTES (FORMATO HIBRIDO — ~1.200 tokens/agente)       |
|  +---------------------------------------------------------+   |
|  | Activation (5 steps) | Rules (3 camadas consolidadas)   |   |
|  | Persona (BMAD-style) | Authority bounds (AIOS-style)    |   |
|  | Halt conditions       | MEMORY.md (cross-session)        |   |
|  | Menu (BMAD-style)     | Execution profile               |   |
|  +---------------------------------------------------------+   |
|                          |                                      |
|  CAMADA WORKFLOW ENGINE (BMAD — COPIADO)                       |
|  +---------------------------------------------------------+   |
|  | workflow.xml (234 linhas) — ENGINE UNIVERSAL            |   |
|  | Progressive disclosure (1 step JIT)                     |   |
|  | Append-only construction                                |   |
|  | Checkpoints [a/c/p/y]                                   |   |
|  | NOVO: <retry-policy> (prompt engineering)               |   |
|  | NOVO: checkpoint/resume (JSON simples)                  |   |
|  +---------------------------------------------------------+   |
|                          |                                      |
|  CAMADA CONHECIMENTO (PADRAO TEA — CSV-INDEXED)                 |
|  +---------------------------------------------------------+   |
|  | knowledge-index.csv  -> seleciona 2-5 de N fragments    |   |
|  | MEMORY.md por agente -> continuidade cross-session      |   |
|  | Session JSON         -> context awareness               |   |
|  | project-context.md   -> input para discover_inputs      |   |
|  +---------------------------------------------------------+   |
|                                                                 |
|  MODOS DE EXECUCAO                                             |
|  +---------------------------------------------------------+   |
|  | FACILITATION | HIBRIDO      | AUTONOMO                  |   |
|  | Fases 1-3    | Fase 4 compl | Fase 4 simples            |   |
|  | Humano guia  | Gates critico | Build pipeline           |   |
|  | Zero retry   | 3 tentativas  | 3 tentativas             |   |
|  +---------------------------------------------------------+   |
|                                                                 |
+=================================================================+

TOKENS POR PROMPT (estimativa):

  FRESH, sem workflow ativo:
    CLAUDE.md: ~200 + Hook context: ~80 = ~280 tokens overhead

  FRESH, agente ativo (ex: @dev):
    CLAUDE.md: ~200 + Hook: ~80 + Agente dev: ~1.200 + MEMORY.md: ~300 = ~1.780 tokens

  MODERATE, workflow ativo (@dev, step 5 de 10):
    Base: ~1.780 + Step atual: ~400 + Hook bracket full: ~150 = ~2.330 tokens

  CRITICAL (context depleted):
    Base: ~1.780 + Step: ~400 + Hook: ~300 + Handoff warning: ~200 = ~2.680 tokens

  Comparacao:
    BMAD sem agente: 0 tokens overhead
    AIOS sem agente: ~6.715 tokens overhead
    HIBRIDO sem agente: ~280 tokens overhead
    HIBRIDO com agente ativo (MODERATE): ~2.330 tokens overhead
    AIOS com agente ativo (MODERATE): ~12.990 tokens overhead
```

---

## Apendice: Decisoes de Design Justificadas

### Decisao 1: Por que nao copiar o ADE (Autonomous Development Engine) do AIOS?

O ADE do AIOS (build-orchestrator.js, autonomous-build-loop.js, subagent-dispatcher.js) totalizaria ~4.800 linhas JS adicionais. A analise do COMPARATIVE-03 mostrou que:

1. O `executeSubtask()` e um STUB — delega para executor externo ou simula sucesso
2. O `performSelfCritique()` e um STUB — retorna `{}` com comentario "In a full implementation..."
3. A "autonomia" real e `echo 'prompt' | claude --print --dangerously-skip-permissions` — spawning do Claude CLI

Para a arquitetura hibrida, o modo autonomo e implementado via instrucoes no workflow.xml ao LLM ("execute continuously, mark checkboxes only when complete"), nao via subprocesso. Isso e suficiente para 80% dos casos de uso, com ~0 linhas de JS adicionais.

O ADE completo pode ser integrado como modulo opcional para projetos que precisam de builds de 45+ minutos sem supervisao — mas e fora do escopo do framework base.

### Decisao 2: Por que consolidar guardrails em 1 arquivo em vez de 3?

O AIOS separa guardrails em: Constitution L0, authority files (.claude/rules/), e YAML do agente. Cada camada tem ~225 tokens. Com 13 agentes, isso representa ~8.775 tokens de authority files sempre presentes como system-reminder.

A consolidacao em 1 arquivo por agente (secoes `<rules>`, `<authority>`, `<halt-conditions>`) mantém a redundancia semantica (o LLM ve a mesma restricao em 3 contextos dentro do arquivo) sem o overhead de arquivos separados sempre injetados.

Dado que authority files sao carregados como system-reminder MESMO quando o agente correspondente nao esta ativo, a consolidacao elimina tokens de agentes que nao estao sendo usados.

### Decisao 3: Por que manter o workflow.xml sem reescrever?

O workflow.xml (234 linhas) e o componente mais testado e estavel do BMAD. Qualquer reescrita introduz risco de regressao. A estrategia de extensao (adicionar tags `<retry-policy>` e `<check if="checkpoint">`) e mais segura e menor em esforco.

A resistencia a reescrita do workflow.xml e consistente com a filosofia do BMAD: o LLM interpreta texto estruturado semanticamente — adicionar novas tags e menos arriscado que restruturar tags existentes.

### Decisao 4: Por que o mode=facilitation e o default?

O COMPARATIVE-03, Trade-off 1, estabeleceu que "a 'autonomia' do AIOS nao elimina drift — ela atrasa a deteccao." O loop automatico produz mais antes de o humano revisar.

Para novos projetos, o modo facilitation como default garante que o usuario entenda o que o framework esta gerando antes de confiar nele o suficiente para modo autonomo. E mais facil aumentar autonomia do que recuperar de drift acumulado.

---

*Proposta baseada em evidencias dos documentos COMPARATIVE-01, COMPARATIVE-02, COMPARATIVE-03 e engenharia reversa dos frameworks fonte. Todos os numeros de tokens sao estimativas com base na heuristica padrao de 1 token ≈ 4 caracteres.*
