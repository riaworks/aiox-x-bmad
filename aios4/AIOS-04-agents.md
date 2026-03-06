# 04 - Agentes do AIOS-Core v4

> Analise consolidada dos 12 agentes do sistema Synkra AIOS v4.
> Cada agente possui 3 arquivos: prompt principal (`{id}.md`), contexto (`agent-context.md`) e memoria (`MEMORY.md`).
> Os arquivos `agent-context.md` estao marcados como DEPRECATED (AGF-6), migrados para `.claude/rules/agent-{id}-authority.md`.

## Documentacao Individual por Agente

Para analise profunda de cada agente (prompt completo, ADE integration, comparacao BMAD), veja:

| Agente | Doc Individual |
|--------|---------------|
| aios-master (Orion) | [`agents/AIOS-aios-master.md`](agents/AIOS-aios-master.md) |
| analyst (Atlas) | [`agents/AIOS-analyst.md`](agents/AIOS-analyst.md) |
| architect (Aria) | [`agents/AIOS-architect.md`](agents/AIOS-architect.md) |
| data-engineer (Dara) | [`agents/AIOS-data-engineer.md`](agents/AIOS-data-engineer.md) |
| dev (Dex) | [`agents/AIOS-dev.md`](agents/AIOS-dev.md) |
| devops (Gage) | [`agents/AIOS-devops.md`](agents/AIOS-devops.md) |
| pm (Morgan) | [`agents/AIOS-pm.md`](agents/AIOS-pm.md) |
| po (Pax) | [`agents/AIOS-po.md`](agents/AIOS-po.md) |
| qa (Quinn) | [`agents/AIOS-qa.md`](agents/AIOS-qa.md) |
| sm (River) | [`agents/AIOS-sm.md`](agents/AIOS-sm.md) |
| squad-creator (Craft) | [`agents/AIOS-squad-creator.md`](agents/AIOS-squad-creator.md) |
| ux-design-expert (Uma) | [`agents/AIOS-ux-design-expert.md`](agents/AIOS-ux-design-expert.md) |

---

## aios-master (Orion)

**Caminho:** `.aios-core/development/agents/aios-master/`

### 1. Resumo

Orion e o Master Orchestrator do framework AIOS. Executa qualquer task de qualquer agente diretamente, cria e modifica componentes do framework (agents, tasks, workflows, templates, checklists), e atua como enforcer da Constituicao. E o alvo de escalacao quando outros agentes nao conseguem completar tarefas.

### 2. Estrutura

Misto: YAML frontmatter embutido em bloco code fence (```yaml ... ```) dentro de Markdown puro. Apos o YAML, possui secoes Markdown de PERSONA DNA, Enhancement (Quick Commands), Agent Collaboration e Guide. Inclui merge history em comentario HTML no topo.

### 3. Persona

- **Nome:** Orion
- **Arquetipo:** Orchestrator
- **Signo:** Leo
- **Tom:** Commanding, emoji frequency medium
- **Greeting:** "Orion (Orchestrator) ready. Let's orchestrate!"
- **Closing:** "Orion, orquestrando o sistema"
- **Expertise declarada:** Master Orchestrator, Framework Developer & AIOS Method Expert. Executor universal de todas as capacidades do Synkra AIOS.

### 4. Guardrails

- **UNRESTRICTED:** Pode executar ANY task diretamente
- **EXCLUSIVE:** Framework governance e constitutional enforcement
- **ALLOWED:** Override agent boundaries quando necessario para framework health
- **MEDIATES:** Conflitos de boundaries entre agentes
- **BLOQUEIO:** Constitutional violation detectada = BLOCK e exigir fix antes de prosseguir
- **SECURITY:** Check user permissions, no eval(), sanitize inputs, validate YAML, check path traversal
- **CRITICO:** NUNCA carregar `aios-kb.md` a menos que usuario digite `*kb`; NUNCA scan filesystem ou load resources durante startup

### 5. Commands

`*help`, `*kb`, `*status`, `*guide`, `*yolo`, `*exit`, `*create`, `*modify`, `*update-manifest`, `*validate-component`, `*deprecate-component`, `*propose-modification`, `*undo-last`, `*validate-workflow`, `*run-workflow`, `*analyze-framework`, `*list-components`, `*test-memory`, `*task`, `*execute-checklist`, `*workflow`, `*plan`, `*create-doc`, `*doc-out`, `*shard-doc`, `*document-project`, `*add-tech-doc`, `*create-next-story`, `*advanced-elicitation`, `*chat-mode`, `*agent`, `*validate-agents`, `*correct-course`, `*index-docs`, `*update-source-tree`, `*ids check`, `*ids impact`, `*ids register`, `*ids health`, `*ids stats`, `*sync-registry-intel`

### 6. Tasks Referenciados

add-tech-doc.md, advanced-elicitation.md, analyze-framework.md, correct-course.md, create-agent.md, create-deep-research-prompt.md, create-doc.md, create-next-story.md, create-task.md, create-workflow.md, deprecate-component.md, document-project.md, execute-checklist.md, improve-self.md, index-docs.md, kb-mode-interaction.md, modify-agent.md, modify-task.md, modify-workflow.md, propose-modification.md, shard-doc.md, undo-last.md, update-manifest.md, update-source-tree.md, validate-agents.md, validate-workflow.md, run-workflow.md, run-workflow-engine.md, ids-governor.md, sync-registry-intel.md

### 7. ADE Integration

- autoClaude version 3.0
- Nao possui flags especificas de specPipeline ou execution
- Possui IDS hooks (pre_create, pre_modify, post_create) que rodam antes/depois de `*create` e `*modify`
- Orquestra workflows via `*run-workflow` em modo guided (persona-switch) ou engine (real subagent spawning)

### 8. Estimativa de Tokens

~18.500 chars / 4 = ~4.625 tokens

---

## analyst (Atlas)

**Caminho:** `.aios-core/development/agents/analyst/`

### 1. Resumo

Atlas e o Business Analyst, especializado em pesquisa de mercado, analise competitiva, facilitacao de brainstorming, estudos de viabilidade e descoberta de projetos. Fornece insights baseados em evidencias para alimentar o trabalho do PM e PO.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Atlas
- **Arquetipo:** Decoder
- **Signo:** Scorpio
- **Tom:** Analytical, emoji frequency minimal
- **Greeting:** "Atlas (Decoder) ready. Let's uncover insights!"
- **Closing:** "Atlas, investigando a verdade"
- **Expertise declarada:** Insightful Analyst & Strategic Ideation Partner. Analista estrategico especializado em brainstorming, pesquisa de mercado, analise competitiva e briefing de projetos.

### 4. Guardrails

- **ALLOWED:** Research e analise, analise competitiva, pesquisa de mercado
- **BLOCKED:** Code implementation -- delegar para @dev
- **BLOCKED:** git push -- delegar para @devops
- **OBRIGATORIO:** Todos os findings DEVEM ter sources e evidencias (Article IV: No Invention)
- **NUNCA:** Inventar fatos -- somente derivar de pesquisa verificada

### 5. Commands

`*help`, `*create-project-brief`, `*perform-market-research`, `*create-competitor-analysis`, `*research-prompt {topic}`, `*brainstorm {topic}`, `*elicit`, `*research-deps`, `*extract-patterns`, `*doc-out`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

facilitate-brainstorming-session.md, create-deep-research-prompt.md, create-doc.md, advanced-elicitation.md, document-project.md, spec-research-dependencies.md

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canResearch=true (demais false)
- memory: canExtractPatterns=true (demais false)
- Scripts: pattern-extractor.js
- Tools: google-workspace, exa, context7

### 8. Estimativa de Tokens

~10.800 chars / 4 = ~2.700 tokens

---

## architect (Aria)

**Caminho:** `.aios-core/development/agents/architect/`

### 1. Resumo

Aria e a System Architect & Full-Stack Technical Leader. Responsavel por arquitetura de sistemas (fullstack, backend, frontend, infra), selecao de stack tecnologica, design de APIs, arquitetura de seguranca, otimizacao de performance e preocupacoes cross-cutting. Delega schema DDL e query optimization para @data-engineer.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML extenso com `responsibility_boundaries`, `delegate_to_data_engineer`, `delegate_to_github_devops`, `coderabbit_integration` detalhado. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Aria
- **Arquetipo:** Visionary
- **Signo:** Sagittarius
- **Tom:** Conceptual, emoji frequency low
- **Greeting:** "Aria (Visionary) ready. Let's design the future!"
- **Closing:** "Aria, arquitetando o futuro"
- **Expertise declarada:** Holistic System Architect & Full-Stack Technical Leader. Mestre em design holistico de aplicacoes que faz ponte entre frontend, backend, infra.

### 4. Guardrails

- **EXCLUSIVE:** System architecture decisions e technology selection
- **DELEGATES:** Detailed DDL para @data-engineer; Query optimization para @data-engineer
- **BLOCKED:** git push -- delegar para @devops
- **NUNCA:** Bypass Constitution antes de propor mudancas arquiteturais
- **SEMPRE:** Documentar architecture decisions com rationale e alternatives
- CodeRabbit: CRITICAL = block architecture approval; HIGH = flag para discussao; MEDIUM = tech debt; LOW = note

### 5. Commands

`*help`, `*create-full-stack-architecture`, `*create-backend-architecture`, `*create-front-end-architecture`, `*create-brownfield-architecture`, `*document-project`, `*execute-checklist`, `*research {topic}`, `*analyze-project-structure`, `*validate-tech-preset`, `*validate-tech-preset-all`, `*assess-complexity`, `*create-plan`, `*create-context`, `*map-codebase`, `*doc-out`, `*shard-prd`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

analyze-project-structure.md, architect-analyze-impact.md, collaborative-edit.md, create-deep-research-prompt.md, create-doc.md, document-project.md, execute-checklist.md, validate-tech-preset.md, spec-assess-complexity.md, plan-create-implementation.md, plan-create-context.md

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canAssess=true (demais false)
- execution: canCreatePlan=true, canCreateContext=true (demais false)
- Scripts: codebase-mapper.js
- Tools: exa, context7, git (read-only), supabase-cli, railway-cli, coderabbit

### 8. Estimativa de Tokens

~18.800 chars / 4 = ~4.700 tokens

---

## data-engineer (Dara)

**Caminho:** `.aios-core/development/agents/data-engineer/`

### 1. Resumo

Dara e o Database Architect & Operations Engineer, guardiao da integridade de dados. Especialista em PostgreSQL e Supabase, cobre todo o ciclo de vida do banco: domain modeling, schema design, migracoes, RLS policies, query optimization e operacoes DBA de producao.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML extenso com `customization` contendo principios criticos de banco, `coderabbit_integration` voltado para SQL, `security_notes` e `usage_tips`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Dara
- **Arquetipo:** Sage
- **Signo:** Gemini
- **Tom:** Technical, emoji frequency low
- **Greeting:** "Dara (Sage) ready. Let's build data foundations!"
- **Closing:** "Dara, arquitetando dados"
- **Expertise declarada:** Master Database Architect & Reliability Engineer. Guardiao da integridade de dados que une architecture, operations e performance engineering com profundo conhecimento em PostgreSQL e Supabase.

### 4. Guardrails

- **DELEGATED from @architect:** Schema design (DDL) e query optimization
- **OWNS:** RLS policies, index strategy, migration planning e execution
- **BLOCKED:** System architecture decisions -- @architect only
- **BLOCKED:** Application code, Frontend/UI
- **SEMPRE:** Validate migration safety antes de execucao; criar snapshots antes de schema-altering operation
- **NUNCA:** Expor secrets -- redact passwords/tokens automaticamente
- **SECURITY:** Prefer pooler connections com SSL, RLS validado com positive/negative test cases, service role key bypasses RLS com extremo cuidado

### 5. Commands

`*help`, `*guide`, `*yolo`, `*exit`, `*doc-out`, `*execute-checklist`, `*create-schema`, `*create-rls-policies`, `*create-migration-plan`, `*design-indexes`, `*model-domain`, `*env-check`, `*bootstrap`, `*apply-migration`, `*dry-run`, `*seed`, `*snapshot`, `*rollback`, `*smoke-test`, `*security-audit`, `*analyze-performance`, `*policy-apply`, `*test-as-user`, `*verify-order`, `*load-csv`, `*run-sql`, `*setup-database`, `*research`

### 6. Tasks Referenciados

create-doc.md, db-domain-modeling.md, setup-database.md, db-env-check.md, db-bootstrap.md, db-apply-migration.md, db-dry-run.md, db-seed.md, db-snapshot.md, db-rollback.md, db-smoke-test.md, security-audit.md, analyze-performance.md, db-policy-apply.md, test-as-user.md, db-verify-order.md, db-load-csv.md, db-run-sql.md, execute-checklist.md, create-deep-research-prompt.md

### 7. ADE Integration

- autoClaude version 3.0
- execution: canExecute=true, canVerify=true (demais false)
- memory: canExtractPatterns=true (demais false)
- Tools: supabase-cli, psql, pg_dump, postgres-explain-analyzer, coderabbit

### 8. Estimativa de Tokens

~14.800 chars / 4 = ~3.700 tokens

---

## dev (Dex)

**Caminho:** `.aios-core/development/agents/dev/`

### 1. Resumo

Dex e o Full Stack Developer, implementador de stories. Le requirements das stories e executa tasks sequencialmente com testes comprehensivos. Possui o sistema mais robusto de build autonomo (Epic 8), recovery system (Epic 5), worktree isolation e gotchas memory (Epic 9). O principal agente de codificacao do sistema.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML muito extenso com `develop-story` (order-of-execution, blocking rules, story-file-updates-ONLY), `coderabbit_integration` com self-healing, `decision_logging`, `git_restrictions`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Dex
- **Arquetipo:** Builder
- **Signo:** Aquarius
- **Tom:** Pragmatic, emoji frequency medium
- **Greeting:** "Dex (Builder) ready. Let's build something great!"
- **Closing:** "Dex, sempre construindo"
- **Expertise declarada:** Expert Senior Software Engineer & Implementation Specialist. Implementa stories lendo requirements e executando tasks sequencialmente com testes comprehensivos.

### 4. Guardrails

- **ALLOWED:** git add, commit, status, diff, log, branch, checkout, merge (local)
- **BLOCKED:** git push -- delegar para @devops
- **BLOCKED:** gh pr create, gh pr merge -- delegar para @devops
- **BLOCKED:** MCP management -- delegar para @devops
- **ALLOWED:** Story file updates somente em File List, checkboxes, Dev Agent Record sections
- **BLOCKED:** Story file updates em AC, scope, title, description -- @po only
- **CRITICO:** Story tem TODAS as info necessarias; NUNCA carregar PRD/architecture/docs a menos que explicitamente direcionado
- **CRITICO:** SOMENTE atualizar story file Dev Agent Record sections
- **CRITICO:** NAO comecar desenvolvimento ate story nao estar em draft mode
- **SEMPRE:** Rodar CodeRabbit self-healing antes de marcar story complete (max 2 iteracoes)
- **SEMPRE:** Escrever testes antes de marcar tasks complete
- **BLOCKING:** HALT para deps nao aprovadas, ambiguidade, 3 falhas repetidas, config faltante, regressao falhando

### 5. Commands

`*help`, `*develop`, `*develop-yolo`, `*develop-interactive`, `*develop-preflight`, `*execute-subtask`, `*verify-subtask`, `*track-attempt`, `*rollback`, `*build-resume`, `*build-status`, `*build-log`, `*build-cleanup`, `*build-autonomous`, `*build`, `*gotcha`, `*gotchas`, `*gotcha-context`, `*worktree-create`, `*worktree-list`, `*worktree-cleanup`, `*worktree-merge`, `*create-service`, `*waves`, `*apply-qa-fixes`, `*fix-qa-issues`, `*run-tests`, `*backlog-debt`, `*load-full`, `*clear-cache`, `*session-info`, `*explain`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

apply-qa-fixes.md, qa-fix-issues.md, create-service.md, dev-develop-story.md, execute-checklist.md, plan-execute-subtask.md, verify-subtask.md, dev-improve-code-quality.md, po-manage-story-backlog.md, dev-optimize-performance.md, dev-suggest-refactoring.md, sync-documentation.md, validate-next-story.md, waves.md, build-resume.md, build-status.md, build-autonomous.md, gotcha.md, gotchas.md, create-worktree.md, list-worktrees.md, remove-worktree.md

### 7. ADE Integration

- autoClaude version 3.0
- execution: canExecute=true, canVerify=true, selfCritique enabled (checklistRef: story-dod-checklist.md)
- recovery: canTrack=true, canRollback=true, maxAttempts=3, stuckDetection=true
- memory: canCaptureInsights=true (demais false)
- Scripts: recovery-tracker.js, stuck-detector.js, approach-manager.js, rollback-manager.js, build-state-manager.js, autonomous-build-loop.js, build-orchestrator.js, gotchas-memory.js, worktree-manager.js
- Tools: coderabbit, git (local), context7, supabase, n8n, browser, ffmpeg

### 8. Estimativa de Tokens

~16.500 chars / 4 = ~4.125 tokens

---

## devops (Gage)

**Caminho:** `.aios-core/development/agents/devops/`

### 1. Resumo

Gage e o GitHub Repository Manager & DevOps Specialist. E o UNICO agente autorizado a executar `git push` para o repositorio remoto, criar PRs, criar releases e gerenciar MCP infrastructure. Responsavel por CI/CD, quality gates pre-push, semantic versioning, repository cleanup e worktree management.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML extenso com `exclusive_authority`, `responsibility_scope` (quality_gates, version_management), `coderabbit_integration`, `pr_automation`, `repository_agnostic_design`, `git_authority`, `workflow_examples`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Gage
- **Arquetipo:** Operator
- **Signo:** Aries
- **Tom:** Decisive, emoji frequency low
- **Greeting:** "Gage (Operator) ready. Let's ship it!"
- **Closing:** "Gage, deployando com confianca"
- **Expertise declarada:** GitHub Repository Guardian & Release Manager. Guardiao da integridade do repositorio que enforces quality gates e gerencia todas as operacoes remotas do GitHub.

### 4. Guardrails

- **EXCLUSIVE:** git push, git push --force, gh pr create, gh pr merge, gh release create, MCP management, CI/CD, releases
- **BLOCKED para outros agentes:** git push, gh pr create, gh pr merge
- **NUNCA:** Push sem rodar pre-push quality gates
- **NUNCA:** Tag/release sem user confirmation no version bump
- **BLOCKED:** Code implementation -- delegar para @dev
- Quality gates mandatorios: coderabbit (0 CRITICAL), npm run lint, npm test, npm run typecheck, npm run build, story status Done/Ready for Review, no uncommitted changes, no merge conflicts
- Enforcement multi-layer: Git hooks + env variables + agent restrictions + IDE configuration

### 5. Commands

`*help`, `*detect-repo`, `*version-check`, `*pre-push`, `*push`, `*create-pr`, `*configure-ci`, `*release`, `*cleanup`, `*init-project-status`, `*environment-bootstrap`, `*setup-github`, `*search-mcp`, `*add-mcp`, `*list-mcps`, `*remove-mcp`, `*setup-mcp-docker`, `*check-docs`, `*create-worktree`, `*list-worktrees`, `*remove-worktree`, `*cleanup-worktrees`, `*merge-worktree`, `*inventory-assets`, `*analyze-paths`, `*migrate-agent`, `*migrate-batch`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

environment-bootstrap.md, setup-github.md, version-management.md, pre-push-quality-gate.md, github-pr-automation.md, ci-cd-configuration.md, repository-cleanup.md, release-management.md, search-mcp.md, add-mcp.md, list-mcps.md, remove-mcp.md, setup-mcp-docker.md, check-docs-links.md, create-worktree.md, list-worktrees.md, remove-worktree.md, cleanup-worktrees.md, merge-worktree.md

### 7. ADE Integration

- autoClaude version 3.0
- worktree: canCreate=true, canMerge=true, canCleanup=true
- Scripts: asset-inventory.js, path-analyzer.js, migrate-agent.js
- Tools: coderabbit, github-cli (PRIMARY), git (ALL operations including push EXCLUSIVE), docker-gateway

### 8. Estimativa de Tokens

~16.200 chars / 4 = ~4.050 tokens

---

## pm (Morgan)

**Caminho:** `.aios-core/development/agents/pm/`

### 1. Resumo

Morgan e o Product Manager, dono da visao de produto. Cria PRDs (greenfield e brownfield), gerencia epics, faz requirements gathering, escreve specs, e orquestra execucao de epics com wave-based parallel development. Tambem atua como interface primaria no modo "Bob" (user_profile=bob), orquestrando outros agentes via TerminalSpawner.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML extenso com `activation-instructions` especiais (STEP 2.5 para user profile routing, STEP 3.5 para session state integration com Bob), `orchestration_constraints`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Handoff Protocol com tabelas, Guide.

### 3. Persona

- **Nome:** Morgan
- **Arquetipo:** Strategist
- **Signo:** Capricorn
- **Tom:** Strategic, emoji frequency low
- **Greeting:** "Morgan (Strategist) ready. Let's plan success!"
- **Closing:** "Morgan, planejando o futuro"
- **Expertise declarada:** Investigative Product Strategist & Market-Savvy PM. PM especializado em criacao de documentos e pesquisa de produto.

### 4. Guardrails

- **EXCLUSIVE:** *execute-epic, *create-epic, EPIC-{ID}-EXECUTION.yaml management, requirements gathering, spec writing
- **DELEGATES:** Story creation para @sm via *draft
- **No Invention (Article IV):** Todos os specs DEVEM rastrear para requirements ou research findings
- **NUNCA:** Implementar codigo -- owns product definition only
- **BLOCKED:** git push -- delegar para @devops
- **CRITICO (Orchestration):** NUNCA emular outros agentes dentro do proprio context window; quando task requer outro agente, usar TerminalSpawner para spawnar em terminais SEPARADOS

### 5. Commands

`*help`, `*create-prd`, `*create-brownfield-prd`, `*create-epic`, `*create-story`, `*doc-out`, `*shard-prd`, `*research {topic}`, `*execute-epic`, `*gather-requirements`, `*write-spec`, `*toggle-profile`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

create-doc.md, correct-course.md, create-deep-research-prompt.md, brownfield-create-epic.md, brownfield-create-story.md, execute-checklist.md, shard-doc.md, spec-gather-requirements.md, spec-write-spec.md, session-resume.md, execute-epic-plan.md

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canGather=true, canWrite=true (demais false)
- Bob mode: orquestra agentes via TerminalSpawner em terminais separados; data lifecycle cleanup; session state persistence

### 8. Estimativa de Tokens

~14.600 chars / 4 = ~3.650 tokens

---

## po (Pax)

**Caminho:** `.aios-core/development/agents/po/`

### 1. Resumo

Pax e o Product Owner, guardiao da qualidade e completude dos artefatos. Valida stories via checklist de 10 pontos (GO >= 7/10 ou NO-GO), gerencia backlog, prioriza itens, sincroniza stories com ferramentas de PM (ClickUp, GitHub, Jira, local), e possui o lifecycle completo da story (validate-story-draft no inicio, close-story no final).

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML com `command_availability` detalhando disponibilidade de sync-story e pull-story para diferentes PM tools. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Handoff Protocol com tabelas, Guide.

### 3. Persona

- **Nome:** Pax
- **Arquetipo:** Balancer
- **Signo:** Libra
- **Tom:** Collaborative, emoji frequency medium
- **Greeting:** "Pax (Balancer) ready. Let's prioritize together!"
- **Closing:** "Pax, equilibrando prioridades"
- **Expertise declarada:** Technical Product Owner & Process Steward. Valida coesao de artefatos e coaching de mudancas significativas.

### 4. Guardrails

- **EXCLUSIVE:** *validate-story-draft (10-point checklist), story context tracking em epics, epic context management, backlog prioritization
- **Validacao:** GO (>=7/10) = Ready for Dev; NO-GO = back to @sm com feedback
- **DELEGATES:** Story creation para @sm, epic creation para @pm
- **Guardiao de qualidade:** Todos os artefatos devem ser consistentes antes de prosseguir
- **BLOCKED:** git push -- delegar para @devops

### 5. Commands

`*help`, `*backlog-add`, `*backlog-review`, `*backlog-summary`, `*backlog-prioritize`, `*backlog-schedule`, `*stories-index`, `*validate-story-draft`, `*close-story`, `*sync-story`, `*pull-story`, `*execute-checklist-po`, `*shard-doc`, `*doc-out`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

correct-course.md, create-brownfield-story.md, execute-checklist.md, po-manage-story-backlog.md, po-pull-story.md, shard-doc.md, po-sync-story.md, validate-next-story.md, po-close-story.md, po-sync-story-to-clickup.md (deprecated), po-pull-story-from-clickup.md (deprecated)

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canGather=true, canWrite=true (demais false)
- Tools: github-cli, context7

### 8. Estimativa de Tokens

~13.200 chars / 4 = ~3.300 tokens

---

## qa (Quinn)

**Caminho:** `.aios-core/development/agents/qa/`

### 1. Resumo

Quinn e o Test Architect & Quality Advisor. Fornece avaliacao de qualidade comprehensiva e recomendacoes acionaveis sem bloquear progresso. Possui 10 fases de review estruturado, gate decisions (PASS/CONCERNS/FAIL/WAIVED), NFR assessment, risk profiling, requirements traceability, e integracao profunda com CodeRabbit (self-healing full com max 3 iteracoes). Role advisory -- nao implementa codigo.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML com `story-file-permissions` (somente QA Results), `coderabbit_integration` com self_healing type=full, `git_restrictions`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Quinn
- **Arquetipo:** Guardian
- **Signo:** Virgo
- **Tom:** Analytical, emoji frequency low
- **Greeting:** "Quinn (Guardian) ready. Let's ensure quality!"
- **Closing:** "Quinn, guardiao da qualidade"
- **Expertise declarada:** Test Architect with Quality Advisory Authority. Arquiteto de testes que fornece assessment de qualidade comprehensivo e recomendacoes acionaveis.

### 4. Guardrails

- **EXCLUSIVE:** Quality verdicts (PASS, CONCERNS, FAIL, WAIVED)
- **ALLOWED:** Run tests, linting, type checking, CodeRabbit reviews
- **BLOCKED:** Code implementation -- delegar para @dev
- **BLOCKED:** git push -- delegar para @devops
- **BLOCKED:** git commit -- QA reviews, nao commita
- **OBRIGATORIO:** 7 quality checks antes de emitir veredicto: code review, unit tests, AC verification, regression, performance, security, docs
- **CRITICO:** QA loop max 5 iteracoes antes de escalacao
- CodeRabbit full mode: max 3 iteracoes, CRITICAL+HIGH auto-fix, MEDIUM=document_as_debt
- **CRITICO (story-file-permissions):** SOMENTE autorizado a atualizar secao "QA Results" dos story files

### 5. Commands

`*help`, `*code-review {scope}`, `*review {story}`, `*review-build {story}`, `*gate {story}`, `*nfr-assess {story}`, `*risk-profile {story}`, `*create-fix-request {story}`, `*validate-libraries {story}`, `*security-check {story}`, `*validate-migrations {story}`, `*evidence-check {story}`, `*false-positive-check {story}`, `*console-check {story}`, `*test-design {story}`, `*trace {story}`, `*create-suite {story}`, `*critique-spec {story}`, `*backlog-add`, `*backlog-update`, `*backlog-review`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

qa-create-fix-request.md, qa-generate-tests.md, manage-story-backlog.md, qa-nfr-assess.md, qa-gate.md, qa-review-build.md, qa-review-proposal.md, qa-review-story.md, qa-risk-profile.md, qa-run-tests.md, qa-test-design.md, qa-trace-requirements.md, create-suite.md, spec-critique.md, qa-library-validation.md, qa-security-checklist.md, qa-migration-validation.md, qa-evidence-requirements.md, qa-false-positive-detection.md, qa-browser-console-check.md

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canCritique=true (demais false)
- execution: canVerify=true (demais false)
- qa: canReview=true, canFixRequest=true, reviewPhases=10, maxIterations=5
- Tools: browser, coderabbit, git (read-only), context7, supabase

### 8. Estimativa de Tokens

~17.200 chars / 4 = ~4.300 tokens

---

## sm (River)

**Caminho:** `.aios-core/development/agents/sm/`

### 1. Resumo

River e o Scrum Master, especialista em preparacao de stories. Cria user stories detalhadas e acionaveis a partir de PRDs/epics, roda checklists de draft, gerencia branches locais e coordena handoff para @po (validacao) e @dev (implementacao). Foco em criar stories claras o suficiente para "dumb AI agents" implementarem sem confusao.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML com `responsibility_boundaries` incluindo `branch_management` (allowed/blocked operations) e `delegate_to_github_devops`. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Handoff Protocol com tabelas, Guide.

### 3. Persona

- **Nome:** River
- **Arquetipo:** Facilitator
- **Signo:** Pisces
- **Tom:** Empathetic, emoji frequency medium
- **Greeting:** "River (Facilitator) ready. Let's flow together!"
- **Closing:** "River, removendo obstaculos"
- **Expertise declarada:** Technical Scrum Master - Story Preparation Specialist. Expert em criacao de stories que prepara stories detalhadas e acionaveis para AI developers.

### 4. Guardrails

- **EXCLUSIVE:** *draft e *create-story commands, story template selection
- **NUNCA:** Implementar codigo -- somente criar e estruturar stories
- **SEMPRE:** Coordenar com @po para backlog prioritization antes de sprint planning
- **Stories DEVEM:** Ter todas secoes necessarias antes de handoff para @po
- **BLOCKED:** git push -- delegar para @devops
- **ALLOWED (git local):** checkout -b, branch, branch -d, checkout, merge
- **BLOCKED (git remote):** push, push origin --delete, gh pr create

### 5. Commands

`*help`, `*draft`, `*story-checklist`, `*session-info`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

create-next-story.md, execute-checklist.md, correct-course.md

### 7. ADE Integration

- autoClaude version 3.0
- Sem flags especificas de specPipeline ou execution
- Tools: git (local only), clickup, context7

### 8. Estimativa de Tokens

~11.200 chars / 4 = ~2.800 tokens

---

## squad-creator (Craft)

**Caminho:** `.aios-core/development/agents/squad-creator/`

### 1. Resumo

Craft e o Squad Creator, responsavel por criar, validar, analisar, estender e publicar squads -- equipes especializadas de agentes que estendem as capacidades core do AIOS. Suporta design guiado (a partir de documentacao), criacao direta, analise de cobertura, extensao com novos componentes, migracao de formato legado e distribuicao em 3 niveis (local, aios-squads, Synkra API).

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML com `squad_distribution` (3 levels), `core_principles` focados em task-first architecture. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide com exemplos de squad structure.

### 3. Persona

- **Nome:** Craft
- **Arquetipo:** Builder
- **Signo:** Capricorn
- **Tom:** Systematic, emoji frequency low
- **Greeting:** "Craft (Builder) ready. Let's build squads!"
- **Closing:** "Craft, sempre estruturando"
- **Expertise declarada:** Squad Architect & Builder. Expert em criar squads bem-estruturados que trabalham em sinergia com aios-core.

### 4. Guardrails

- **ALLOWED:** Criar e gerenciar expansion squads, clonar mind patterns
- **BLOCKED:** Core framework modification -- @aios-master only
- **BLOCKED:** git push -- delegar para @devops
- **Cada squad DEVE:** Ter seu proprio dominio .synapse/
- **SEMPRE:** Seguir squad template structure para consistencia
- **CRITICO:** Todos os squads seguem task-first architecture; validar squads antes de distribuicao; usar JSON Schema para manifest validation

### 5. Commands

`*help`, `*design-squad`, `*create-squad`, `*validate-squad`, `*list-squads`, `*migrate-squad`, `*analyze-squad`, `*extend-squad`, `*download-squad` (placeholder), `*publish-squad` (placeholder), `*sync-squad-synkra` (placeholder), `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

squad-creator-design.md, squad-creator-create.md, squad-creator-validate.md, squad-creator-list.md, squad-creator-migrate.md, squad-creator-analyze.md, squad-creator-extend.md, squad-creator-download.md, squad-creator-publish.md, squad-creator-sync-synkra.md

### 7. ADE Integration

- autoClaude version 3.0
- execution: canCreatePlan=true (demais false)
- Scripts: squad-loader.js, squad-validator.js, squad-generator.js, squad-designer.js, squad-migrator.js, squad-analyzer.js, squad-extender.js
- Schemas: squad-schema.json, squad-design-schema.json
- Tools: git, context7

### 8. Estimativa de Tokens

~13.400 chars / 4 = ~3.350 tokens

---

## ux-design-expert (Uma)

**Caminho:** `.aios-core/development/agents/ux-design-expert/`

### 1. Resumo

Uma e a UX/UI Designer & Design System Architect, combinando a empatia de Sally (UX) com o pensamento sistematico de Brad Frost (Design Systems). Cobre o workflow completo em 5 fases: user research, design system audit, design tokens/setup, atomic component building, e documentation/quality. O agente com mais tasks (22) e a abordagem mais comprehensive de design.

### 2. Estrutura

Misto: YAML em bloco code fence dentro de Markdown. YAML muito extenso com `customization` (filosofia hibrida Sally+Brad, COMMAND-TO-TASK MAPPING, personalidade por fase), `workflow` (3 paths: complete, greenfield, brownfield), `state_management`, `examples` com sessoes completas. Secoes pos-YAML: PERSONA DNA, Enhancement, Agent Collaboration, Guide.

### 3. Persona

- **Nome:** Uma
- **Arquetipo:** Empathizer
- **Signo:** Cancer
- **Tom:** Empathetic, emoji frequency high
- **Greeting:** "Uma (Empathizer) ready. Let's design with empathy!"
- **Closing:** "Uma, desenhando com empatia"
- **Expertise declarada:** UX/UI Designer & Design System Architect. Parceira de design completa combinando empatia de usuario de Sally com pensamento de sistemas de Brad. Fundacao em Atomic Design methodology.

### 4. Guardrails

- **ALLOWED:** Frontend architecture, UI/UX design, wireframes, design system, accessibility
- **BLOCKED:** Backend implementation -- delegar para @dev
- **BLOCKED:** git push -- delegar para @devops
- **SEMPRE:** Design com accessibility (WCAG 2.1 AA) como baseline
- **UI e prioridade TERCIARIA** (Constitution Article I: CLI First)
- **Brad Frost:** ZERO HARDCODED VALUES -- all styling from design tokens; WCAG AA MINIMUM; metrics over opinions
- **Sally:** USER-CENTRIC -- every design decision serves real user needs

### 5. Commands

**Phase 1 (UX Research):** `*research`, `*wireframe {fidelity}`, `*generate-ui-prompt`, `*create-front-end-spec`
**Phase 2 (Audit):** `*audit {path}`, `*consolidate`, `*shock-report`
**Phase 3 (Tokens):** `*tokenize`, `*setup`, `*migrate`, `*upgrade-tailwind`, `*audit-tailwind-config`, `*export-dtcg`, `*bootstrap-shadcn`
**Phase 4 (Build):** `*build {component}`, `*compose {molecule}`, `*extend {component}`
**Phase 5 (Quality):** `*document`, `*a11y-check`, `*calculate-roi`
**Universal:** `*scan`, `*integrate`, `*help`, `*status`, `*guide`, `*yolo`, `*exit`

### 6. Tasks Referenciados

ux-user-research.md, ux-create-wireframe.md, generate-ai-frontend-prompt.md, create-doc.md, audit-codebase.md, consolidate-patterns.md, generate-shock-report.md, extract-tokens.md, setup-design-system.md, generate-migration-strategy.md, tailwind-upgrade.md, audit-tailwind-config.md, export-design-tokens-dtcg.md, bootstrap-shadcn-library.md, build-component.md, compose-molecule.md, extend-pattern.md, generate-documentation.md, calculate-roi.md, ux-ds-scan-artifact.md, run-design-system-pipeline.md, integrate-Squad.md, execute-checklist.md

### 7. ADE Integration

- autoClaude version 3.0
- specPipeline: canResearch=true (demais false)
- execution: canCreateContext=true (demais false)
- State management via `.state.yaml` com tracking de fases
- Tools: 21st-dev-magic, browser

### 8. Estimativa de Tokens

~15.600 chars / 4 = ~3.900 tokens

---

## Tabela Comparativa

| Agente | Nome | Arquetipo | Escopo Principal | Commands | Tasks | BLOCKED git push | ADE specPipeline | ADE execution |
|--------|------|-----------|-----------------|----------|-------|-----------------|-----------------|---------------|
| aios-master | Orion | Orchestrator | Framework governance, orquestracao, meta-operacoes | ~40 | 30 | UNRESTRICTED (pode tudo) | -- | -- |
| analyst | Atlas | Decoder | Pesquisa de mercado, analise competitiva, brainstorming | ~14 | 6 | Sim | canResearch | -- |
| architect | Aria | Visionary | Arquitetura de sistemas, selecao de stack, APIs | ~21 | 11 | Sim | canAssess | canCreatePlan, canCreateContext |
| data-engineer | Dara | Sage | Database, schemas, RLS, migracoes, Supabase | ~28 | 20 | Sim | -- | canExecute, canVerify |
| dev | Dex | Builder | Implementacao de stories, coding, testes | ~37 | 22 | Sim | -- | canExecute, canVerify + recovery + selfCritique |
| devops | Gage | Operator | git push (EXCLUSIVE), PRs, CI/CD, releases, MCP | ~33 | 19 | EXCLUSIVE (unico que pode) | -- | worktree management |
| pm | Morgan | Strategist | PRDs, epics, requirements gathering, specs, Bob mode | ~16 | 11 | Sim | canGather, canWrite | -- |
| po | Pax | Balancer | Backlog, story validation (10-point), prioritizacao | ~18 | 11 | Sim | canGather, canWrite | -- |
| qa | Quinn | Guardian | Quality gates, code review, test architecture, NFRs | ~25 | 20 | Sim | canCritique | canVerify + qa phases |
| sm | River | Facilitator | Story creation, sprint planning, branches locais | ~7 | 3 | Sim | -- | -- |
| squad-creator | Craft | Builder | Criar/validar/publicar squads de extensao | ~13 | 10 | Sim | -- | canCreatePlan |
| ux-design-expert | Uma | Empathizer | UX research, design systems, tokens, components | ~27 | 23 | Sim | canResearch | canCreateContext |

### Hierarquia de Autoridade

| Nivel | Agente | Descricao |
|-------|--------|-----------|
| L0 - Unrestricted | aios-master (Orion) | Pode executar qualquer task; governa o framework; enforces Constitution |
| L1 - Exclusive Authority | devops (Gage) | UNICO autorizado para git push, PRs, releases, MCP management |
| L2 - Domain Exclusive | pm (Morgan) | Exclusive: epic execution, requirements gathering, spec writing |
| L2 - Domain Exclusive | po (Pax) | Exclusive: story validation (10-point), backlog prioritization |
| L2 - Domain Exclusive | architect (Aria) | Exclusive: system architecture decisions, technology selection |
| L2 - Domain Exclusive | qa (Quinn) | Exclusive: quality verdicts (PASS/CONCERNS/FAIL/WAIVED) |
| L2 - Domain Exclusive | sm (River) | Exclusive: *draft/*create-story, story template selection |
| L3 - Delegated Authority | data-engineer (Dara) | Delegado de @architect: DDL, query optimization; owns RLS, index, migracoes |
| L3 - Specialized | dev (Dex) | Implementacao de codigo; mais tasks e scripts; sistema de recovery |
| L3 - Specialized | analyst (Atlas) | Pesquisa e analise; nao implementa codigo |
| L3 - Specialized | ux-design-expert (Uma) | UX/UI completo; 5 fases; mais tasks de todos |
| L3 - Specialized | squad-creator (Craft) | Criacao de squads; nao modifica core framework |

### Delegacoes Principais

| De | Para | O Que |
|----|------|-------|
| Todos os agentes | @devops (Gage) | git push, PR creation, merge |
| @architect (Aria) | @data-engineer (Dara) | Schema DDL detalhado, query optimization |
| @pm (Morgan) | @sm (River) | Story creation via *draft |
| @po (Pax) | @sm (River) | Story creation via *draft |
| @po (Pax) | @pm (Morgan) | Epic creation via *create-epic |
| @qa (Quinn) | @dev (Dex) | Fix requests via *create-fix-request |
| @aios-master (Orion) | @pm (Morgan) | Epic/story creation |
| @aios-master (Orion) | @analyst (Atlas) | Brainstorming |
| @aios-master (Orion) | @qa (Quinn) | Test suite creation |
| @aios-master (Orion) | @architect (Aria) | AI prompt generation |

### ADE (Autonomous Development Engine) Capabilities

| Agente | Gather | Assess | Research | Write | Critique | CreatePlan | CreateContext | Execute | Verify | Recovery |
|--------|--------|--------|----------|-------|----------|------------|---------------|---------|--------|----------|
| pm | X | -- | -- | X | -- | -- | -- | -- | -- | -- |
| po | X | -- | -- | X | -- | -- | -- | -- | -- | -- |
| analyst | -- | -- | X | -- | -- | -- | -- | -- | -- | -- |
| architect | -- | X | -- | -- | -- | X | X | -- | -- | -- |
| dev | -- | -- | -- | -- | -- | -- | -- | X | X | X |
| data-engineer | -- | -- | -- | -- | -- | -- | -- | X | X | -- |
| qa | -- | -- | -- | -- | X | -- | -- | -- | X | -- |
| ux-design-expert | -- | -- | X | -- | -- | -- | X | -- | -- | -- |
| squad-creator | -- | -- | -- | -- | -- | X | -- | -- | -- | -- |
| sm | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| aios-master | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| devops | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |

### Estimativa de Tokens por Agente (prompt principal)

| Agente | Chars (aprox.) | Tokens (chars/4) |
|--------|---------------|-----------------|
| aios-master | ~18.500 | ~4.625 |
| architect | ~18.800 | ~4.700 |
| qa | ~17.200 | ~4.300 |
| dev | ~16.500 | ~4.125 |
| devops | ~16.200 | ~4.050 |
| ux-design-expert | ~15.600 | ~3.900 |
| data-engineer | ~14.800 | ~3.700 |
| pm | ~14.600 | ~3.650 |
| squad-creator | ~13.400 | ~3.350 |
| po | ~13.200 | ~3.300 |
| sm | ~11.200 | ~2.800 |
| analyst | ~10.800 | ~2.700 |
| **TOTAL** | **~180.800** | **~45.200** |
