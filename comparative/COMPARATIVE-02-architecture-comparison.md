# Análise Comparativa Arquitetural: BMAD-METHOD v6 vs AIOS-Core v4

> **Documento:** COMPARATIVE-02 — Comparação Arquitetural Detalhada
> **Frameworks analisados:** BMAD-METHOD v6.0.3 (quicktask-bmad) e Synkra AIOS-Core v4.31.1 (quicktask-aios-v2)
> **Data da análise:** 2026-03-05
> **Metodologia:** Engenharia reversa com leitura exaustiva de código-fonte, configurações e documentação

---

## Resumo Executivo

BMAD e AIOS são frameworks diametralmente opostos em filosofia e implementação. O BMAD é **100% prompt engineering** — todo o comportamento emerge de texto estruturado interpretado pelo LLM. O AIOS é **híbrido** — camada de orquestração em JavaScript real (~7.000 linhas) com execução delegada ao LLM. As diferenças arquiteturais resultam em perfis de token economy, guardrails e persistência radicalmente distintos.

---

## 1. Token Economy

### 1.1 Custo Fixo de Cada Framework (presente em CADA interação)

**BMAD:**

O BMAD tem overhead fixo quase zero quando nenhum agente está ativo:

| Componente | Tokens | Quando |
|------------|--------|--------|
| CLAUDE.md do projeto host | ~0 (não gerenciado pelo BMAD) | Sempre |
| Sem rules files (.claude/rules/) | 0 | Nunca carrega |
| Sem hooks | 0 | Nunca executa |
| **OVERHEAD FIXO BMAD** | **~0 tokens** | **Fora de sessão ativa** |

Citação direta do BMAD-04: _"O BMAD não injeta permissões próprias. A integração é minimalista: o BMAD injeta apenas slash commands no .claude/commands/. Não modifica CLAUDE.md, não cria rules, não configura hooks nem MCP."_

**AIOS:**

O AIOS carrega um bloco fixo massivo em **toda interação**, independentemente de qualquer agente ou workflow ativo:

| Componente | Tokens | Mecanismo |
|------------|--------|-----------|
| CLAUDE.md | ~950 | Claude Code system-reminder |
| Rules não-authority (17 arquivos) | ~2.840 | Claude Code system-reminder |
| Rules authority files (13 agentes) | ~2.925 | Claude Code system-reminder |
| **OVERHEAD FIXO AIOS** | **~6.715 tokens** | **Sempre presente** |

Citação direta do AIOS-06: _"CENARIO MINIMO (sessão nova, sem agente): CLAUDE.md: ~950 tokens, Rules: ~6.715 tokens (se todos carregados), Synapse: ~300 tokens. TOTAL: ~7.965 tokens, % de 200K: ~4.0%"_

**Diferença crítica:** O AIOS consome ~6.700 tokens fixos por prompt mesmo sem nenhum agente ativo. O BMAD consome zero. Esta é a diferença de filosofia fundamental: AIOS injeta contexto preventivamente; BMAD carrega apenas o que é explicitamente invocado.

### 1.2 Custo por Agente Ativado

**BMAD:**

Agentes BMAD são compilados de YAML para Markdown durante a instalação. São enxutos por design:

| Agente | Bytes | Tokens |
|--------|-------|--------|
| bmad-master.md | 4.780 bytes | ~1.195 tokens |
| architect.md | ~3.036 bytes | ~759 tokens |
| dev.md (Amelia) | 5.575 bytes | ~1.394 tokens |
| analyst.md | ~2.700 bytes | ~675 tokens |
| **Média geral** | **~3.200 bytes** | **~800 tokens** |

Citação do BMAD-05: _"Tokens por turno ao ativar agente + menu: ~1.500-4.000 (agente + config)"_

**AIOS:**

Agentes AIOS são significativamente maiores, com YAML extenso, guardrails detalhados, ADE flags, seções de colaboração e guias integrados:

| Agente | Chars | Tokens |
|--------|-------|--------|
| aios-master (Orion) | ~18.500 | ~4.625 |
| architect (Aria) | ~18.800 | ~4.700 |
| qa (Quinn) | ~17.200 | ~4.300 |
| dev (Dex) | ~16.500 | ~4.125 |
| sm (River) | ~11.200 | ~2.800 |
| analyst (Atlas) | ~10.800 | ~2.700 |
| **Média** | **~15.000** | **~3.770 tokens** |

Citação do AIOS-04: _"TOTAL [12 agentes]: ~180.800 chars / 4 = ~45.200 tokens"_

**Ratio AIOS/BMAD por agente:** 3.770 / 800 = **~4,7x mais tokens por agente no AIOS**

### 1.3 Custo por Workflow em Execução

**BMAD (progressive disclosure — step ativo apenas):**

| Cenário | Tokens Reais |
|---------|-------------|
| Step simples (sem inputs) | ~4.000-7.000 |
| Step com discover_inputs | ~15.000-25.000 |
| Brainstorming step-03 | ~15.272 |
| Party Mode (discussão) | ~12.272 |

Citação do BMAD-01: _"Em execução real, o LLM NUNCA carrega tudo de uma vez. O design usa progressive disclosure — cada step é carregado sob demanda pelo micro-file architecture. Pico realista de instrução por turno: ~8.000-15.000 tokens (vs ~46.000 se carregasse tudo de uma vez)."_

**AIOS (contexto completo + overhead fixo + agente):**

| Cenário | Tokens |
|---------|--------|
| Sessão nova, sem agente | ~7.965 |
| @dev ativo, sem workflow (FRESH) | ~11.790 |
| @dev + story-dev + task (MODERATE) | ~12.990 |
| Sessão longa com keywords (DEPLETED) | ~14.065 |
| Sessão crítica + devmode (CRITICAL) | ~14.865 |

Citação do AIOS-06: _"CENARIO TÍPICO (@dev ativo, MODERATE, com workflow): TOTAL: ~12.990 tokens, % de 200K: ~6.5%"_

### 1.4 Context Window Restante para Trabalho Real (de 200K)

| Framework | Overhead por turno | Restante p/ trabalho |
|-----------|-------------------|----------------------|
| **BMAD** (sem discover_inputs) | ~4.000-7.000 tokens | **~193K-196K tokens** |
| **BMAD** (com discover_inputs) | ~15.000-25.000 tokens | **~175K-185K tokens** |
| **AIOS** (mínimo, sem agente) | ~7.965 tokens | ~192K tokens |
| **AIOS** (típico, @dev+workflow) | ~12.990 tokens | ~187K tokens |
| **AIOS** (máximo, CRITICAL) | ~14.865 tokens | **~185K tokens** |

**Conclusão do overhead de framework:** A diferença prática entre BMAD e AIOS no uso do contexto é menor do que os números brutos sugerem — ambos consomem entre 4% e 7% do contexto. A vantagem real do BMAD está na **previsibilidade**: o usuário BMAD sabe exatamente o que está carregado (apenas o que explicitamente invocou). No AIOS, os ~6.700 tokens de rules files estão sempre presentes, mesmo em conversas simples sem nenhum agente ativo.

### 1.5 Ratio AIOS/BMAD

| Dimensão | BMAD | AIOS | Ratio |
|----------|------|------|-------|
| Overhead fixo (por prompt) | ~0 tokens | ~6.715 tokens | AIOS: infinitamente mais |
| Por agente ativado | ~800 tokens | ~3.770 tokens | AIOS: **4,7x mais** |
| Workflow step típico | ~4.000-7.000 tokens | ~12.990 tokens | AIOS: **2-3x mais** |
| Pico máximo realista | ~30.000 tokens | ~14.865 tokens | BMAD: **2x mais no pico** (discover_inputs) |

O paradoxo: em sessões longas com discover_inputs ativo, o BMAD pode consumir mais contexto por turno que o AIOS. Mas no baseline (sem contexto extenso de projeto), o AIOS é consistentemente mais pesado.

---

## 2. Mecanismo de Ativação

### 2.1 BMAD: Slash Command → workflow.xml Engine → Agent.md → Progressive Disclosure

O fluxo de ativação do BMAD segue uma cadeia linear estritamente pull-based:

```
Usuário: /bmad-bmm-dev
    |
    v
Claude Code lê .claude/commands/bmad-bmm-dev.md (~50-100 tokens)
    |
    Instrução: "LOAD the FULL agent file from _bmad/bmm/agents/dev.md"
    |
    v
LLM carrega dev.md (~5.575 bytes, ~1.394 tokens)
    |
    v
LLM interpreta XML embutido (activation steps):
    Step 1: Carregar persona
    Step 2: IMMEDIATE ACTION — carregar config.yaml (~100 tokens)
    Step 3: Memorizar {user_name}
    Step 4-6: Greeting em {communication_language}
    Step 7: PARAR e ESPERAR input
    |
    v
Usuário seleciona workflow via menu (ex: /dev-story)
    |
    v
Carregar workflow.xml engine (~3.272 tokens) + workflow.yaml config
    |
    v
FASE 1 — LOAD/INITIALIZE: resolver variáveis, descobrir inputs
    |
    v
FASE 2 — PROCESS STEPS (progressive disclosure):
    Carregar step-01.md APENAS (~300-500 tokens)
    Executar, gerar output, CHECKPOINT
    Menu: [a] Advanced Elicitation | [c] Continue | [p] Party Mode | [y] YOLO
    Usuário seleciona [c] → descarregar step-01, carregar step-02
    ...
    |
    v
FASE 3 — COMPLETION: resumo de outputs
```

Citação do BMAD-01: _"O LLM nunca vê todos os steps de uma vez. Este é o princípio fundamental do design BMAD para otimizar uso de contexto."_

**Características do mecanismo BMAD:**
- Ativação é **explícita e deliberada** — o usuário decide o que carregar
- Engine workflow.xml processa tags XML via compreensão semântica do LLM (não há XML parser real)
- Condições avaliadas semanticamente: `if="file not found or not markdown"` — linguagem natural
- Checkpoints obrigatórios em cada `<template-output>` (exceto modo YOLO)
- Zero JavaScript no caminho de execução

### 2.2 AIOS: @mention → hooks/synapse-engine.cjs → L0-L7 Layers → Rules → Agent.md → Task

O fluxo de ativação do AIOS é **automático e interceptivo**:

```
Usuário digita QUALQUER prompt
    |
    v
Claude Code hooks: synapse-engine.cjs intercepta ANTES do modelo ver o prompt
    |
    v
[JavaScript real executa em <100ms]:
    context-tracker.js: calcula contextPercent e bracket
    engine.js: determina layers ativas para o bracket
    Executa L0-L7 sequencialmente com timeouts individuais:
        L0 Constitution (5ms) — ALWAYS_ON
        L1 Global (10ms) — ALWAYS_ON
        L2 Agent (15ms) — se session.active_agent.id existe
        L3 Workflow (15ms) — apenas em MODERATE/DEPLETED/CRITICAL
        L4 Task (20ms) — apenas em MODERATE/DEPLETED/CRITICAL
        L5 Squad (20ms) — apenas em MODERATE/DEPLETED/CRITICAL
        L6 Keyword (15ms) — match de keywords no prompt
        L7 Star-Command (5ms) — regex *comando no prompt
    formatter.js: monta <synapse-rules> XML com token budget
    |
    v
[Claude Code injeta automaticamente rules/*.md como system-reminder]
    24 rule files carregados independentemente do Synapse
    |
    v
Modelo recebe: CLAUDE.md + rules + <synapse-rules> + prompt do usuário
    |
    v
Usuário ativa @dev explicitamente (ex: "@dev *develop story-5")
    |
    v
Session Manager registra active_agent.id = "dev"
    |
    v
LLM carrega dev.md (~16.500 chars, ~4.125 tokens) e segue guardrails
    |
    v
Task dev-develop-story.md carregada (~task completa, não por step)
    Executa todas as instruções da task de uma vez
```

Citação do AIOS-07: _"O hook `synapse-engine.cjs` é o arquivo mais crítico — é o motor de injeção. Intercepta CADA prompt do usuário, monta contexto relevante, e injeta `<synapse-rules>` XML no prompt antes do modelo processar."_

**Características do mecanismo AIOS:**
- Ativação é **automática em cada prompt** — o hook não pode ser desligado seletivamente
- L0 e L1 são ALWAYS_ON — constituição e regras globais sempre injetadas
- L2-L6 ativam condicionalmente baseado em estado da sessão e conteúdo do prompt
- Em FRESH (início de sessão), apenas L0, L1, L2, L7 ativam — design eficiente
- JavaScript real executa com timeout de 100ms; graceful degradation em falhas

### 2.3 Qual Carrega MENOS Contexto Desnecessário?

**BMAD carrega menos contexto desnecessário.** Evidência direta:

Quando o usuário do BMAD abre o Claude Code e faz uma pergunta casual sem invocar nenhum slash command, o BMAD consome **zero tokens extras**. O framework é completamente silencioso fora de invocações explícitas.

Citação do BMAD-05, Fluxo 1: _"Usuário digita texto livre no Claude Code → Claude Code processa como conversa normal → BMAD NÃO INTERFERE (sem rules, sem hooks, sem MCP) → Resposta normal do Claude Code. OVERHEAD DO BMAD: ZERO. O BMAD só é ativado quando o usuário invoca um slash command."_

O AIOS, por contraste, injeta ~6.700 tokens de rules em **todo prompt**, mesmo em uma pergunta como "qual é a hora certa de usar índices no PostgreSQL?" sem nenhum agente ativo.

### 2.4 Qual é Mais Dinâmico?

**AIOS é significativamente mais dinâmico.** O mecanismo de brackets adapta a injeção ao estado real da sessão:

- **FRESH:** Apenas 4 layers ativas, budget de 800 tokens — contexto mínimo quando há memória recente
- **MODERATE:** Todas as 8 layers, budget de 1.500 tokens — baseline completo
- **DEPLETED:** Todas as layers + memory hints (200 tokens) — reforço preventivo
- **CRITICAL:** Todas as layers + memory hints (1.000 tokens) + handoff warning — máximo suporte

Citação do AIOS-01: _"FRESH (60-100%): Injeção enxuta. Apenas 4 layers ativas (L0 Constitution, L1 Global, L2 Agent, L7 Star-Command). Budget de 800 tokens. Filosofia: o modelo tem histórico fresco, não precisa de reforço."_

O BMAD não tem adaptação dinâmica ao desgaste do contexto. Progressive disclosure é uma solução estática — sempre carrega um step de cada vez — mas não detecta nem responde à quantidade de contexto restante.

**Veredicto por dimensão:**
- **Menos desnecessário:** BMAD vence claramente
- **Mais dinâmico:** AIOS vence claramente

---

## 3. Guardrails Architecture

### 3.1 BMAD: 1 Camada (Rules no XML do Agente)

O BMAD possui uma única camada de guardrails: as regras embutidas no XML de cada agente compilado.

Exemplo do agente Amelia (dev.md), da seção `<rules>`:
```xml
<rules>
  - Always read the COMPLETE story file before implementing
  - Execute tasks/subtasks IN ORDER as defined
  - Mark checkbox ONLY when implementation AND tests complete
  - Run full test suite - NEVER proceed with failing tests
  - NEVER lie about tests - if broken, fix or report immediately
</rules>
```

Citação do BMAD-02: _"Rules: 4 regras padrão injetadas pela compilação. O compilador injeta automaticamente via feature injection: Config loading, variable binding, greeting protocol, bmad-help, menu display, wait for input, input parsing, standard menu items (MH/CH/PM/DA), rules block."_

**Características dos guardrails BMAD:**
- Definidos em YAML source, compilados para XML no agente final
- Injetados automaticamente pelo compilation pipeline (não precisam ser escritos manualmente)
- Enforce via compreensão semântica do LLM (sem mecanismo computacional)
- Não há layers separadas — tudo vive no mesmo arquivo de agente

### 3.2 AIOS: 3 Camadas (Agente YAML + .claude/rules/authority + Constitution L0)

O AIOS implementa guardrails em três camadas sobrepostas com propósitos distintos:

**Camada 1: Constitution L0 (Sinapse Layer — JavaScript)**

```
L0ConstitutionProcessor (ALWAYS_ON, 5ms timeout)
    |-- carrega .synapse/constitution (formato KEY=VALUE)
    |-- 6 artigos com flag nonNegotiable
    |-- Injetado via <synapse-rules> em todo prompt
```

Artigos da Constituição (citados diretamente do AIOS-03):
- **Article I (NON-NEGOTIABLE):** CLI First — toda funcionalidade DEVE funcionar via CLI antes de UI
- **Article II (NON-NEGOTIABLE):** Agent Authority — apenas @devops pode executar `git push`
- **Article III (MUST):** Story-Driven Development — nenhum código sem story associada
- **Article IV (MUST):** No Invention — specs devem rastrear para requisitos existentes
- **Article V (MUST):** Quality First — lint, typecheck, test, build passam sem erros
- **Article VI (SHOULD):** Absolute Imports — usar imports com alias `@/`

**Camada 2: Authority Rules (.claude/rules/agent-*-authority.md)**

13 arquivos de autoridade específicos por agente, carregados como system-reminder pelo Claude Code em **toda sessão**:
- `agent-dev-authority.md` (~225 tokens) — BLOCKED: git push, gh pr create
- `agent-devops-authority.md` — EXCLUSIVE: git push, PRs, releases
- `agent-architect-authority.md` — EXCLUSIVE: system architecture decisions
- etc.

Citação do AIOS-01: _"Authority files (13x): ~900 chars cada, ~225 tokens cada, corresponde a L2 (por agente)."_

**Camada 3: Guardrails no Agente YAML (Prompt Engineering)**

Diretamente no arquivo do agente (dev.md de Dex), seção YAML `customization`:
```yaml
customization:
  blocking_rules:
    - "HALT: Unexpected deps not approved"
    - "HALT: Ambiguity in requirements"
    - "HALT: 3+ repeated failures on same task"
  git_restrictions:
    allowed: [git add, git commit, git status, git diff, git log]
    blocked: [git push, gh pr create, gh pr merge]
```

### 3.3 Na Prática, 3 Camadas Funciona Melhor?

**A resposta é nuançada: teoricamente sim, na prática parcialmente.**

Citação crítica do AIOS-03: _"A constituição do AIOS-Core v4 é predominantemente decorativa. Dos 6 artigos: 1 artigo (VI) tem enforcement real via ESLint. 1 artigo (V) tem enforcement parcial via tooling. 4 artigos (I, II, III, IV) dependem inteiramente do agente AI respeitar instruções textuais."_

| Artigo | Classificação | Enforcement Real |
|--------|--------------|-----------------|
| I. CLI First | Decorativo | WARN no task, sem bloqueio computacional |
| II. Agent Authority | Decorativo | Nenhum código impede @dev de fazer git push |
| III. Story-Driven | Semi-decorativo | Instrução YAML para AI verificar, não bloqueia |
| IV. No Invention | Decorativo | Verificação puramente textual |
| V. Quality First | Efetivo (parcial) | lint/test são reais, sem git hooks automáticos |
| VI. Absolute Imports | Efetivo | ESLint rule real |

O BMAD não declara uma constituição, mas seus guardrails são igualmente baseados em compreensão semântica do LLM. A diferença estrutural é que o AIOS tem **redundância intencional** — as mesmas restrições aparecem em 3 lugares (constituição, authority rules, agente YAML), o que aumenta a probabilidade de o LLM respeitar a restrição mesmo que uma das camadas seja ignorada.

**O que cada camada previne (na prática):**

| Camada | Previne | Mecanismo Real |
|--------|---------|----------------|
| Constitution L0 | Violações flagrantes (git push por @dev) | Reforço textual múltiplo |
| Authority Rules | Esquecimento entre sessões (rules sempre injetadas) | system-reminder automático |
| Agente YAML | Desvio de escopo dentro da sessão | Leitura do prompt do agente no início |

**Evidência de eficácia das 3 camadas vs 1 camada:** Não há dados de experimento controlado. O que se pode afirmar com base nos documentos é que a redundância das 3 camadas do AIOS torna mais improvável que o LLM ignore os guardrails, mas **não oferece enforcement computacional real** exceto pelos artigos V e VI.

---

## 4. Persistência e Memória

### 4.1 BMAD: Sidecar System (SHA-256 Hash, Update-Safe Merge, Per-Agent)

O BMAD implementa persistência via **sidecar files** por agente, localizados em `_bmad/_memory/`:

```
_bmad/_memory/
├── config.yaml
├── storyteller-sidecar/
│   ├── stories-told.md
│   └── story-preferences.md
└── tech-writer-sidecar/
    └── documentation-standards.md
```

Características do sistema sidecar (citadas do BMAD-00):
- **SHA-256 hash tracking:** O `files-manifest.csv` registra hashes SHA-256 de 655 arquivos para detecção de modificações
- **Update-safe merge:** Arquivos sidecar sobrevivem a atualizações do framework porque estão em `_memory/`, não em módulos
- **Per-agent:** Cada agente com necessidade de memória persistente tem seu próprio diretório sidecar
- **Escopo limitado:** Apenas 2 agentes têm sidecars implementados (Storyteller e Tech Writer)

Citação do BMAD-05: _"O que falta no BMAD: Sem memória cross-session — exceto sidecar do Storyteller e Tech Writer. Não há state management entre sessões."_

A ausência de memória cross-session é uma limitação arquitetural deliberada: o BMAD assume que o usuário é o gerenciador de contexto, fornecendo materiais relevantes via `discover_inputs` quando necessário.

### 4.2 AIOS: MEMORY.md + Synapse Sessions + Gotchas

O AIOS implementa memória em três subcamadas:

**MEMORY.md por agente:**

Cada um dos 12 agentes possui um arquivo `MEMORY.md` em seu diretório:
```
.aios-core/development/agents/dev/MEMORY.md
.aios-core/development/agents/architect/MEMORY.md
... (12 arquivos)
```

Citação do AIOS-06: _"MEMORY.md por agente (16 arquivos) — Existem mas não há mecanismo que force o LLM a lê-los antes de cada ação."_

**Synapse Sessions (.synapse/sessions/{uuid}.json):**

O Session Manager persiste estado completo de sessão em JSON com schema v2.0:
```javascript
{
  uuid: string,
  prompt_count: number,
  active_agent: { id, activated_at, activation_quality },
  active_workflow: { id, current_phase },
  active_task: { id, story, executor_type },
  context: { last_bracket, last_tokens_used, last_context_percent },
  history: { star_commands_used, domains_loaded_last, agents_activated }
}
```

Citação do AIOS-07: _"Session Manager: CRUD completo para estado de sessão persistido em `.synapse/sessions/{uuid}.json`. Features: Schema v2.0 com validação, Auto-increment de prompt_count, Deep merge de updates com dedup no histórico, Cleanup de sessões stale (> 24h)."_

**Gotchas Memory (Dex @dev):**

O agente dev (Dex) tem um sistema especializado `gotchas-memory.js` que captura lições aprendidas de falhas anteriores:

Citação do AIOS-04 sobre Dex: _"memory: canCaptureInsights=true. Scripts: recovery-tracker.js, stuck-detector.js, approach-manager.js, rollback-manager.js, build-state-manager.js, autonomous-build-loop.js, build-orchestrator.js, gotchas-memory.js, worktree-manager.js"_

**ADE Build State (BuildStateManager):**

Para execuções autônomas, o sistema persiste estado completo com checkpoints:
```
plan/build-state.json      — estado atual do build
plan/checkpoints/*.json    — snapshots com IDs únicos
plan/build-attempts.log    — log de todas as tentativas
```

### 4.3 Qual Sobrevive Melhor?

**AIOS sobrevive melhor a interrupções e crashes** — o session manager detecta sessões stale, o build-state-manager tem checkpoints com IDs únicos via `crypto.randomBytes`, e o sistema detecta builds abandonados por timestamp (> 1 hora sem atividade).

**BMAD sobrevive melhor a atualizações do framework** — o sistema de hash SHA-256 no files-manifest.csv e a separação dos sidecars em `_memory/` (fora dos módulos) garante que memórias persistentes não são sobrescritas por updates do framework.

### 4.4 Qual é Mais Útil?

Para uso interativo com humano no loop: **sidecar BMAD é mais simples e transparente** — o usuário sabe exatamente o que está na memória lendo o arquivo .md correspondente.

Para execução autônoma com retry: **session state AIOS é mais robusto** — o JSON com checkpoints permite resume de onde parou após qualquer interrupção.

---

## 5. Progressive Disclosure vs Context Injection

### 5.1 BMAD: workflow.xml Carrega 1 Step por Vez

O princípio de progressive disclosure é o design mais importante do BMAD. O workflow.xml é o interpretador universal que garante que o LLM nunca veja mais de um step de uma vez.

Citação do BMAD-01, seção 2.5: _"O LLM nunca vê todos os steps de uma vez. Este é o princípio fundamental do design BMAD para otimizar uso de contexto. Mecanismo: Workflow principal lista os steps como referências a arquivos. Em cada turno, o LLM carrega APENAS o step atual. Ao completar um step, carrega o próximo arquivo. Steps anteriores saem do contexto ativo (ficam no histórico da conversa)."_

**Impacto quantificado no workflow Brainstorming (caso extremo):**

| Abordagem | Tokens por turno | % do total |
|-----------|-----------------|-----------|
| Monolítica (tudo junto) | ~22.824 | 100% |
| Progressive disclosure | ~6.000-10.000 | ~26-44% |

Economia: **57-74% de redução no uso de contexto por turno**

**Mecanismo de enforcement de sequência:**

O workflow.xml contém mandatos explícitos no código-fonte:
- `"Always read COMPLETE files"`
- `"Execute ALL steps IN EXACT ORDER"`
- `"NEVER skip a step"`

Tags `<critical>` marcam steps que não podem ser pulados nem no modo YOLO.

Checkpoints interativos (`<template-output>`) forçam o LLM a parar e aguardar decisão humana:
```
[a] Advanced Elicitation — 50 métodos de refinamento
[c] Continue — aceitar e prosseguir
[p] Party Mode — consultar equipe de agentes
[y] YOLO — pular checkpoints futuros
```

### 5.2 AIOS: Synapse Injeta Regras Completas, Agente Carrega Task Inteiro

O AIOS usa uma estratégia oposta: contexto completo injetado preventivamente em cada prompt.

Citação do AIOS-06: _"AIOS não usa — carrega task inteiro vs BMAD: mostra apenas step atual (~150 linhas vs ~5.000 potenciais, economia de ~90%)."_

Quando um agente AIOS executa uma task como `dev-develop-story.md`, o arquivo inteiro é carregado — não step a step. A task contém todas as instruções:

```yaml
# dev-develop-story.md (exemplo de estrutura)
steps:
  - name: Read Story
  - name: Validate Story
  - name: Implement Tasks
  - name: Run Tests
  - name: CodeRabbit Self-Healing
  - name: Update Story Status
```

O LLM vê todos os steps simultaneamente e decide sequência internamente. Não há checkpoint externo forçado entre steps.

**Mecanismo de enforcement da sequência no AIOS:**

Os guardrails do agente dev (Dex) incluem regras de ordem:
```yaml
develop-story:
  order-of-execution:
    - "BLOCKING: HALT if deps not approved"
    - "Follow task order: implement, test, validate, checkbox, repeat"
```

A Synapse injeta regras de workflow via L3:
```
[ACTIVE WORKFLOW: story-dev]
  PHASE: in_development
  RULES:
    0. Follow task order: implement, test, validate, checkbox, repeat
    1. Update File List in story for every created/modified/deleted file
```

### 5.3 Qual Previne Melhor que o LLM Pule Steps?

**BMAD previne melhor via mecanismo estrutural**, não via instrução.

A diferença fundamental: no BMAD, o step seguinte **fisicamente não existe no contexto** do LLM até que o step atual seja concluído. É impossível pular para o step 3 sem completar o step 2, porque o arquivo do step 3 simplesmente não foi carregado. É prevenção por **indisponibilidade de informação**, não por regra textual.

No AIOS, todos os steps da task estão visíveis simultaneamente. O LLM pode tecnicamente pular steps se a instrução textual não for suficientemente forte, ou se o contexto da conversa induzir a um atalho.

Citação do BMAD-05: _"Condicões não-determinísticas: `if='file not found'` depende da interpretação do LLM. Pode dar resultados diferentes em execuções diferentes."_ — Este é o ponto fraco do BMAD: condicionais são semânticos. Mas a mecânica de carregamento sequencial de arquivos é determinística.

**Evidência adicional do AIOS-06 sobre o custo do contexto total:**

_"Progressive disclosure: Não usa — carrega task inteiro. BMAD: Sim — mostra apenas step atual (~150 linhas vs ~5.000 potenciais, economia de ~90%)."_

A economia de 90% de tokens por turno do BMAD é consequência direta do progressive disclosure. O AIOS troca essa economia por maior autonomia (o LLM pode planejar com visão completa) e maior dinamismo (Synapse adapta contexto ao estado da sessão).

---

## 6. Customização

### 6.1 BMAD: customize.yaml + Compilation Pipeline

O BMAD separa a definição do comportamento da implementação via pipeline de compilação:

**Fluxo de customização:**
```
YAML fonte (agent-manifest.csv) + customize.yaml
        |
        v
Compilador BMAD (npm / instalador)
        |
        v
Agente compilado .md (XML embutido, pronto para uso)
```

Citação do BMAD-02, seção 7.1: _"Campos opcionais [do customize.yaml]: agent.metadata.name (replace), persona (replace inteiro), critical_actions (append), memories (append), menu (append), prompts (append)."_

O customize.yaml permite ao usuário:
- Renomear o agente sem tocar no source
- Substituir a persona inteira (replace, não patch)
- Adicionar ações críticas (append — não sobrescreve defaults)
- Injetar memórias persistentes (append)
- Adicionar itens de menu customizados (append)
- Definir prompts customizados (append)

**Estado atual do projeto QuickTask-BMAD:**

Citação do BMAD-02: _"Todos os 12 customize.yaml vazios (908 bytes idênticos). Instalação vanilla."_

O pipeline de compilação oferece customização **não-destrutiva** — o customize.yaml é sempre mergeado sobre os defaults, nunca substitui. Se o framework for atualizado, o customize.yaml é reaplicado sobre a nova versão base.

**Limitação:** A compilação acontece em install-time via `npx bmad-method`. Para aplicar customizações, é necessário recompilar. Não há hot-reload.

### 6.2 AIOS: Editar .md Direto + config-resolver.js

O AIOS não tem pipeline de compilação. Os agentes são editados diretamente:

```
.aios-core/development/agents/dev/dev.md  ← Editar diretamente
        |
        Claude Code lê em runtime
        |
        Nenhuma compilação necessária
```

Citação do AIOS-00: _"Extensão do framework: config-resolver.js + core/config/schemas/*.schema.json para validação de configuração."_

O `config-resolver.js` é o ponto central de configuração:
- `config-loader.js` — carrega configurações de múltiplas fontes
- `config-cache.js` — cache de configurações para performance
- `merge-utils.js` — merge de configs por camada (framework, project, user, local)
- `env-interpolator.js` — substituição de variáveis de ambiente

Schemas de validação: 4 arquivos `.schema.json` (framework-config, local-config, project-config, user-config) validam configurações em load-time.

**Vantagem do AIOS:** Edições diretas no .md do agente são imediatamente efetivas na próxima sessão. Não há recompilação.

**Desvantagem do AIOS:** Edições diretas podem sobrescrever regras fundamentais acidentalmente. O sistema de 3 camadas de guardrails ajuda, mas uma edição descuidada no arquivo do agente pode contornar as regras das camadas superiores.

### 6.3 Qual é Mais Manutenível?

**Para projetos estáveis com customização controlada: BMAD vence.**

O pipeline de compilação cria uma separação clara entre "definição de comportamento" (customize.yaml — de responsabilidade do usuário) e "implementação do framework" (arquivos compilados — de responsabilidade do BMAD). Atualizações do framework não destroem customizações.

**Para desenvolvimento ativo do framework em si: AIOS vence.**

Editar diretamente os .md dos agentes é mais rápido e não requer recompilação. O config-resolver.js oferece resolução em camadas que permite overrides por ambiente (framework → project → user → local).

**Evidência do custo de manutenção do AIOS:**

O AIOS tem arquivos marcados explicitamente como DEPRECATED (agent-context.md, ativation-runtime.js, workflow-state-manager.js, po-sync-story-to-clickup.md), indicando que a manutenção de um framework com ~470 arquivos JS mais ~180 .md resulta em acúmulo de dívida técnica. O BMAD, com arquivos .md como fonte de verdade e compilação gerenciada pelo instalador, tem menor superfície de manutenção.

---

## 7. Diagrama Comparativo de Arquitetura

```
+==============================================================+
|                  BMAD-METHOD v6.0.3                          |
+==============================================================+
|  IDE LAYER                                                   |
|  .claude/commands/ (76 slash commands)                       |
|  ZERO hooks, ZERO rules, ZERO MCP                           |
|  ─────────────────────────────────────                       |
|  ORQUESTRAÇÃO                                                |
|  bmad-master.md (56 linhas) — interpreta XML                 |
|  config.yaml — user_name, language, output_folder            |
|  agent-manifest.csv, workflow-manifest.csv                   |
|  ─────────────────────────────────────                       |
|  ENGINE (PROMPT ENGINEERING)                                 |
|  workflow.xml (234 linhas) — LLM simula state machine        |
|  Tags: <action> <check> <ask> <goto> <invoke-workflow>       |
|  Progressive disclosure: 1 step de cada vez                  |
|  Checkpoints interativos [a/c/p/y]                          |
|  ─────────────────────────────────────                       |
|  AGENTES (21 personas compiladas)                            |
|  Tamanho: ~800 tokens médio                                  |
|  Guardrails: 1 camada (XML no agente)                        |
|  ─────────────────────────────────────                       |
|  WORKFLOWS (51 registrados, 171 arquivos BMM)                |
|  Format: step-file (Fases 1-3) + inline XML (Fase 4)         |
|  ─────────────────────────────────────                       |
|  RUNTIME                                                     |
|  JavaScript: 0 linhas (exceto 1 invocação npx externa)       |
|  O LLM É o runtime                                          |
+==============================================================+

+==============================================================+
|                  AIOS-Core v4.31.1                           |
+==============================================================+
|  IDE LAYER                                                   |
|  .claude/CLAUDE.md (~950 tokens fixos)                       |
|  .claude/rules/ (24 arquivos, ~5.765 tokens fixos)           |
|  .claude/settings.json (hooks configurados)                  |
|  ─────────────────────────────────────                       |
|  HOOK LAYER (JavaScript Real)                                |
|  synapse-engine.cjs — intercepta CADA prompt                 |
|  context-tracker.js — calcula bracket (FRESH/MOD/DEP/CRIT)  |
|  engine.js — pipeline L0-L7, timeout 100ms                   |
|  formatter.js — monta <synapse-rules> XML                    |
|  session-manager.js — persiste estado em JSON                |
|  ─────────────────────────────────────                       |
|  SYNAPSE LAYERS (L0-L7)                                      |
|  L0 Constitution (ALWAYS_ON) — 6 artigos                     |
|  L1 Global (ALWAYS_ON) — coding standards                    |
|  L2 Agent — regras do agente ativo                           |
|  L3 Workflow — fase atual do workflow                        |
|  L4 Task — contexto da task ativa                            |
|  L5 Squad — regras de squads instalados                      |
|  L6 Keyword — match contextual de keywords                   |
|  L7 Star-Command — regex *comando                            |
|  ─────────────────────────────────────                       |
|  AGENTES (12 personas, YAML extenso)                         |
|  Tamanho: ~3.770 tokens médio                                |
|  Guardrails: 3 camadas (agente + authority + constitution)    |
|  ─────────────────────────────────────                       |
|  TASKS (~145 arquivos, carregamento completo)                |
|  ─────────────────────────────────────                       |
|  ADE — Autonomous Development Engine (JavaScript)            |
|  BuildOrchestrator (1.055 linhas) — pipeline 8 fases         |
|  AutonomousBuildLoop (1.067 linhas) — retry + timeout        |
|  BuildStateManager (1.530 linhas) — JSON + checkpoints       |
|  MasterOrchestrator (1.543 linhas) — state machine 5 estados |
|  RecoveryHandler (721 linhas) — 5 estratégias                |
|  BobOrchestrator (1.032 linhas) — decision tree              |
|  ─────────────────────────────────────                       |
|  RUNTIME                                                     |
|  JavaScript: ~7.000+ linhas funcionais                       |
|  Execução real via: claude --print --dangerously-skip-perms   |
+==============================================================+
```

---

## 8. Tabela Comparativa Final

| Dimensão | BMAD v6.0.3 | AIOS v4.31.1 | Vencedor |
|----------|-------------|--------------|----------|
| **Overhead fixo por prompt** | ~0 tokens | ~6.715 tokens | BMAD |
| **Tokens por agente** | ~800 tokens | ~3.770 tokens | BMAD |
| **Progressive disclosure** | Sim (1 step/turno) | Não (task completa) | BMAD |
| **Dinamismo de contexto** | Não (sempre igual) | Sim (brackets adaptativos) | AIOS |
| **Guardrails enforcement real** | Parcial (1 artigo via ESLint externo) | Parcial (2 artigos via lint/ESLint) | Empate |
| **Camadas de guardrail** | 1 camada | 3 camadas (redundância) | AIOS (estruturalmente) |
| **Persistência de sessão** | Frontmatter + 2 sidecars | JSON sessions + checkpoints | AIOS |
| **Recovery automático** | Nenhum | 5 estratégias (RecoveryHandler) | AIOS |
| **Autonomia de execução** | Não (requer input humano) | Parcial (retry automatizado) | AIOS |
| **JavaScript executável** | 0 linhas | ~7.000+ linhas | AIOS (mais poderoso) |
| **Manutenibilidade** | Alta (compile pipeline) | Média (470+ arquivos JS) | BMAD |
| **Token economy (pico)** | ~30K (discover_inputs) | ~14.865 (máximo) | AIOS (melhor no pico) |
| **Prevenção de pular steps** | Estrutural (arquivo não existe) | Textual (regra no prompt) | BMAD |
| **Multi-IDE** | Sim (Claude, Cursor, Windsurf, Roo) | Não (Claude Code apenas) | BMAD |
| **Custo total do framework** | ~1M tokens (656 arquivos, ~86% prompt eng.) | ~470+ arquivos (~60% código JS + 40% prompts) | Cada um otimiza diferente |

---

## 9. Conclusão Técnica

BMAD e AIOS representam duas respostas arquiteturais legítimas para o mesmo problema: como guiar um LLM através de um processo complexo de desenvolvimento de software.

**A filosofia BMAD** é: _o LLM é o runtime_. Todo comportamento emerge de prompt engineering sofisticado. A eficiência vem de design de informação preciso: micro-files, progressive disclosure, knowledge seletivo. O usuário humano é um participante ativo que aprova cada checkpoint.

**A filosofia AIOS** é: _JavaScript é o runtime de orquestração, o LLM é o worker_. O sistema automatiza ao máximo, persiste estado, e tenta se recuperar de falhas sem intervenção humana. O usuário pode ser mais passivo, confiando na infraestrutura de retry.

Nenhuma filosofia é superior em absoluto. A escolha depende do contexto:
- **BMAD é superior para:** qualidade colaborativa, token economy em sessões curtas, multi-IDE, facilitation de processo com checkpoints humanos
- **AIOS é superior para:** execução autônoma, recovery de falhas, tracking de estado cross-session, contexto adaptativo ao desgaste da janela

O dado mais revelador da análise: ambos os frameworks, no final, dependem do mesmo mecanismo — o LLM interpretando texto. O ADE do AIOS, sua principal diferenciação, executa via `echo 'prompt' | claude --print`. A "autonomia" é um loop JavaScript que chama o mesmo LLM que o BMAD usa, só que sem parar para pedir aprovação humana.

---

*Análise baseada em engenharia reversa completa dos arquivos fonte: `_bmad/` (BMAD v6.0.3) e `.aios-core/` + `.claude/` (AIOS v4.31.1). Todos os números de tokens são estimativas com base na heurística padrão de 1 token ≈ 4 caracteres.*
