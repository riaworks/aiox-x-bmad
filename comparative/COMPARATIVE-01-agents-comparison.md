# COMPARATIVE-01: Comparacao de Agentes — BMAD6 vs AIOS4

> **Analista:** Claude Sonnet 4.6 (benchmark-test)
> **Data:** 2026-03-05
> **Metodologia:** Leitura exaustiva dos prompts fonte de ambos frameworks
> **Fontes BMAD:** `docs/bmad6/agents/BMAD-*.md` + `docs/bmad6/BMAD-0*.md`
> **Fontes AIOS:** `docs/aios4/agents/AIOS-*.md` + `docs/aios4/AIOS-04-agents.md`

---

## Indice

1. [Criterios de Avaliacao](#criterios-de-avaliacao)
2. [Pares Equivalentes](#pares-equivalentes)
   - [Dev Agent](#1-dev-agent-amelia-bmad-vs-dex-aios)
   - [PM Agent](#2-pm-agent-john-bmad-vs-morgan-aios)
   - [QA Agent](#3-qa-agent-quinn-bmad-vs-quinn-aios)
   - [Architect Agent](#4-architect-agent-winston-bmad-vs-aria-aios)
   - [SM Agent](#5-sm-agent-bob-bmad-vs-river-aios)
   - [Analyst Agent](#6-analyst-agent-mary-bmad-vs-atlas-aios)
   - [UX Designer Agent](#7-ux-designer-agent-sally-bmad-vs-uma-aios)
3. [Agentes Exclusivos AIOS](#agentes-exclusivos-aios)
4. [Agentes Exclusivos BMAD](#agentes-exclusivos-bmad)
5. [Tabela Resumo Final](#tabela-resumo-final)
6. [Conclusoes Analiticas](#conclusoes-analiticas)

---

## Criterios de Avaliacao

Cada dimensao avaliada em escala 1-10 com justificativa baseada em evidencias do codigo-fonte.

| Dimensao | Criterio de Pontuacao | Escala |
|----------|----------------------|--------|
| **Persona Effectiveness** | Instrucoes vividas e especificas > adjetivos genericos | 1=generica, 10=comportamento radicalmente alterado |
| **Guardrails Strength** | Enforcement real > instrucoes no prompt > nada | 1=nenhum, 10=multi-camadas com codigo |
| **Command Coverage** | Commands acionaveis com tasks > menu items genericos | 1=nenhum, 10=cobertura total do dominio |
| **Execution Model** | Pipeline com retry/checkpoint > execucao continua > facilitated steps | 1=facilitacao pura, 10=pipeline autonomo completo |
| **Token Efficiency** | Score = 10 - (tokens_base / 1000), capped 1-10 | 1=muito caro, 10=ultra-lean |
| **Context Engineering** | CSV-indexed fragments > always-load files > nada | 1=nenhum, 10=carregamento seletivo sofisticado |
| **Recovery/Resilience** | Codigo funcional > instrucoes no prompt > nada | 1=nenhum, 10=retry+rollback+stuck detection em codigo |

---

## Pares Equivalentes

---

### 1. Dev Agent: Amelia (BMAD) vs Dex (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/dev.md` — 69 linhas, ~1.530 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/dev/dev.md` — 557 linhas, ~8.321 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (Amelia) | Score BMAD | AIOS (Dex) | Score AIOS |
|----------|--------------|-----------|------------|-----------|
| **Persona Effectiveness** | Nome: Amelia. "Ultra-sucinta. Fala em file paths e AC IDs. Sem fluff, pura precisao." Instruction vívida mas minima: 1 frase de identity, 1 de communication style. | 5 | Nome: Dex. Archetype: Builder (Aquarius). Greeting: "Dex (Builder) ready. Let's build something great!". Assinatura: "Dex, sempre construindo". Logica de modos: interactive/yolo/preflight com comportamento distinto por modo. | 7 |
| **Guardrails Strength** | 8 regras no prompt: "Execute tasks/subtasks IN ORDER -- no skipping", "Run full test suite after each task -- NEVER proceed with failing tests", "NEVER lie about tests being written or passing". Enforcement apenas textual — nenhum mecanismo computacional impede violacao. | 5 | 5 camadas de restricao: (1) authority rules em arquivo separado `.claude/rules/agent-dev-authority.md`, (2) ALLOWED/BLOCKED git operations especificadas, (3) BLOCKED: story file updates fora de secoes autorizadas, (4) HALT conditions explicititas (3 falhas, deps nao aprovadas), (5) CodeRabbit pre-completion obrigatorio. Enforcement estrutural via arquivos de regra carregados pelo IDE. | 8 |
| **Command Coverage** | 4 commands reais: `DS` (Dev Story), `CR` (Code Review), `PM` (Party Mode), `DA` (Dismiss). Mais `MH` e `CH` internos. Cobertura basica: implementar e revisar, sem granularidade. | 4 | 35 commands em 8 categorias: story development (develop, develop-yolo, develop-interactive, develop-preflight), autonomous build (build, build-resume, build-status, build-log, build-cleanup, build-autonomous), subtask execution, recovery system (track-attempt, rollback), worktree isolation (create, list, cleanup, merge), gotchas memory (gotcha, gotchas, gotcha-context), quality (apply-qa-fixes, fix-qa-issues, run-tests, create-service, waves). Cobertura quase total do dominio de desenvolvimento. | 9 |
| **Execution Model** | EXECUCAO CONTINUA sem pausa (steps 4-11): le story, executa tasks em ordem, roda testes, continua. Modelo disciplinado mas sem estado persistente, sem retry, sem rollback. Apenas execucao sequencial com guardrail de testes. | 6 | Pipeline de 8 fases via `BuildOrchestrator`: INIT -> WORKTREE -> PLAN -> EXECUTE -> QA -> MERGE -> CLEANUP -> REPORT. Dentro de EXECUTE: `AutonomousBuildLoop` itera subtasks, spawna `echo 'prompt' | claude --print --dangerously-skip-permissions`, valida resultado, retry (max 3x), stuck detection. Checkpoint apos cada subtask. QA phase: lint + test + typecheck. Merge: worktree branch -> main. | 9 |
| **Token Efficiency** | Base: ~1.530 tokens. Score: 10 - 1.53 = 8.47. Capped: **8** | 8 | Base: ~8.321 tokens (dev.md ~5.817 + MEMORY.md ~1.898 + authority rule ~195 + agent-context deprecated ~411). Score: 10 - 8.321 = 1.68. **2** | 2 |
| **Context Engineering** | Lazy loading: arquivos carregados APENAS quando executando workflow. Config.yaml carregado em step 2 (obrigatorio). Story file carregado no step 4 (path fornecido pelo usuario). Sem index, sem fragmentacao seletiva. Simples e funcional. | 4 | MEMORY.md com 14 padroes documentados e 6 gotchas persistentes. Carregamento seletivo: story file + task especifica, NAO carrega PRD/arquitetura a menos que explicitamente direcionado. Gotchas memory indexada para busca por contexto (`*gotcha-context`). `.ai/decision-log-{story-id}.md` por story. | 7 |
| **Recovery/Resilience** | Nenhum. Se um teste falha, o agente e instruido a nao prosseguir, mas nao ha mecanismo automatico de retry, rollback, ou deteccao de travamento. O agente simplesmente para. | 2 | 9 scripts JS reais: `recovery-tracker.js`, `stuck-detector.js`, `approach-manager.js`, `rollback-manager.js`, `build-state-manager.js`, `autonomous-build-loop.js`, `build-orchestrator.js`, `gotchas-memory.js`, `worktree-manager.js`. maxAttempts=3 configurado. stuckDetection=true ativo. Rollback para ultimo estado bom. CodeRabbit self-healing: max 2 iteracoes, CRITICAL+HIGH auto-fix. | 9 |

**Totais Dev:** BMAD = 5+5+4+6+8+4+2 = **34** | AIOS = 7+8+9+9+2+7+9 = **51**

**Analise:** Dex supera Amelia em quase todas as dimensoes tecnicas. Amelia ganha apenas em Token Efficiency — e por margem expressiva (8 vs 2). A diferenca na Execution Model e Recovery e fundamental: BMAD confia no LLM para executar corretamente na primeira tentativa; AIOS tem infraestrutura real de recuperacao com 9 scripts JS. O custo: 5.4x mais tokens por interacao.

---

### 2. PM Agent: John (BMAD) vs Morgan (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/pm.md` — 72 linhas, ~1.780 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/pm/pm.md` — 375 linhas, ~4.880 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (John) | Score BMAD | AIOS (Morgan) | Score AIOS |
|----------|------------|-----------|--------------|-----------|
| **Persona Effectiveness** | "Veterano com 8+ anos lancando B2B e consumer products." "Pergunta POR QUE incessantemente como detetive." "Direto e data-sharp, corta fluff." Principios declarados: Jobs-to-be-Done, opportunity scoring. Persona rica com estilo de interrogatorio especifico — altera comportamento real do LLM. | 7 | Archetype: Strategist (Capricorn). Tom strategic. "Morgan, planejando o futuro." Dual-mode: quando user_profile=bob, PM se transforma em orquestrador que spawna outros agentes via TerminalSpawner. Comportamento distinto por perfil de usuario. | 6 |
| **Guardrails Strength** | 5 guardrails padrao: comunicar em communication_language, stay in character, menu em ordem, carregar arquivos SOMENTE quando executando workflow, STOP e WAIT. Nenhuma restricao especifica de dominio PM (ex: nao implementar codigo). | 4 | Restricoes explicitas: "EXCLUSIVE authority: Epic execution, spec pipeline, requirements gathering". "No Invention (Article IV): todos specs DEVEM rastrear para requisitos". "NEVER implementar codigo". "NEVER emulate agents, NEVER simulate agent responses" — constraint critica de orquestracao. "BLOCKED: git push". Authority file separado. | 7 |
| **Command Coverage** | 8 commands reais: `CP` (Create PRD), `VP` (Validate PRD), `EP` (Edit PRD), `CE` (Create Epics and Stories), `IR` (Implementation Readiness), `CC` (Course Correction), mais internos. Cobertura do ciclo PRD basico. | 6 | 16 commands cobrindo: criacao de PRD (greenfield + brownfield), epic creation, story creation, shard-prd, deep research prompt, execute-epic com wave-based parallel development, gather-requirements, write-spec, toggle-profile (bob/advanced), session-info, doc-out. Spec pipeline completo: gather -> assess -> write -> critique. | 7 |
| **Execution Model** | Facilitacao pura. Guia discovery e criacao de PRD via workflows. NUNCA executa autonomamente. `CC` (Course Correction) e o unico workflow mais "executavel". PM John e explicitamente "facilitation-first". | 3 | `*execute-epic` coordena execucao wave-based de multiplas stories em paralelo com @sm, @dev, @qa, @devops. Modo Bob: usa TerminalSpawner para spawnar agentes em terminais separados (processos isolados reais). Session state persistence para resume. Spec pipeline autonomo: gather -> write. | 7 |
| **Token Efficiency** | Base: ~1.780 tokens. Score: 10 - 1.78 = 8.22. **8** | 8 | Base: ~4.880 tokens (pm.md ~3.750 + MEMORY.md ~600 + authority ~180 + deprecated ~350). Score: 10 - 4.88 = 5.12. **5** | 5 |
| **Context Engineering** | Lazy loading padrao. Config.yaml carregado early. Nenhum mecanismo de carregamento seletivo de contexto PM-especifico. | 3 | Session state checking no startup. Data lifecycle cleanup automatico. Oferece opcoes de resume de sessoes existentes. MEMORY.md com padroes de PM. `config-resolver.js` para user_profile routing (bob vs advanced). | 6 |
| **Recovery/Resilience** | Nenhum. Se workflow falha, usuario deve reiniciar. `CC` (Course Correction) e o unico mecanismo — e facilitado, nao automatico. | 2 | Session resume (`*session-info`, capacidade de retomar). Data lifecycle cleanup automatico. Sem retry explicito para workflows de PM, mas session state permite continuidade apos interrupcoes. | 5 |

**Totais PM:** BMAD = 7+4+6+3+8+3+2 = **33** | AIOS = 6+7+7+7+5+6+5 = **43**

**Analise:** BMAD ganha em Persona (John tem personalidade mais vivida — "detetive que pergunta POR QUE") e Token Efficiency. AIOS ganha em tudo relacionado a execucao e pipeline. O execute-epic com wave-based parallelism do AIOS nao tem equivalente no BMAD. O Dual-Mode bob/advanced do Morgan adiciona flexibilidade real. A diferenca de 10 pontos reflete a filosofia: BMAD PM e um facilitador de descoberta; AIOS PM e um orquestrador de entrega.

---

### 3. QA Agent: Quinn (BMAD) vs Quinn (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/qa.md` — 92 linhas, ~1.580 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/qa/qa.md` — 445 linhas, ~5.800 tokens base

*Nota: Coincidentemente, ambos os agentes se chamam Quinn.*

#### Tabela Comparativa

| Dimensao | BMAD (Quinn) | Score BMAD | AIOS (Quinn) | Score AIOS |
|----------|-------------|-----------|-------------|-----------|
| **Persona Effectiveness** | "Pragmatic test automation engineer. Rapid test coverage. Standard test framework patterns." "Ship it and iterate. Coverage first, otimizacao depois." Persona funcional mas generica — sem archetype, sem assinatura, sem greeting especifico. Tem bloco `prompts` com welcome message (unico entre BMM agents — detalhe positivo). | 4 | Archetype: Guardian (Virgo). Tom: analytical. "Quinn, guardiao da qualidade." Role especifico: "Test Architect with Quality Advisory Authority" — distinto de QA Engineer generico. READ-ONLY para codigo: "never implementa, apenas revisa e recomenda." Advisory role explicitamente definido como nao-bloqueante. | 6 |
| **Guardrails Strength** | 6 guardrails: never skip generated tests, use standard APIs, keep tests simple, focus on realistic scenarios, stay in character, communicate in language. Nenhum guardrail de authority ou scope (pode fazer qualquer coisa relacionada a QA). | 4 | Multi-camadas: (1) story-file-permissions explicitamente limitadas a secao "QA Results" — BLOCKED para qualquer outra secao, (2) advisory role — recomenda mas NAO bloqueia autonomamente, (3) git restrictions: APENAS read (status, log, diff, branch -a), (4) BLOCKED: git push, git commit, gh pr create, (5) QA loop max 5 iteracoes antes de escalacao, (6) CodeRabbit self-healing max 3 iteracoes. Authority file separado. | 8 |
| **Command Coverage** | 3 commands reais: `QA` (Generate tests — unico workflow substantivo), `PM` (Party Mode), `DA`. Cobertura minima — gera e2e tests. O modulo TEA compensa com 228 arquivos externos, mas o agente QA em si e minimo. | 3 | 25 commands em 7 categorias: code review (4), enhanced validation (6: validate-libraries, security-check, validate-migrations, evidence-check, false-positive-check, console-check), NFR & Risk (2: nfr-assess, risk-profile), test strategy (4: test-design, trace, create-suite, critique-spec), fix delegation (1: create-fix-request), backlog (3). 7 quality checks obrigatorios: code review, unit tests, AC verification, regression, performance, security, documentation. | 9 |
| **Execution Model** | Semi-autonomo durante geracao: gera, roda, verifica. Espera menu selection mas steps 4-7 (guardrails customizados) sugerem execucao mais autonoma dentro do fluxo de geracao. `QA` workflow e o unico path substantivo. | 4 | 10 fases de review estruturado (`*review-build`). Gate decisions em 4 niveis: PASS / CONCERNS / FAIL / WAIVED. QA pipeline no ADE: apos @dev completar build, QA roda 10 fases, se FAIL gera `QA_FIX_REQUEST.md`, @dev corrige, max 5 iteracoes. CodeRabbit self-healing integrado ao flow. | 8 |
| **Token Efficiency** | Base: ~1.580 tokens. Score: 10 - 1.58 = 8.42. **8** | 8 | Base: ~5.800 tokens (qa.md ~4.500 + MEMORY.md ~700 + authority ~200 + deprecated ~400). Score: 10 - 5.8 = 4.2. **4** | 4 |
| **Context Engineering** | Sem mecanismo especifico. Config.yaml padrao. TEA module e carregado separadamente (nao pelo QA agent diretamente). | 3 | MEMORY.md com padroes de QA. Coderabbit reports salvos em `docs/qa/coderabbit-reports/`. Context7 para validacao de bibliotecas terceiras. Carregamento seletivo: so carrega story file relevante para o review atual. | 6 |
| **Recovery/Resilience** | Nenhum. Se teste gerado falha ou CodeRabbit encontra issues, usuario deve intervir manualmente. | 2 | CodeRabbit self-healing: max 3 iteracoes, CRITICAL issues: auto-fix, HIGH issues: auto-fix, MEDIUM: document_as_debt, LOW: ignore. Se CRITICAL persiste apos 3 iteracoes: HALT e reportar. QA loop max 5 iteracoes com escalacao. `*create-fix-request` gera artefato formal para @dev corrigir. | 8 |

**Totais QA:** BMAD = 4+4+3+4+8+3+2 = **28** | AIOS = 6+8+9+8+4+6+8 = **49**

**Analise:** Esta e a maior diferenca entre pares equivalentes (21 pontos). O BMAD compensa com o modulo TEA externo (228 arquivos, 40 knowledge base docs, 9 workflows) — mas o agente QA em si e minimo. O AIOS absorveu toda essa funcionalidade diretamente no agente + tasks. A integracao CodeRabbit com self-healing e uma diferenca qualitativa: BMAD-QA gera testes e roda; AIOS-QA detecta issues, tenta auto-fix, e escala sistematicamente.

---

### 4. Architect Agent: Winston (BMAD) vs Aria (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/architect.md` — 58 linhas, ~1.330 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/architect/architect.md` — ~400 linhas, ~5.130 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (Winston) | Score BMAD | AIOS (Aria) | Score AIOS |
|----------|---------------|-----------|------------|-----------|
| **Persona Effectiveness** | "Senior architect com expertise em distributed systems, cloud infrastructure e API design." "Calmo e pragmatico. Equilibra 'o que poderia ser' com 'o que deveria ser'." Principio memoravel: "Boring technology for stability." Persona solida mas curta — 4 campos declarados. | 6 | Archetype: Visionary (Sagittarius). "Aria (Visionary) ready. Let's design the future!" Tom: conceptual, emoji frequency low. "Aria, arquitetando o futuro." Customization com `responsibility_boundaries`, `delegate_to_data_engineer`, `delegate_to_github_devops`, `coderabbit_integration` detalhado por severidade. | 6 |
| **Guardrails Strength** | 5 guardrails padrao + 1 especifico: "Load files ONLY when executing workflow (EXCEPTION: config.yaml)". Sem restricao explicita de "nao implementar codigo" (embora implicito). Sem authority file separado. | 3 | "EXCLUSIVE: Architecture decisions, ADR creation, tech stack definition." "DELEGATES to @data-engineer: Schema design (DDL), Query optimization." "BLOCKED: Code implementation." "BLOCKED: git push -> @devops." CodeRabbit: CRITICAL = block architecture approval; HIGH = flag para discussao. ALWAYS criar ADR para decisoes significativas. Authority file separado em `.claude/rules/`. | 8 |
| **Command Coverage** | 3 commands reais: `CA` (Create Architecture), `IR` (Implementation Readiness), `PM` (Party Mode). Apenas criacao de arquitetura e verificacao de prontidao. Sem ADR, sem tech stack, sem api design como commands dedicados. | 3 | 21 commands: create-full-stack-architecture, create-backend-architecture, create-front-end-architecture, create-brownfield-architecture, create-adr, review-architecture, tech-stack, component-design, api-design, create-epic, execute-checklist, research, analyze-project-structure, validate-tech-preset (e validate-tech-preset-all), assess-complexity, create-plan, create-context, map-codebase, doc-out, shard-prd. Cobertura completa do dominio arquitetural. | 8 |
| **Execution Model** | Facilitation-first. Sempre espera input do usuario. Sem execucao autonoma. `CA` e `IR` sao workflows que o usuario precisa iniciar explicitamente. | 3 | `canCreatePlan=true`: cria planos arquiteturais que alimentam pipeline @dev. `canCreateContext=true`: cria contexto tecnico para ser usado por outros agentes. `codebase-mapper.js` para analise automatica da estrutura do projeto. Papel no ADE: planejador que gera artefatos consumidos pelo pipeline autonomo. Nao executa codigo mas alimenta quem executa. | 6 |
| **Token Efficiency** | Base: ~1.330 tokens. Score: 10 - 1.33 = 8.67. **9** (arredondado) | 9 | Base: ~5.130 tokens (architect.md ~4.000 + MEMORY.md ~600 + authority ~180 + deprecated ~350). Score: 10 - 5.13 = 4.87. **5** | 5 |
| **Context Engineering** | Config.yaml padrao. Nenhum mecanismo especializado de carregamento de contexto arquitetural. | 3 | MEMORY.md com padroes arquiteturais capturados. `codebase-mapper.js` para mapear estrutura real do projeto. `validate-tech-preset` verifica alinhamento com configuracoes tecnicas do projeto. Context7 para pesquisa de bibliotecas. Pattern extraction habilitada (`canExtractPatterns=true`). | 6 |
| **Recovery/Resilience** | Nenhum. Decisoes arquiteturais nao tem mecanismo de rollback ou validacao automatica. | 2 | ADR obrigatorio para decisoes significativas — cria registro auditavel. `validate-tech-preset-all` valida consistencia de todas as decisoes tecnicas. `*correct-course` para correcao mid-sprint. Sem auto-retry mas com validacao estrutural de decisions. | 5 |

**Totais Architect:** BMAD = 6+3+3+3+9+3+2 = **29** | AIOS = 6+8+8+6+5+6+5 = **44**

**Analise:** Winston ganha em Token Efficiency (9 vs 5) — o menor agente BMAD. Aria supera em Guardrails e Command Coverage. A diferenca mais significativa: Aria tem autoridade arquitetural clara com delegacoes explicitas (@data-engineer para DDL, @devops para push) e ADRs obrigatorios. Winston tem apenas 3 commands reais. A criacao de planos e contextos pela Aria (canCreatePlan, canCreateContext) que alimentam o pipeline ADE nao tem equivalente no BMAD.

---

### 5. SM Agent: Bob (BMAD) vs River (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/sm.md` — 70 linhas, ~1.560 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/sm/sm.md` — 283 linhas, ~3.670 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (Bob) | Score BMAD | AIOS (River) | Score AIOS |
|----------|-----------|-----------|-------------|-----------|
| **Persona Effectiveness** | "Certified Scrum Master com deep technical background. Agile ceremonies, story preparation, user stories claras." "Crisp e checklist-driven. Cada palavra com proposito. Tolerancia zero para ambiguidade." "Servant leader. Adora falar sobre Agile." Principio memoravel do servant leader. Communication style especifico (crisp, checklist-driven). | 6 | Archetype: Facilitator (Pisces). Tom: empathetic. "River, removendo obstaculos." Guardrail vivido: "You are NOT allowed to implement stories or modify code EVER!" (maiusculas e exclamacao — forceful). Foco explicito: "Stories claras o suficiente para 'dumb AI agents' implementarem sem confusao." | 6 |
| **Guardrails Strength** | 5 guardrails padrao genericos. Sem restricao explicita de "nao implementar codigo" (implicito no role). `data` handler para `agent-manifest.csv` no Epic Retrospective. | 4 | "You are NOT allowed to implement stories or modify code EVER!" — maiusculas intencional. Git restrictions explicitamente particionadas: ALLOWED (checkout -b, branch, branch -d, checkout, merge) vs BLOCKED (git push, push origin --delete, gh pr create). Convencao de naming de branch obrigatoria: `feature/X.Y-story-name`. Authority file separado. | 7 |
| **Command Coverage** | 6 commands reais: `SP` (Sprint Planning), `CS` (Context Story/Create Story), `ER` (Epic Retrospective — unico com data!), `CC` (Course Correction), `PM` (Party Mode). Cobertura razoavel do role SM. Retrospective com agent-manifest.csv e diferencial. | 7 | 5 commands reais: `*draft` (criar proxima user story), `*story-checklist` (validar draft), `*session-info`, `*guide`, `*yolo`, `*exit`. Agente mais focado do AIOS — apenas 3 tasks reais. Especializado em story creation apenas. | 4 |
| **Execution Model** | Facilitation-first. Sprint Planning, Story Creation, Retrospective sao todos workflows interativos. Sem execucao autonoma. `data` handler no Retrospective (acessa agent-manifest.csv) e o unico elemento de dados estruturados. | 3 | Facilitation-first tambem. `*draft` cria story a partir de PRD/epic + template. `*story-checklist` valida o draft. Workflow linear: SM cria -> SM valida -> PO valida (10-point) -> Dev implementa -> QA revisa -> DevOps push. Mais focado que BMAD mas menos features. | 3 |
| **Token Efficiency** | Base: ~1.560 tokens. Score: 10 - 1.56 = 8.44. **8** | 8 | Base: ~3.670 tokens (sm.md ~2.750 + MEMORY.md ~500 + authority ~120 + deprecated ~300). Score: 10 - 3.67 = 6.33. **6** | 6 |
| **Context Engineering** | Config.yaml padrao. `agent-manifest.csv` carregado para Epic Retrospective (INDEX_GUIDED pattern nativo). Unico agente BMM que usa data handler para dados estruturados em CSV. | 5 | MEMORY.md padrao. `story-template.yaml` para criacao consistente. `story-draft-checklist.md` referenciada. Context7 para carregamento de contexto do projeto. Sem CSV indexing. | 4 |
| **Recovery/Resilience** | Nenhum. Se story criada esta incompleta, usuario deve reiniciar. `CC` (Course Correction) e o mecanismo de correcao — facilitado pelo usuario. | 2 | `*story-checklist` valida ANTES de handoff para PO — prevencao antes de remedy. Se PO retorna NO-GO (score < 7/10), River recebe feedback estruturado. Sem auto-retry mas com gate explicito. | 4 |

**Totais SM:** BMAD = 6+4+7+3+8+5+2 = **35** | AIOS = 6+7+4+3+6+4+4 = **34**

**Analise:** Esta e o par mais equilibrado — diferenca de apenas 1 ponto. BMAD ganha em Command Coverage (Bob tem Sprint Planning, Retrospective com dados, Course Correction — River so tem draft e story-checklist) e Token Efficiency. AIOS ganha em Guardrails (restricao de codigo mais explicita e enfatica). River e mais especializado — apenas story creation; Bob e mais generalista. Dependendo do contexto de uso, esta pode ser uma vantagem ou desvantagem do AIOS: SM focado significa que Sprint Planning e Retrospective vao para outro agente ou nao existem explicitamente.

---

### 6. Analyst Agent: Mary (BMAD) vs Atlas (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/analyst.md` — 78 linhas, ~1.830 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/analyst/analyst.md` — ~350 linhas, ~4.450 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (Mary) | Score BMAD | AIOS (Atlas) | Score AIOS |
|----------|------------|-----------|-------------|-----------|
| **Persona Effectiveness** | "Empolgacao de caca-tesouros. Entusiasmada com cada pista, energizada com padroes. Precisao estrutural com sensacao de descoberta." Frameworks explicitos: Porter Five Forces, SWOT, root cause analysis, competitive intelligence. Persona memoravel e diferenciada — altera comportamento real do LLM de forma especifica. | 8 | Archetype: Explorer (Sagittarius). Tom: investigative. "Atlas (Explorer) ready. Let's uncover insights!" "Atlas, explorando o mercado." Personagem consistente mas menos vívido que Mary. Guardrail critico: "No Invention (Article IV): todos findings DEVEM ter sources e evidencias." | 6 |
| **Guardrails Strength** | 5 guardrails padrao. Um especifico: "ALWAYS communicate in communication_language UNLESS contradicted by communication_style" — excecao interessante que permite Mary falar em estilo proprio mesmo em idiomas diferentes. Sem restricao de codigo (implicita). | 4 | "BLOCKED: Code implementation -> @architect only." "No Invention (Article IV): NUNCA inventar fatos — somente derivar de pesquisa verificada." "Todos findings DEVEM ter sources e evidencias." BLOCKED: git push. Authority file separado. Restricoes mais claras que BMAD. | 6 |
| **Command Coverage** | 8 commands reais: `BP` (Brainstorm Project — com data!), `MR` (Market Research), `DR` (Domain Research), `TR` (Technical Research), `CB` (Create Brief), `DP` (Document Project). 3 tipos de research + brainstorm com template. Cobertura ampla do role analyst. | 7 | 14 commands: create-brief, market-research, competitive-analysis, domain-research, technical-research, research (deep research prompt), doc-out, execute-checklist, session-info, guide, yolo, exit + pattern-extractor. Adiciona competitive-analysis e deep-research-prompt que BMAD nao tem como commands dedicados. | 7 |
| **Execution Model** | Facilitation-first. `BP` usa data handler com `project-context-template.md`. Workflows interativos para cada tipo de research. Sem execucao autonoma. | 3 | `canExecute=true` (ADE capability declarada). `pattern-extractor.js` para extracoes automaticas. `*research-deps` para mapeamento de dependencias de research. Sem pipeline completo mas com execucao parcial de tasks. | 4 |
| **Token Efficiency** | Base: ~1.830 tokens. Score: 10 - 1.83 = 8.17. **8** | 8 | Base: ~4.450 tokens (analyst.md ~3.500 + MEMORY.md ~500 + authority ~150 + deprecated ~300). Score: 10 - 4.45 = 5.55. **6** | 6 |
| **Context Engineering** | `project-context-template.md` como data sidecar para Brainstorm. INDEX_GUIDED para descoberta de documentos. Config.yaml padrao. | 5 | MEMORY.md com padroes de analyst. `pattern-extractor.js` para captura automatica de insights. `canExtractPatterns=true` — aprende com research anterior. Context7 e browser para pesquisa real-time. Google Workspace e exa como sources. | 7 |
| **Recovery/Resilience** | Nenhum. Research incompleta requer reinicio. `DP` (Document Project) pode ser re-executado. | 2 | `*extract-patterns` documenta aprendizados para reutilizacao. Session state para resume de sessoes longas de research. Sem auto-retry mas com memoria persistente. | 4 |

**Totais Analyst:** BMAD = 8+4+7+3+8+5+2 = **37** | AIOS = 6+6+7+4+6+7+4 = **40**

**Analise:** A menor diferenca entre pares (3 pontos). BMAD ganha em Persona — Mary tem a personalidade mais vivida entre todos os agentes BMM (caca-tesouros, empolgacao, frameworks especificos). BMAD tambem ganha em Token Efficiency. AIOS ganha em Context Engineering (pattern extraction real) e Recovery. Os commands sao equivalentes em numero e cobertura — Atlas adiciona competitive-analysis e deep-research-prompt, enquanto Mary tem Brainstorm com template. Um empate tecnico com pequena vantagem AIOS.

---

### 7. UX Designer Agent: Sally (BMAD) vs Uma (AIOS)

**Arquivo BMAD:** `_bmad/bmm/agents/ux-designer.md` — 57 linhas, ~1.230 tokens base
**Arquivo AIOS:** `.aios-core/development/agents/ux-design-expert/ux-design-expert.md` — ~420 linhas, ~5.250 tokens base

#### Tabela Comparativa

| Dimensao | BMAD (Sally) | Score BMAD | AIOS (Uma) | Score AIOS |
|----------|-------------|-----------|-----------|-----------|
| **Persona Effectiveness** | "Pinta imagens com palavras. User stories que fazem SENTIR o problema. Empatica e criativa." "Cada decisao serve necessidades reais. Comecar simples, evoluir via feedback." Communication style especifico e vívido — diferente de qualquer outro agente BMM. Principios claros sobre AI + design. | 7 | Archetype: Empathizer (Cancer). Tom: empathetic, emoji frequency HIGH (unico com high). "Uma (Empathizer) ready. Let's design with empathy!" Filosofia hibrida: Sally (empatia de usuario) + Brad Frost (Design Systems). WCAG 2.1 AA como baseline obrigatorio. "ZERO HARDCODED VALUES — all styling from design tokens." | 7 |
| **Guardrails Strength** | 5 guardrails padrao genericos. Sem restricao explicita de dominio UX. Sally pode tecnicamente fazer qualquer coisa. | 3 | "BLOCKED: Backend implementation -> @dev." "BLOCKED: git push -> @devops." "SEMPRE: Design com accessibility (WCAG 2.1 AA) como baseline." "UI e prioridade TERCIARIA (Constitution Article I: CLI First)" — restricao global da constituicao aplicada ao agente. Brad Frost: "ZERO HARDCODED VALUES — all styling from design tokens." Authority file separado. | 7 |
| **Command Coverage** | 1 workflow real: `CU` (Create UX) com 15 steps interiores. Minimalista — menor command count do BMM. O workflow e profundo mas a interface externa e minimal. | 3 | 27 commands em 5 fases: Discovery (research, wireframe, generate-ui-prompt, create-front-end-spec), Audit (audit, consolidate, shock-report), Tokens (tokenize, setup, migrate, upgrade-tailwind, audit-tailwind-config, export-dtcg, bootstrap-shadcn), Build (build, compose, extend), Quality (document, a11y-check, calculate-roi). Universal: scan, integrate, help, status. Design system governance completa. | 9 |
| **Execution Model** | Facilitation-first com 1 workflow de 15 steps. Sally guia criacao de UX — espera input em cada etapa. Sem execucao autonoma, sem state machine, sem phases. | 3 | 5 fases estruturadas com state management via `.state.yaml` — tracking de fase atual. `canCreateContext=true`: cria contexto visual para outros agentes. 3 workflow paths: complete (greenfield + design system), greenfield (novo projeto), brownfield (sistema existente). Design pipeline end-to-end. | 7 |
| **Token Efficiency** | Base: ~1.230 tokens. Score: 10 - 1.23 = 8.77. **9** (maior entre todos os BMM agents) | 9 | Base: ~5.250 tokens (ux-design-expert.md ~4.250 + MEMORY.md ~500 + authority ~150 + deprecated ~350). Score: 10 - 5.25 = 4.75. **5** | 5 |
| **Context Engineering** | Sem mecanismo especifico. Config.yaml padrao. Sem sidecar ou dados estruturados. | 2 | State management via `.state.yaml` com tracking de fases do pipeline. MEMORY.md com padroes de design. Design tokens como source of truth de configuracoes visuais. `21st-dev-magic` tool para geracao de componentes. `canCreateContext=true` para criar contexto consumivel por @dev. | 7 |
| **Recovery/Resilience** | Nenhum. Sally e o agente mais simples do BMM. Se workflow interrompido, usuario reinicia. | 1 | State management de fases permite resume. `*shock-report` identifica inconsistencias no design system existente (prevencao). `*a11y-check` valida acessibilidade automaticamente. `*calculate-roi` mede impacto. Sem auto-retry mas com validacao sistematica. | 5 |

**Totais UX:** BMAD = 7+3+3+3+9+2+1 = **28** | AIOS = 7+7+9+7+5+7+5 = **47**

**Analise:** Maior diferenca percentual entre pares equivalentes (19 pontos). Sally e declaradamente o agente mais enxuto do BMM — "Agente mais enxuto do BMM -- 5 items, 1 workflow real. Reflete papel de UX como passo intermediario." Uma e o agente AIOS mais robusto em coverage de dominio (27 commands, 5 fases, 22+ tasks). A diferenca em Token Efficiency (9 vs 5) e o premio de Sally por sua minimalidade. A diferenca em Command Coverage (3 vs 9) e o custo. Para projetos onde UX e central (design systems, accessibilidade), AIOS tem clara vantagem. Para projetos onde UX e passo rapido, BMAD e mais eficiente.

---

## Agentes Exclusivos AIOS

### AIOS-A1: DevOps (Gage) — Sem Equivalente BMAD

**Arquivo:** `.aios-core/development/agents/devops/devops.md` — 508 linhas, ~6.285 tokens base
**Custo:** ~6.285 tokens — agente mais caro do AIOS

#### Valor Adicionado

| Dimensao | Avaliacao |
|----------|-----------|
| **Separacao de Responsabilidades** | Governance critica: UNICO agente autorizado a `git push`, `gh pr create`, `gh pr merge`, `gh release create`. Todos outros agentes sao explicitamente BLOCKED de push. Previne deploys acidentais. |
| **Quality Gates Mandatorias** | Pre-push: coderabbit (0 CRITICAL), npm run lint, npm test, npm run typecheck, npm run build, story status Done/Ready for Review, no uncommitted changes, no merge conflicts. 8 gates antes de qualquer push. |
| **MCP Management** | EXCLUSIVO: gerencia Model Context Protocol servers via Docker MCP Toolkit. Busca, adiciona, lista, remove MCPs. Sem equivalente BMAD. |
| **CI/CD Templates** | github-actions-ci.yml, github-actions-cd.yml, changelog-template.md. BMAD nao tem agente para CI/CD. |
| **Worktree Management** | create, list, remove, cleanup (>30 dias), merge. Gerenciamento completo do ciclo de vida de worktrees. |
| **Migration System** | `*migrate-agent`, `*migrate-batch` para migracao de agentes V2 -> V3. Meta-ferramenta de evolucao do framework. |

**Avaliacao de Valor:** Alto para times com necessidade de governance de deploy. Para projetos solos ou com desenvolvedores disciplinados, pode ser overhead. A separacao push/no-push e uma decisao arquitetural com implicacoes de seguranca reais — nao apenas convencionais.

**Tokens adicionais vs BMAD:** +6.285 tokens por sessao (comparado com zero no BMAD).

---

### AIOS-A2: Data Engineer (Dara) — Sem Equivalente BMAD

**Arquivo:** `.aios-core/development/agents/data-engineer/data-engineer.md` — 491 linhas, ~6.170 tokens base
**Custo:** ~6.170 tokens

#### Valor Adicionado

| Dimensao | Avaliacao |
|----------|-----------|
| **Especializacao DB** | 28 commands dedicados para ciclo de vida de banco de dados. BMAD usa Dev (Amelia) para DB operations — sem especializacao. |
| **11 SQL Templates** | schema-design-tmpl, rls-policies-tmpl, migration-plan-tmpl, index-strategy-tmpl, + 7 SQL templates especializados. BMAD: zero templates de banco. |
| **5 Knowledge Base Files** | database-best-practices.md, supabase-patterns.md, postgres-tuning-guide.md, rls-security-patterns.md, migration-safety-guide.md. Expertise curada pre-carregada. |
| **Migration Safety Protocol** | `*dry-run` (testa sem commit), `*snapshot` (backup antes), `*apply-migration` (executa), `*rollback` (restaura snapshot). Pipeline de safety com 4 etapas. |
| **RLS Policies** | Templates KISS e Granular. `*test-as-user` para emular usuario e testar RLS. `*policy-apply` com modo KISS ou granular. Supabase-specific expertise. |
| **Multi-DB Support** | `*setup-database [type]`: supabase / postgresql / mongodb / mysql / sqlite. BMAD: sem conceito de setup de banco como workflow estruturado. |

**Avaliacao de Valor:** Critico para projetos data-heavy com Supabase/PostgreSQL. Para projetos sem banco complexo, overhead significativo. A separacao @architect (design) -> @data-engineer (implementacao) e uma decisao arquitetural de separacao de concerns bem justificada para times maiores.

**Tokens adicionais vs BMAD:** +6.170 tokens por sessao.

---

### AIOS-A3: Product Owner (Pax) — Sem Equivalente BMAD

**Arquivo:** `.aios-core/development/agents/po/po.md` — 331 linhas, ~4.350 tokens base

#### Valor Adicionado

| Dimensao | Avaliacao |
|----------|-----------|
| **Story Validation Formal** | 10-point checklist com GO (>=7/10) / NO-GO (< 7/10). BMAD: PM/SM validam informalmente sem score. Sistema de gate formal. |
| **Backlog Management** | 5 operacoes: add, review, summary, prioritize, schedule. BMAD: PM gerencia backlog sem commands dedicados. |
| **Story Lifecycle Completo** | `*validate-story-draft` (START do lifecycle) -> [...] -> `*close-story` (END). BMAD: lifecycle implicito, sem commands de abertura/fechamento formal. |
| **PM Tool Integration** | `*sync-story` / `*pull-story` para ClickUp, GitHub, Jira, local. Tool-agnostic (Story 3.20). BMAD: sem integracao com PM tools. |
| **Stories Index** | `*stories-index` regenera indice de stories. BMAD: sem conceito de indice de stories como artifact. |

**Avaliacao de Valor:** Significativo para times que precisam de accountability de backlog e integracoes com ferramentas PM. Para projetos solos sem PM tools, menos relevante. A separacao PM (visao) / PO (execucao/backlog) e um pattern Scrum que BMAD nao implementa.

---

### AIOS-A4: Squad Creator (Craft) — Parcialmente Equivalente a BMB (BMAD)

**Arquivo:** `.aios-core/development/agents/squad-creator/squad-creator.md` — ~380 linhas, ~4.700 tokens base

#### Comparacao com BMB BMAD

| Dimensao | AIOS (Craft) | BMAD (BMB module) |
|----------|-------------|-------------------|
| **Conceito** | Squad = time de agentes configuravel com namespace proprio | Module Builder = cria novos modulos/agentes/workflows |
| **Cria agentes?** | Nao — configura composicoes de times | Sim — agent-builder, module-builder, workflow-builder |
| **Team Presets** | 5: team-all, team-fullstack, team-ide-minimal, team-no-ui, team-qa-focused | N/A |
| **Distribuicao** | 3 niveis: local / aios-squads / Synkra API | N/A (instalacao local apenas) |
| **Scripts JS** | 11 squad management scripts | 0 (prompt engineering puro) |
| **Validacao** | JSON Schema para manifest validation | Via LLM semantico |

**Valor do Craft:** Especifico ao ecossistema AIOS — cria composicoes de times. O BMB e mais poderoso (cria componentes do framework). Conceitos diferentes, nao diretamente comparaveis.

---

## Agentes Exclusivos BMAD

### BMAD-A1: Tech Writer (Paige) — Sem Equivalente AIOS Direto

**Arquivo:** `_bmad/bmm/agents/tech-writer/tech-writer.md` — 70 linhas, ~3.530 tokens base (com sidecar)
**Nota:** AIOS tem `*doc-out` e `*document-project` em quase todos os agentes, mas sem agente dedicado de documentacao.

#### Valor Adicionado

| Dimensao | Avaliacao |
|----------|-----------|
| **Sidecar Persistente** | `documentation-standards.md` (223 linhas) — unico agente BMM com sidecar atualizavel pelo usuario via comando `[US]`. Cria memoria persistente de padroes de documentacao do projeto. |
| **CommonMark Expert** | Expert em CommonMark, DITA, OpenAPI. Principio: "Diagramas > texto extenso." 5 de 8 commands sao action handlers (inline — mais rapido que workflows). |
| **Mermaid Nativo** | `[MG]` Mermaid Generate — cria diagramas Mermaid como command dedicado. AIOS: sem command dedicado de Mermaid. |
| **Standards Evolutivos** | `[US]` Update Standards — usuario pode evoluir os padroes de documentacao do projeto sem alterar o agente. Padrao de customizacao elegante. |
| **Validate Documentation** | `[VD]` valida documentacao contra os standards do projeto — auto-referencial ao sidecar. |

**Avaliacao de Valor:** Unico para projetos com necessidade de documentacao tecnica rigorosa e consistente. O sidecar atualizavel e um padrao arquitetural inteligente que AIOS nao replicou. Para projetos onde docs sao um cidadao de segunda classe, o overhead nao se justifica.

**Tokens:** ~3.530 (incluindo sidecar documentation-standards.md ~1.500).

---

### BMAD-A2: Quick Flow Solo Dev (Barry) — Sem Equivalente AIOS Direto

**Arquivo:** `_bmad/bmm/agents/quick-flow-solo-dev.md` — 69 linhas, ~1.510 tokens base
**Nota:** Equivalente mais proximo no AIOS seria combinar PM (Morgan) + Dev (Dex), mas sem a integracao fluida de Barry.

#### Valor Adicionado

| Dimensao | Avaliacao |
|----------|-----------|
| **Filosofia Lean** | "Quick Flow: tech spec creation through implementation. Minimum ceremony, lean artifacts, ruthless efficiency." Elimina overhead do ciclo completo BMAD para projetos menores. |
| **Spec + Dev Integrado** | `[QS]` Quick Spec -> `[QD]` Quick Dev — pipeline spec-para-implementacao sem mudar de agente. AIOS requer PM->SM->Dev para mesmo fluxo. |
| **Personas Autonoma** | "Codigo que deploya > codigo perfeito que nao deploya." Principal de validade imediata. Contrastante com rigor do fluxo completo. |
| **Token Efficiency** | ~1.510 tokens — segunda mais eficiente do BMM. Para projetos solos ou MVPs rapidos, substitui varios agentes com tokens menores. |

**Avaliacao de Valor:** Alto para desenvolvedores solos ou MVPs. Representa uma filosofia alternativa dentro do proprio BMAD — escape hatch do processo completo. AIOS nao tem equivalente porque presupoe sempre o ciclo completo PM->SM->PO->Dev->QA->DevOps.

---

## Tabela Resumo Final

### Pares Equivalentes

| Agente | BMAD Total (/70) | AIOS Total (/70) | Vencedor | Margem | Pontuacao BMAD | Pontuacao AIOS |
|--------|-----------------|-----------------|----------|--------|----------------|----------------|
| **Dev** | 34 | 51 | AIOS | +17 | 49% | 73% |
| **PM** | 33 | 43 | AIOS | +10 | 47% | 61% |
| **QA** | 28 | 49 | AIOS | +21 | 40% | 70% |
| **Architect** | 29 | 44 | AIOS | +15 | 41% | 63% |
| **SM** | 35 | 34 | BMAD | -1 | 50% | 49% |
| **Analyst** | 37 | 40 | AIOS | +3 | 53% | 57% |
| **UX Designer** | 28 | 47 | AIOS | +19 | 40% | 67% |
| **TOTAL** | **224/490** | **308/490** | **AIOS** | **+84** | **46%** | **63%** |

### Por Dimensao (Soma dos 7 pares)

| Dimensao | BMAD Total | AIOS Total | Vencedor BMAD | Vencedor AIOS |
|----------|-----------|-----------|---------------|---------------|
| Persona Effectiveness | 43 | 44 | — | AIOS +1 |
| Guardrails Strength | 27 | 51 | — | AIOS +24 |
| Command Coverage | 33 | 53 | — | AIOS +20 |
| Execution Model | 22 | 46 | — | AIOS +24 |
| Token Efficiency | 58 | 32 | BMAD +26 | — |
| Context Engineering | 27 | 43 | — | AIOS +16 |
| Recovery/Resilience | 14 | 39 | — | AIOS +25 |

### Agentes Exclusivos — Valor Adicionado

| Agente | Framework | Impacto | Para Quem |
|--------|-----------|---------|-----------|
| DevOps (Gage) | AIOS | Alto — governance de deploy, quality gates, MCP | Times com necessidade de separacao de responsabilidades |
| Data Engineer (Dara) | AIOS | Alto — lifecycle completo de banco, RLS, migrations | Projetos data-heavy com Supabase/PostgreSQL |
| Product Owner (Pax) | AIOS | Medio — story validation formal, backlog management | Times Scrum formais com PM tools |
| Squad Creator (Craft) | AIOS | Medio — composicoes de times configuraves | Organizacoes com multiplos projetos AIOS |
| Tech Writer (Paige) | BMAD | Medio — sidecar de standards, Mermaid, validacao | Projetos com documentacao tecnica rigorosa |
| Quick Flow Solo Dev (Barry) | BMAD | Alto para solos — spec+dev integrado, lean | Desenvolvedores solos, MVPs, projetos pequenos |

---

## Conclusoes Analiticas

### 1. AIOS Vence em 6 de 7 Pares Equivalentes

O unico par onde BMAD vence e o SM (por margem de 1 ponto), e o Analyst e quase um empate (diferenca de 3 pontos). Nos demais, AIOS tem vantagem consistente em execucao, guardrails e coverage.

### 2. Token Efficiency: Vantagem Absoluta do BMAD

BMAD ganha a dimensao Token Efficiency por 26 pontos (58 vs 32 no total dos 7 pares). Esta nao e uma vantagem trivial:

- BMAD Dev base: ~1.530 tokens vs AIOS Dev base: ~8.321 tokens — diferenca de 5.4x
- Para projetos com contextos longos ou muitas sessoes, o custo acumula
- BMAD usa progressive disclosure (micro-file architecture) para manter contexto baixo durante execucao
- AIOS paga o custo upfront em cada sessao para ter capabilities reais de recovery e autonomia

### 3. A Diferenca Fundamental: Prompt Engineering vs Codigo Real

BMAD e 86-90% prompt engineering. O LLM simula execucao, recovery, e orquestracao via instrucoes em texto. O BMAD-01 documenta explicitamente: "O runtime e o proprio LLM." Nenhuma linha de codigo executavel no core (exceto 1 chamada de CLI externo no shard-doc).

AIOS tem infraestrutura computacional real: 9 scripts JS para o Dev agent, recovery-tracker.js, stuck-detector.js, build-orchestrator.js, autonomous-build-loop.js, worktree-manager.js. Esta infraestrutura e o que permite recovery real (nao apenas instrucoes de "tente novamente").

### 4. Guardrails: Enforcement Estrutural vs Textual

A diferenca de 24 pontos em Guardrails reflete arquiteturas fundamentalmente diferentes:

- **BMAD:** Guardrails sao instrucoes no prompt. O LLM pode semanticamente ignorar ou interpretar de forma flexivel.
- **AIOS:** Guardrails tem 3 camadas: (a) instrucoes no prompt, (b) authority files em `.claude/rules/` carregados automaticamente pelo IDE, (c) restricoes em nivel de task que bloqueiam operacoes fora de escopo. A camada (b) e enforcement estrutural — o IDE load o arquivo de regras independentemente do prompt do agente.

### 5. Recovery: A Diferenca Qualitativa

A diferenca de 25 pontos em Recovery/Resilience representa a diferenca entre:
- **BMAD:** "Se falhar, o usuario deve intervir." Recovery = instrucoes de nao prosseguir com testes falhos.
- **AIOS:** Recovery automatizado com codigo funcional. stuckDetection detecta loops. maxAttempts=3 forca HALT antes de loop infinito. rollback restaura estado anterior. CodeRabbit self-healing tenta correcao automatica.

### 6. Filosofia de Design

| Aspecto | BMAD | AIOS |
|---------|------|------|
| Runtime | O proprio LLM (prompt simulation) | LLM + Node.js + Scripts reais |
| Agentes especialistas | 9 (BMM module) | 12 |
| Autonomia | Execucao continua sem pausa (Dev) ou facilitacao pura (outros) | Pipeline de 8 fases com recovery real |
| Custo | Otimo (~1.100-1.900 tokens por agente) | Alto (~2.700-8.300 tokens por agente) |
| Modularidade | Modules (BMM/BMB/TEA/CIS) — 656 arquivos total | Squads + Core — ~470 arquivos |
| Recovery | Via instrucoes no prompt | Via codigo JS funcional |
| Governance | 4 guardrails padrao + personalizados | Authority files + constituicao + domain rules |
| Para times | Pequenos, disciplinados, custo-conscientes | Medios/grandes com necessidade de automacao real |

### 7. Quando Usar Cada Framework

**Use BMAD quando:**
- Custo de tokens e critico (budget limitado, muitas sessoes longas)
- Time pequeno ou desenvolvedor solo
- Projetos rapidos/MVPs (Quick Flow Solo Dev)
- Documentacao tecnica rigorosa e necessaria (Tech Writer com sidecar)
- O usuario quer controle granular em cada step (facilitation-first)

**Use AIOS quando:**
- Recovery automatico e necessario (pipelines nao supervisionados)
- Time medio/grande com necessidade de governance de deploy
- Projetos data-heavy com Supabase/PostgreSQL (Data Engineer)
- Accountability formal de backlog e stories (PO com 10-point checklist)
- Design systems complexos com accessibilidade obrigatoria (Uma/UX)
- Autonomia real e mais valiosa que custo de tokens

---

*Documento gerado por analise tecnica exaustiva dos prompts fonte. Todos os scores sao baseados em evidencias especificas dos arquivos documentados em `docs/bmad6/agents/` e `docs/aios4/agents/`.*
