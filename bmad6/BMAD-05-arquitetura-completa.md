# BMAD-05: Arquitetura Completa e Topologia do BMAD-METHOD v6

> **Framework:** BMAD-METHOD v6.0.3
> **Documento:** Sintese arquitetural completa com topologia, fluxos e analise comparativa
> **Data:** 2026-03-05
> **Fontes:** BMAD-00 a BMAD-04, analise individual de agentes, modulos TEA/CIS/BMB

---

## 1. DIAGRAMA DE TOPOLOGIA COMPLETO

```
+===========================================================================+
|                        BMAD-METHOD v6.0.3 TOPOLOGIA                       |
+===========================================================================+
|                                                                           |
|  CAMADA 1: IDE INTEGRATION                                                |
|  ========================                                                 |
|  .claude/commands/ (76 slash commands)                                    |
|  .claude/settings.local.json (permissoes do projeto)                      |
|  CLAUDE.md (projeto host, intocado pelo BMAD)                             |
|  Nenhum hook, rule, ou MCP configurado                                    |
|                                                                           |
|  CAMADA 2: ORQUESTRACAO                                                   |
|  =======================                                                  |
|  bmad-master.md (56 linhas, orquestrador)                                 |
|    +-- config.yaml (core config: user, language, output_folder)           |
|    +-- agent-manifest.csv (21 agentes registrados)                        |
|    +-- workflow-manifest.csv (51 workflows)                               |
|    +-- task-manifest.csv (7 tasks)                                        |
|    +-- bmad-help.csv (56 entradas, mapa de fases)                         |
|                                                                           |
|  CAMADA 3: ENGINE DE EXECUCAO                                             |
|  ============================                                             |
|  workflow.xml (234 linhas — o coracao do sistema)                          |
|    +-- Progressive disclosure (micro-file architecture)                   |
|    +-- Frontmatter YAML parsing (semantico, nao programatico)             |
|    +-- Tag system (action, check, ask, goto, invoke-*, template-output)   |
|    +-- Modos: normal (checkpoint interativo) / yolo (expert user)         |
|    +-- discover_inputs (FULL_LOAD / SELECTIVE_LOAD / INDEX_GUIDED)        |
|    +-- Sub-protocolos: Advanced Elicitation (50 metodos), Party Mode      |
|                                                                           |
|  CAMADA 4: AGENTES (21 personas)                                          |
|  ===============================                                          |
|                                                                           |
|  +-- Core (1):  BMad Master (orquestrador)                                |
|  |                                                                        |
|  +-- BMM (9):   Mary (Analyst), Winston (Architect), Amelia (Dev),        |
|  |              John (PM), Quinn (QA), Barry (Quick Flow),                |
|  |              Bob (SM), Paige (Tech Writer), Sally (UX Designer)        |
|  |                                                                        |
|  +-- BMB (3):   Bond (Agent Builder), Morgan (Module Builder),            |
|  |              Wendy (Workflow Builder)                                   |
|  |                                                                        |
|  +-- CIS (6):   Carson (Brainstorming), Dr. Quinn (Problem Solver),       |
|  |              Maya (Design Thinking), Victor (Innovation),              |
|  |              Caravaggio (Presentation), Sophia (Storyteller)            |
|  |                                                                        |
|  +-- TEA (1):   Murat (Test Architect) + 41 knowledge fragments          |
|  |                                                                        |
|  +-- Party-Only (5): Leonardo da Vinci, Salvador Dali,                    |
|                       Edward de Bono, Joseph Campbell, Steve Jobs         |
|                                                                           |
|  CAMADA 5: WORKFLOWS (51 registrados)                                     |
|  =====================================                                    |
|                                                                           |
|  BMM — Ciclo SDLC (4 fases + utility):                                    |
|    Fase 1 Analysis:    create-product-brief, research x3                  |
|    Fase 2 Planning:    create-prd, create-ux-design                       |
|    Fase 3 Solutioning: create-architecture, create-epics, check-readiness |
|    Fase 4 Implement:   sprint-plan, sprint-status, create-story,          |
|                        dev-story, code-review, correct-course, retro      |
|    Quick Flow:         quick-spec, quick-dev                              |
|    Utility:            document-project, generate-context, qa-e2e         |
|                                                                           |
|  TEA — Test Architecture (9 workflows):                                   |
|    teach-me, test-design, atdd, automate, test-review,                    |
|    trace, framework, ci, nfr-assess                                       |
|                                                                           |
|  CIS — Creative (4 workflows):                                            |
|    design-thinking, storytelling, innovation-strategy, problem-solving    |
|                                                                           |
|  BMB — Meta-construcao (12 workflows):                                    |
|    create/edit/validate x3 (agent, module, workflow)                      |
|    + max-parallel-validate, rework, module-brief                          |
|                                                                           |
|  Core — Utilitarios (2 workflows):                                        |
|    brainstorming, party-mode                                              |
|                                                                           |
|  CAMADA 6: TASKS STANDALONE (7)                                           |
|  ==============================                                           |
|  workflow.xml (engine), help, shard-doc, editorial-review-prose,          |
|  editorial-review-structure, review-adversarial, index-docs               |
|                                                                           |
|  CAMADA 7: DADOS E KNOWLEDGE                                              |
|  ============================                                             |
|  TEA knowledge/ (41 fragments, 683KB, ~170K tokens)                       |
|  CSVs de metodos (brain-methods 60, elicitation 50, tea-index, etc.)      |
|  Templates de output (.template.md por workflow)                          |
|  Customize.yaml (20 arquivos, todos vazios nesta instalacao)              |
|                                                                           |
|  CAMADA 8: OUTPUTS                                                        |
|  ==================                                                       |
|  _bmad-output/ (diretorio de artefatos gerados em runtime)                |
|  _memory/ (storyteller-sidecar, tech-writer-sidecar)                      |
|                                                                           |
+===========================================================================+
```

---

## 2. FLUXOS DE EXECUCAO

### Fluxo 1: Prompt Simples do Usuario (sem agente ativo)

```
Usuario digita texto livre no Claude Code
    |
    v
Claude Code processa como conversa normal
    |
    +---> BMAD NAO INTERFERE
    |     (sem rules, sem hooks, sem MCP)
    |
    v
Resposta normal do Claude Code

OVERHEAD DO BMAD: ZERO
O BMAD so e ativado quando o usuario invoca um slash command.
```

### Fluxo 2: Ativacao de Agente via Slash Command

```
Usuario: /bmad-agent-bmm-architect
    |
    v
Claude Code le .claude/commands/bmad-agent-bmm-architect.md
    |
    v
Slash command instrui: "LOAD _bmad/bmm/agents/architect.md"
    |
    v
Claude Code carrega architect.md (~3.036 bytes)
    |
    v
LLM interpreta XML embutido:
    (1) Carregar config.yaml (~100 tokens)
    (2) Aplicar persona Winston
    (3) Exibir greeting em {communication_language}
    (4) Mostrar menu numerado
    (5) PARAR e esperar input
    |
    v
Usuario seleciona item do menu (numero ou texto fuzzy)
    |
    v
Menu handler resolve: exec, workflow, action, ou inline
    |
    v
Se workflow: carregar workflow.md + workflow.xml engine
Se exec: carregar arquivo e seguir instrucoes
Se action: executar prompt inline

TOKENS POR TURNO: ~1.500-3.000 (agente + config)
```

### Fluxo 3: Execucao de Workflow com Progressive Disclosure

```
Usuario: /bmad-bmm-create-prd (ou seleciona via menu do agente)
    |
    v
Slash command instrui: carregar workflow.md do create-prd
    |
    v
workflow.md instrui: carregar workflow.xml engine
    |
    v
FASE 1 — LOAD/INITIALIZE:
    +-- Ler frontmatter YAML do workflow
    +-- Resolver config_source -> config.yaml
    +-- Resolver variaveis ({user_name}, {output_folder}, etc.)
    +-- Executar discover_inputs (se configurado)
    |       +-- Buscar documentos relevantes do projeto
    |       +-- Carregar product-brief, research, etc.
    |
    v
FASE 2 — PROCESS STEPS (progressive disclosure):
    |
    +---> Carregar step-01-init.md (APENAS este arquivo)
    |       |
    |       v
    |     Executar instrucoes do step
    |       |
    |       v
    |     <template-output> -> CHECKPOINT
    |       |
    |       v
    |     Menu interativo:
    |       [a] Advanced Elicitation (50 metodos)
    |       [c] Continue
    |       [p] Party Mode (consultar equipe)
    |       [y] YOLO (pular checkpoints futuros)
    |       |
    |       v
    |     Usuario seleciona [c] -> descarregar step-01, carregar step-02
    |       |
    |       v
    +---> Carregar step-02-define-sections.md (step anterior sai do contexto ativo)
    |       |
    |       v
    |     Executar, gerar output, CHECKPOINT
    |     ...
    |
    v
FASE 3 — COMPLETION:
    +-- Verificar steps obrigatorios executados
    +-- Gerar resumo de outputs
    +-- Apresentar resultado final

TOKENS POR TURNO: ~4.000-25.000 (engine + step + discover_inputs)
ECONOMIA VS MONOLITICO: 57-74% menos tokens por turno
```

### Fluxo 4: Party Mode Multi-Agente

```
Durante workflow, usuario seleciona [p] Party Mode
    |
    v
Carregar core/workflows/party-mode/workflow.md
    |
    v
Step 1 — Agent Loading:
    +-- Ler agent-manifest.csv (ou team CSV)
    +-- Analisar topico da discussao
    +-- Selecionar 2-3 agentes mais relevantes
    +-- Carregar persona de cada um
    |
    v
Step 2 — Discussion Orchestration:
    +-- UM UNICO LLM faz ROLEPLAY de multiplos agentes
    +-- Gera respostas in-character para cada agente
    +-- Simula cross-talk (agentes referenciam uns aos outros)
    +-- Permite "disagreements" (o LLM discorda de si mesmo)
    +-- Se agente pergunta ao USUARIO: PARAR e esperar
    +-- Se agente pergunta a OUTRO agente: responder na mesma rodada
    |
    v
Step 3 — Graceful Exit:
    +-- Palavras-chave: "exit", "goodbye", "end party", "quit"
    +-- Se invocado de parent workflow: re-ler parent, retornar ao step
    +-- Senao: encerrar sessao

NATUREZA: 100% SIMULACAO — um unico LLM, zero IPC, zero paralelismo
TOKENS: ~6.000-12.000 (workflow + personas dos agentes selecionados)
```

### Fluxo 5: TEA Knowledge Loading Seletivo

```
Usuario: /bmad-agent-tea-tea (ativar Murat)
    |
    v
Carregar tea/agents/tea.md (7.238 bytes)
    |
    v
Ativacao do Murat (11 steps):
    (1) Carregar config.yaml
    (2) Ler tea-index.csv (catalogo de 41 fragments)
    (3) NÃO carregar fragments ainda
    (4) Greeting em Portuguese
    (5) Mostrar menu (13 items)
    |
    v
Usuario seleciona "TD" (Test Design)
    |
    v
Carregar workflow test-design/workflow.md
    |
    v
Step 1 — Detect Mode (create/edit/validate)
    |
    v
Step 2 — Load Context:
    +-- Analisar topico da sessao
    +-- Consultar tea-index.csv: buscar fragments por tags relevantes
    +-- Selecionar 2-5 fragments (core + relevantes ao contexto)
    +-- Carregar APENAS esses fragments
    |
    v
Steps 3-5: Risk analysis, coverage plan, generate output

MECANISMO DE ECONOMIA:
    +-- Total da KB: 41 fragments, 683KB, ~170K tokens
    +-- Carregados por sessao: 2-5 fragments, ~30-80KB, ~8-20K tokens
    +-- ECONOMIA: ~75-90% dos tokens da KB
    +-- tea-index.csv atua como catalogo/indice, NAO como configuracao
    +-- Selecao por TAGS e TIER (core/extended/specialized)
```

### Fluxo 6: BMB Criacao de Novo Agente

```
Usuario: /bmad-bmb-create-agent (ou via Bond -> [CA])
    |
    v
Carregar bmb/workflows/agent/workflow-create-agent.md
    |
    v
8 Steps de criacao (progressive disclosure):

Step 01 — Brainstorm:
    +-- Sessao opcional de ideacao sobre o agente
    +-- Pode invocar core/brainstorming

Step 02 — Discovery:
    +-- Descoberta colaborativa de requisitos
    +-- Tipo de agente, dominio, responsabilidades

Step 03 — Sidecar & Metadata:
    +-- Precisa de memoria persistente? (sidecar)
    +-- Metadados YAML: nome, modulo, version

Step 04 — Persona:
    +-- Nome, role, identity (data de 10 data files)
    +-- communication_style (presets CSV com 61 opcoes)
    +-- Principles e quirks

Step 05 — Commands Menu:
    +-- Definir menu items (exec, workflow, action, data)
    +-- Validar paths de workflows referenciados

Step 06 — Activation:
    +-- Sequencia de ativacao (9-11 steps padrao)
    +-- Config loading, greeting, menu display

Step 07 — Build Agent:
    +-- Gerar arquivo .md final com XML embutido
    +-- Compilar persona + menu + activation + rules

Step 08 — Celebrate:
    +-- Guia de instalacao do novo agente
    +-- Registrar em agent-manifest.csv
    +-- Criar slash command em .claude/commands/

OUTPUT: Arquivo .md de agente BMAD Core compliant
TOKENS POR STEP: ~1.000-5.000 (step + data files referenciados)
TOTAL DO WORKFLOW: ~26 steps (8 create + 7 validate + 9 edit)
```

---

## 3. MAPA DE DELEGACAO ENTRE AGENTES

```
                    +------------------+
                    |   BMad Master    |
                    |  (orquestrador)  |
                    +--------+---------+
                             |
            +--------+-------+-------+--------+
            |        |       |       |        |
            v        v       v       v        v
         +------+ +------+ +-----+ +-----+ +-----+
         | BMM  | | BMB  | | TEA | | CIS | | Core|
         | (9)  | | (3)  | | (1) | | (6) | | (1) |
         +--+---+ +--+---+ +--+--+ +--+--+ +--+--+
            |        |        |        |        |
   +--------+--+     |        |        |     +--+--------+
   |  |  |  |  |     |        |        |     |           |
   v  v  v  v  v     v        v        v     v           v
  MA WA AD JP QA    BO       MU      CR   Brainstorm  Party
  ry in me oh ui    ND       RA      EA              Mode
     s  li  n  nn          T(+KB)   TI
     t  a                          VE
     o
     n

  MA = Mary (Analyst)         BO = Bond, Morgan, Wendy (Builders)
  WA = Winston (Architect)    MU = Murat (TEA + 41 KB fragments)
  AD = Amelia (Dev)           CR = Carson, Dr.Quinn, Maya, Victor,
  JP = John (PM)                   Caravaggio, Sophia
  QA = Quinn (QA)                  + 5 Party-Only personas
  + Bob (SM), Paige (TW),
    Sally (UX), Barry (QF)
```

**Regras de delegacao:**
- BMad Master roteia para agentes via menu ou fuzzy match
- Cada agente opera INDEPENDENTE (sem comunicacao entre agentes)
- Party Mode SIMULA comunicacao (mesmo LLM faz roleplay)
- Agentes NAO delegam entre si (sem agente chamando outro agente)
- Workflows podem invocar sub-workflows (invoke-workflow) e tasks (invoke-task)

---

## 4. TOKEN COST TOTAL DO FRAMEWORK

### 4.1 Custos Fixos (carregados por sessao)

| Componente | Tokens | Quando |
|------------|--------|--------|
| Slash command | ~50-100 | Sempre (instrucao de carga) |
| Agente compilado (.md) | ~800-3.500 | Ao ativar agente |
| config.yaml | ~100 | Ao ativar agente |
| workflow.xml (engine) | ~3.272 | Ao iniciar workflow |
| **OVERHEAD FIXO** | **~4.200-7.000** | **Por sessao** |

### 4.2 Custos Variaveis (por step/turno)

| Componente | Tokens | Quando |
|------------|--------|--------|
| Step file (micro-file) | ~300-2.500 | Cada step do workflow |
| discover_inputs | ~2.000-20.000 | Se workflow carrega contexto do projeto |
| Data files (CSV, templates) | ~500-5.000 | Se step referencia dados |
| TEA knowledge fragments | ~2.000-8.000 | Sessoes TEA (2-5 fragments) |
| Advanced Elicitation | ~4.200 | Se usuario seleciona [a] |
| Party Mode | ~6.000 | Se usuario seleciona [p] |

### 4.3 Custo Total por Modulo (se carregasse TUDO)

| Modulo | Tokens | % do Total | Arquivos |
|--------|--------|-----------|----------|
| core | ~46.143 | 4,5% | 27 |
| bmm | ~310.812 | 30,5% | 185 |
| bmb | ~191.725 | 18,8% | 153 |
| tea | ~393.297 | 38,6% | 228 |
| cis | ~32.498 | 3,2% | 31 |
| _config | ~42.029 | 4,1% | 28 |
| _memory | ~1.645 | 0,2% | 4 |
| **TOTAL** | **~1.018.768** | **100%** | **656** |

### 4.4 Custo REAL por Sessao (progressive disclosure)

| Cenario | Tokens Reais | % do Total |
|---------|-------------|-----------|
| Ativar agente + menu | ~1.500-4.000 | 0,1-0,4% |
| Step simples de workflow | ~4.000-7.000 | 0,4-0,7% |
| Step com discover_inputs | ~15.000-25.000 | 1,5-2,5% |
| Sessao TEA com knowledge | ~12.000-30.000 | 1,2-2,9% |
| **Pico maximo realista** | **~30.000** | **~3%** |

**Conclusao:** O BMAD contem ~1M tokens, mas uma sessao real usa no maximo ~3% disso. A economia vem de progressive disclosure + micro-files + knowledge loading seletivo.

---

## 5. O QUE TORNA O BMAD EFICIENTE

### 5.1 Token Economy (Micro-File Architecture)

O design mais importante do BMAD e a fragmentacao extrema: 656 arquivos com media de ~1.550 tokens cada. O LLM nunca carrega mais que 1-3 arquivos por turno.

| Mecanismo | Economia | Como |
|-----------|----------|------|
| Progressive Disclosure | 57-74% | Step files carregados um por vez |
| TEA Knowledge Seletivo | 75-90% | tea-index.csv seleciona 2-5 de 41 fragments |
| Micro-File Design | ~95%+ | Agente + step + config < 10K tokens vs 1M total |
| YOLO Mode | ~30-50% | Elimina checkpoints interativos |

### 5.2 XML como Linguagem de Prompt

O BMAD usa XML nao por parsing programatico, mas por eficiencia de prompt:
- Tags XML sao reconhecidas pelo LLM como estrutura hierarquica
- Mais eficiente que Markdown para instrucoes complexas (menos tokens para mesma semântica)
- Aninhamento natural para condicoes, loops, e composicao
- Diferenciacao clara entre instrucao (`<action>`) e conteudo (texto)

### 5.3 Compilation Pipeline (YAML -> MD)

Agentes sao definidos em YAML fonte e compilados em MD:
- Source: declarativo, enxuto, mantivel
- Output: prompt otimizado com XML, activation sequence, handlers
- Features auto-injetadas (fuzzy match, menu handlers, rules universais)
- Customize.yaml para personalizacao sem tocar no source

### 5.4 Trimodal Workflows

Workflows maduros suportam 3 modos em uma unica estrutura:
- `steps-c/` — Create (construir do zero)
- `steps-e/` — Edit (modificar existente)
- `steps-v/` — Validate (auditar compliance)
Reutiliza infraestrutura (templates, data, engine) entre modos.

---

## 6. O QUE FALTA NO BMAD (comparado com frameworks com codigo real)

| Lacuna | Impacto | Alternativa no BMAD |
|--------|---------|---------------------|
| **Zero codigo executavel** | Sem runtime, sem hooks JS, sem validacao programatica | Tudo depende do LLM interpretar corretamente XML semantico |
| **Sem guardrails multi-camada** | Nao ha pre/post-processing computacional | Guardrails sao regras no prompt (podem ser ignoradas pelo LLM) |
| **Sem recovery automatico** | Se o LLM erra um step, nao ha rollback | O usuario precisa corrigir manualmente |
| **Sem hooks de integracao** | Nao interage com CI/CD, git, ou APIs externas | Exceto shard-doc (unico com npx externo) |
| **Sem validacao de schema** | config.yaml nao e validado contra schema | BMB oferece validacao pos-hoc (tambem via prompt) |
| **Sem memoria cross-session** | Exceto sidecar do Storyteller e Tech Writer | Nao ha state management entre sessoes |
| **Sem autonomia real** | Amelia (Dev) e "autonoma" mas e sequencial dentro do LLM | Sem paralelismo, sem agentes independentes |
| **Party Mode e simulacao** | Um LLM faz roleplay de multiplos agentes | Sem multi-LLM, sem IPC real |
| **Condicoes nao-deterministicas** | `if="file not found"` depende da interpretacao do LLM | Pode dar resultados diferentes em execucoes diferentes |

---

## 7. O QUE O BMAD FAZ MELHOR

| Vantagem | Detalhe |
|----------|---------|
| **Token Efficiency extrema** | ~3% do total por sessao via progressive disclosure e micro-files |
| **Progressive Disclosure** | Padrao arquitetural consistente em todos os 51 workflows |
| **TEA Knowledge System** | 41 fragments com carregamento seletivo — modelo para RAG prompt-only |
| **Compilation Pipeline** | YAML source -> MD compiled com feature injection automatica |
| **21 personas ricas** | Cada agente com nome, historia, communication style, quirks |
| **XML estruturado** | Mais eficiente que Markdown para instrucoes complexas de prompt |
| **Trimodal workflows** | Create/Edit/Validate reusam infraestrutura |
| **Meta-modulo BMB** | Pode construir novos agentes e workflows dentro do proprio framework |
| **Zero config de IDE** | 76 slash commands, sem rules/hooks/MCP — instalacao limpa |
| **Checkpoint interativo** | Usuario controla ritmo via [a]/[c]/[p]/[y] em cada output |
| **Brainstorming robusto** | 60 tecnicas, 5 anti-bias mechanisms, meta de 100+ ideias |
| **Advanced Elicitation** | 50 metodos de refinamento, loop interativo em qualquer checkpoint |

---

## 8. CLASSIFICACAO FINAL DO FRAMEWORK

### 8.1 Por Tipo de Componente

| Tipo | % | Descricao |
|------|---|-----------|
| PROMPT ENGINEERING | ~86% | Instrucoes XML/MD para LLM simular comportamentos |
| DADOS/CONFIGURACAO | ~14% | CSVs, templates, config.yaml, manifests |
| CODIGO REAL | <0,01% | Apenas `npx @kayvan/markdown-tree-parser` no shard-doc.xml |

### 8.2 Por Modulo

| Modulo | Funcao | % Tokens |
|--------|--------|---------|
| TEA | Test Architecture + Knowledge Base | 38,6% |
| BMM | Ciclo SDLC completo (4 fases) | 30,5% |
| BMB | Meta-construcao de agentes/modulos | 18,8% |
| Core | Engine + orquestracao + utilitarios | 4,5% |
| CIS | Suite criativa (6 agentes) | 3,2% |
| _config | Manifestos e customizacao | 4,1% |

### 8.3 Natureza Fundamental

**O BMAD-METHOD v6 e um framework de PROMPT ENGINEERING puro.** Nao existe runtime computacional — o LLM E o runtime. As 234 linhas de workflow.xml nao sao processadas por um XML parser; sao lidas pelo LLM como texto estruturado e interpretadas semanticamente.

O sistema inteiro (~1M tokens, 656 arquivos) e um programa escrito nao em Python ou JavaScript, mas em **linguagem natural estruturada com XML**. O compilador e interpretador desse programa e o proprio Large Language Model.

A sofisticacao esta na arquitetura de informacao: micro-files, progressive disclosure, knowledge loading seletivo, trimodal workflows, e compilation pipeline — tudo desenhado para otimizar o uso do recurso mais caro do sistema: a janela de contexto do LLM.

---

## 9. METRICAS FINAIS

| Metrica | Valor |
|---------|-------|
| Versao | 6.0.3 |
| Total de arquivos | 656 |
| Total de linhas | ~112.000 |
| Total de caracteres | ~4.075.071 |
| Total de tokens (estimado) | ~1.018.768 (~1M) |
| Modulos | 5 (core, bmm, bmb, tea, cis) |
| Agentes compilados | 21 |
| Party-only personas | 5 |
| Workflows registrados | 51 |
| Tasks standalone | 7 |
| Slash commands IDE | 76 |
| Knowledge fragments (TEA) | 41 |
| Brainstorming techniques | 60 |
| Elicitation methods | 50 |
| Codigo executavel real | 1 linha (npx markdown-tree-parser) |
| Overhead fixo por sessao | ~4.200-7.000 tokens |
| Pico maximo por turno | ~30.000 tokens (~3% do total) |
| Engine central (workflow.xml) | 234 linhas |
| Tipo predominante | 86% Prompt Engineering |
