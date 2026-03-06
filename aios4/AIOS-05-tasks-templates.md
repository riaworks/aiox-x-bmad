# Tasks, Templates e Agent Teams -- AIOS-Core v4

**Data da analise:** 2026-02-26

---

## 1. Lista Completa de Tasks (~145 arquivos)

### 1.1 Categorias e Contagem

| Categoria | Qtd | Descricao |
|-----------|----:|-----------|
| Build & Execucao | 10 | build, build-autonomous, build-resume, build-status, build-component, execute-checklist, execute-epic-plan, plan-execute-subtask, plan-create-context, plan-create-implementation |
| Orquestracao | 7 | orchestrate, orchestrate-resume, orchestrate-status, orchestrate-stop, run-workflow, run-workflow-engine, session-resume |
| Desenvolvimento (Dev) | 8 | dev-develop-story, dev-apply-qa-fixes, dev-backlog-debt, dev-improve-code-quality, dev-optimize-performance, dev-suggest-refactoring, dev-validate-next-story, collaborative-edit |
| QA / Quality Assurance | 20 | qa-review-story, qa-gate, qa-run-tests, qa-generate-tests, qa-after-creation, qa-backlog-add-followup, qa-browser-console-check, qa-create-fix-request, qa-evidence-requirements, qa-false-positive-detection, qa-fix-issues, qa-library-validation, qa-migration-validation, qa-nfr-assess, qa-review-build, qa-review-proposal, qa-risk-profile, qa-security-checklist, qa-test-design, qa-trace-requirements |
| Product Owner (PO) | 8 | create-next-story, po-backlog-add, po-close-story, po-manage-story-backlog, po-pull-story, po-pull-story-from-clickup, po-stories-index, po-sync-story, po-sync-story-to-clickup |
| Scrum Master (SM) | 2 | sm-create-next-story, waves |
| Analise & Pesquisa | 10 | analyze-brownfield, analyze-cross-artifact, analyze-framework, analyze-performance, analyze-project-structure, analyst-facilitate-brainstorming, architect-analyze-impact, calculate-roi, create-deep-research-prompt, generate-shock-report |
| Banco de Dados | 19 | db-analyze-hotpaths, db-apply-migration, db-bootstrap, db-domain-modeling, db-dry-run, db-env-check, db-explain, db-impersonate, db-load-csv, db-policy-apply, db-rls-audit, db-rollback, db-run-sql, db-schema-audit, db-seed, db-smoke-test, db-snapshot, db-squad-integration, db-supabase-setup, db-verify-order |
| Design System / UI | 10 | bootstrap-shadcn-library, build-component, compose-molecule, deprecate-component, export-design-tokens-dtcg, extract-tokens, run-design-system-pipeline, setup-design-system, ux-create-wireframe, ux-ds-scan-artifact, ux-user-research |
| Auditoria & Seguranca | 5 | audit-codebase, audit-tailwind-config, audit-utilities, security-audit, security-scan |
| MCP Management | 5 | add-mcp, list-mcps, remove-mcp, search-mcp, setup-mcp-docker, mcp-workflow |
| Worktree / Git | 5 | create-worktree, list-worktrees, merge-worktree, remove-worktree, cleanup-worktrees |
| Spec Pipeline | 5 | spec-assess-complexity, spec-critique, spec-gather-requirements, spec-research-dependencies, spec-write-spec |
| Squad Creator | 10 | squad-creator-analyze, squad-creator-create, squad-creator-design, squad-creator-download, squad-creator-extend, squad-creator-list, squad-creator-migrate, squad-creator-publish, squad-creator-sync-ide-command, squad-creator-sync-synkra, squad-creator-validate |
| Documentacao | 7 | create-doc, document-gotchas, document-project, generate-documentation, index-docs, shard-doc, sync-documentation |
| Criacao/Modificacao AIOS | 8 | create-agent, create-service, create-suite, create-task, create-workflow, modify-agent, modify-task, modify-workflow |
| Patterns & Learning | 5 | consolidate-patterns, extract-patterns, extend-pattern, learn-patterns, patterns |
| DevOps / CI-CD | 5 | ci-cd-configuration, github-pr-automation, pr-automation, pre-push-quality-gate, publish-npm |
| Utilitarios & Config | 13 | yolo-toggle, gotcha, gotchas, health-check.yaml, ids-governor, ids-health, ids-query, improve-self, init-project-status, correct-course, next, story-checkpoint, validate-next-story |
| Setup & Bootstrap | 5 | environment-bootstrap, setup-database, setup-github, setup-llm-routing, setup-project-docs |
| Misc | 7 | advanced-elicitation, brownfield-create-epic, brownfield-create-story, facilitate-brainstorming-session, generate-ai-frontend-prompt, generate-migration-strategy, kb-mode-interaction |
| Outros | 6 | cleanup-utilities, integrate-squad, release-management, repository-cleanup, tailwind-upgrade, test-as-user, test-validation-task, undo-last, update-aios, update-manifest, update-source-tree, validate-agents, validate-tech-preset, validate-workflow, verify-subtask, version-management, propose-modification, sync-registry-intel |
| Blocks (reutilizaveis) | 5 | blocks/agent-prompt-template, blocks/context-loading, blocks/execution-pattern, blocks/finalization, blocks/README |

**Total: ~145 task files** (incluindo 1 YAML: health-check.yaml, e 5 blocks reutilizaveis)

---

### 1.2 Lista Alfabetica Completa

```
add-mcp.md                          list-mcps.md
advanced-elicitation.md             list-worktrees.md
analyst-facilitate-brainstorming.md  mcp-workflow.md
analyze-brownfield.md               merge-worktree.md
analyze-cross-artifact.md           modify-agent.md
analyze-framework.md                modify-task.md
analyze-performance.md              modify-workflow.md
analyze-project-structure.md        next.md
architect-analyze-impact.md         orchestrate-resume.md
audit-codebase.md                   orchestrate-status.md
audit-tailwind-config.md            orchestrate-stop.md
audit-utilities.md                  orchestrate.md
blocks/agent-prompt-template.md     patterns.md
blocks/context-loading.md           plan-create-context.md
blocks/execution-pattern.md         plan-create-implementation.md
blocks/finalization.md              plan-execute-subtask.md
blocks/README.md                    po-backlog-add.md
bootstrap-shadcn-library.md         po-close-story.md
brownfield-create-epic.md           po-manage-story-backlog.md
brownfield-create-story.md          po-pull-story-from-clickup.md
build-autonomous.md                 po-pull-story.md
build-component.md                  po-stories-index.md
build-resume.md                     po-sync-story-to-clickup.md
build-status.md                     po-sync-story.md
build.md                            pr-automation.md
calculate-roi.md                    pre-push-quality-gate.md
check-docs-links.md                 propose-modification.md
ci-cd-configuration.md              publish-npm.md
cleanup-utilities.md                qa-after-creation.md
cleanup-worktrees.md                qa-backlog-add-followup.md
collaborative-edit.md               qa-browser-console-check.md
compose-molecule.md                 qa-create-fix-request.md
consolidate-patterns.md             qa-evidence-requirements.md
correct-course.md                   qa-false-positive-detection.md
create-agent.md                     qa-fix-issues.md
create-deep-research-prompt.md      qa-gate.md
create-doc.md                       qa-generate-tests.md
create-next-story.md                qa-library-validation.md
create-service.md                   qa-migration-validation.md
create-suite.md                     qa-nfr-assess.md
create-task.md                      qa-review-build.md
create-workflow.md                  qa-review-proposal.md
create-worktree.md                  qa-review-story.md
db-analyze-hotpaths.md              qa-risk-profile.md
db-apply-migration.md               qa-run-tests.md
db-bootstrap.md                     qa-security-checklist.md
db-domain-modeling.md               qa-test-design.md
db-dry-run.md                       qa-trace-requirements.md
db-env-check.md                     release-management.md
db-explain.md                       remove-mcp.md
db-impersonate.md                   remove-worktree.md
db-load-csv.md                      repository-cleanup.md
db-policy-apply.md                  run-design-system-pipeline.md
db-rls-audit.md                     run-workflow-engine.md
db-rollback.md                      run-workflow.md
db-run-sql.md                       search-mcp.md
db-schema-audit.md                  security-audit.md
db-seed.md                          security-scan.md
db-smoke-test.md                    session-resume.md
db-snapshot.md                      setup-database.md
db-squad-integration.md             setup-design-system.md
db-supabase-setup.md                setup-github.md
db-verify-order.md                  setup-llm-routing.md
deprecate-component.md              setup-mcp-docker.md
dev-apply-qa-fixes.md               setup-project-docs.md
dev-backlog-debt.md                 shard-doc.md
dev-develop-story.md                sm-create-next-story.md
dev-improve-code-quality.md         spec-assess-complexity.md
dev-optimize-performance.md         spec-critique.md
dev-suggest-refactoring.md          spec-gather-requirements.md
dev-validate-next-story.md          spec-research-dependencies.md
document-gotchas.md                 spec-write-spec.md
document-project.md                 squad-creator-analyze.md
environment-bootstrap.md            squad-creator-create.md
execute-checklist.md                squad-creator-design.md
execute-epic-plan.md                squad-creator-download.md
export-design-tokens-dtcg.md        squad-creator-extend.md
extend-pattern.md                   squad-creator-list.md
extract-patterns.md                 squad-creator-migrate.md
extract-tokens.md                   squad-creator-publish.md
facilitate-brainstorming-session.md squad-creator-sync-ide-command.md
generate-ai-frontend-prompt.md      squad-creator-sync-synkra.md
generate-documentation.md           squad-creator-validate.md
generate-migration-strategy.md      story-checkpoint.md
generate-shock-report.md            sync-documentation.md
github-pr-automation.md             sync-registry-intel.md
gotcha.md                           tailwind-upgrade.md
gotchas.md                          test-as-user.md
health-check.yaml                   test-validation-task.md
ids-governor.md                     undo-last.md
ids-health.md                       update-aios.md
ids-query.md                        update-manifest.md
improve-self.md                     update-source-tree.md
index-docs.md                       ux-create-wireframe.md
init-project-status.md              ux-ds-scan-artifact.md
integrate-squad.md                  ux-user-research.md
kb-mode-interaction.md              validate-agents.md
learn-patterns.md                   validate-next-story.md
                                     validate-tech-preset.md
                                     validate-workflow.md
                                     verify-subtask.md
                                     version-management.md
                                     waves.md
                                     yolo-toggle.md
```

---

## 2. Analise Detalhada dos 20 Tasks Principais

### 2.1 build-autonomous.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Inicia um loop de build autonomo para uma story, executando subtasks com retry automatico e self-critique |
| **Executavel por JS?** | Sim -- usa `AutonomousBuildLoop`, `BuildStateManager`, `RecoveryTracker` de core/execution/ |
| **Agente** | @dev |
| **Elicitation** | Nao -- totalmente autonomo |
| **Comando** | `*build-autonomous {story-id}` |
| **Destaque** | Emite eventos (BUILD_STARTED, SUBTASK_COMPLETED, etc.), suporta checkpoints para recovery, timeout global configuravel, integracao com Code Intelligence IDS G4 |

### 2.2 build.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Ponto de entrada principal para build autonomo completo de uma story -- orquestra worktree, plan, execute, QA, merge e cleanup |
| **Executavel por JS?** | Sim -- usa `BuildOrchestrator`, `AutonomousBuildLoop`, `WorktreeManager` |
| **Agente** | @master (delega para @dev) |
| **Elicitation** | Nao -- flags via CLI (--dry-run, --no-merge, --verbose, etc.) |
| **Comando** | `*build {story-id}` |
| **Destaque** | Pipeline de 6 fases: WORKTREE -> PLAN -> EXECUTE -> QA -> MERGE -> CLEANUP. Gera build report em `plan/build-report-{story-id}.md` |

### 2.3 build-resume.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Retomar um build autonomo a partir do ultimo checkpoint apos falha ou interrupcao |
| **Executavel por JS?** | Sim -- usa `BuildStateManager.resumeBuild()` |
| **Agente** | @dev |
| **Elicitation** | Nao |
| **Comando** | `*build-resume {story-id}` |
| **Destaque** | Carrega estado de `plan/build-state.json`, verifica worktree, restaura posicao |

### 2.4 build-status.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Exibir status atual dos builds autonomos com progresso, metricas e indicadores de saude |
| **Executavel por JS?** | Sim -- usa `BuildStateManager.getStatus()` / `getAllBuilds()` |
| **Agente** | @dev |
| **Elicitation** | Nao |
| **Comando** | `*build-status {story-id}` ou `*build-status --all` |
| **Destaque** | Detecta builds abandonados (>1h inativo), mostra barra de progresso visual, contagem de notificacoes |

### 2.5 dev-develop-story.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Executar desenvolvimento de story com modos selecionaveis de automacao (YOLO, Interactive, Pre-Flight) |
| **Executavel por JS?** | Misto -- instrucoes para LLM com trechos JS (decision-recorder, CodeRabbit self-healing) |
| **Agente** | @dev (Dex) |
| **Elicitation** | Depende do modo: YOLO=0-1 prompts, Interactive=5-10, Pre-Flight=questionnaire upfront |
| **Comando** | `*develop {story-id} [yolo|interactive|preflight]` |
| **Destaque** | O task mais extenso (~920 linhas). Inclui Constitutional Gates (Article I/III), CodeRabbit Self-Healing Loop (max 2 iteracoes), Decision Logging (ADR format), Code Intelligence IDS G4. Tres modos: YOLO (autonomo com logging), Interactive (checkpoints educativos), Pre-Flight (questionnaire completo antes de executar) |

### 2.6 dev-apply-qa-fixes.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Aplicar correcoes baseadas em feedback do QA e comentarios do gate review |
| **Executavel por JS?** | Instrucao para LLM (roteiro passo-a-passo) |
| **Agente** | @dev |
| **Elicitation** | Sim -- pode pedir path do gate file se nao informado |
| **Comando** | Implicitamente chamado apos QA gate |
| **Destaque** | Prioriza issues por severity (BLOCKING > WARNING > RECOMMENDATION), valida com lint/test/typecheck, atualiza Dev Agent Record da story |

### 2.7 qa-review-story.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Review completo de test architecture com decisao de quality gate, incluindo CodeRabbit self-healing loop |
| **Executavel por JS?** | Misto -- instrucoes para LLM com codigo JS para CodeRabbit self-healing |
| **Agente** | @qa (Quinn) |
| **Elicitation** | Depende do modo (YOLO/Interactive/Pre-Flight) |
| **Comando** | `*review-story` |
| **Destaque** | CodeRabbit Full Self-Healing (max 3 iteracoes, CRITICAL+HIGH). Produz 2 outputs: (1) Secao QA Results na story, (2) Arquivo gate YAML. Risk assessment adaptativo, analise de NFRs, rastreabilidade de requisitos, ClickUp sync automatico |

### 2.8 qa-gate.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Criar/atualizar arquivo de decisao de quality gate para uma story |
| **Executavel por JS?** | Instrucao para LLM (schema YAML + regras de decisao) |
| **Agente** | @qa (Quinn) |
| **Elicitation** | Nao |
| **Comando** | Implicitamente chamado por qa-review-story |
| **Destaque** | Schema minimo: story, gate (PASS/CONCERNS/FAIL/WAIVED), status_reason, top_issues. Severity fixo: low/medium/high. Quality score: 100 - (20*FAILs) - (10*CONCERNS) |

### 2.9 qa-run-tests.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Executar suite de testes e validar qualidade de codigo antes de marcar como completo |
| **Executavel por JS?** | Misto -- comandos bash (npm test, coderabbit) + instrucoes para LLM |
| **Agente** | @qa (Quinn) |
| **Elicitation** | Depende do modo |
| **Comando** | `*run-tests` |
| **Destaque** | 5 steps: unit tests, integration tests, CodeRabbit code quality review, QA report generation, story status update. Usa template qa-gate-tmpl.yaml |

### 2.10 execute-epic-plan.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Orquestrar execucao de um epic lendo EXECUTION.yaml, processando stories em waves paralelas, rodando cada uma pelo development-cycle completo |
| **Executavel por JS?** | Misto -- instrucoes detalhadas para LLM (pseudocodigo extenso) com uso programatico de Task tool |
| **Agente** | @master / @pm (Morgan) |
| **Elicitation** | Sim -- checkpoints entre waves (GO/PAUSE/REVIEW/ABORT) no modo Interactive |
| **Comando** | `@pm *execute-epic {path} [action] [--mode]` |
| **Destaque** | O segundo task mais extenso (~887 linhas). Suporta acoes: start, continue, status, skip-story, abort. Persistencia de estado em `.aios/epic-{epicId}-state.yaml`. Wave executor com execucao paralela ou sequencial. Final gate com verificacao de bugs. Spawna subagentes: @po, @dev, @architect, @devops, @qa |

### 2.11 plan-execute-subtask.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Executar uma unica subtask de um implementation.yaml seguindo o workflow de 13 steps do Coder Agent |
| **Executavel por JS?** | Misto -- schema YAML declarativo com trechos JS |
| **Agente** | @dev (Dex) |
| **Elicitation** | Nao (`elicit: false`) |
| **Comando** | `*execute-subtask {subtask-id}` |
| **Destaque** | 13 steps obrigatorios (NENHUM pode ser pulado): Load Context -> Read Plan -> Understand Subtask -> Plan Approach -> Write Code -> Self-Critique 5.5 -> Run Tests -> Self-Critique 6.5 -> Fix Issues -> Lint -> Fix Lint -> Verify -> Update Plan -> Commit -> Signal. Recovery system com max 3 retries. Self-critique persiste JSON |

### 2.12 create-next-story.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Identificar a proxima story logica, coletar contexto arquitetural, e preparar arquivo de story completo e auto-contido |
| **Executavel por JS?** | Instrucao para LLM (roteiro sequencial extenso) |
| **Agente** | @po (River/Pax) |
| **Elicitation** | Sim -- pergunta ao usuario quando epic completa, quando story incompleta detectada |
| **Comando** | `*create-next-story` |
| **Destaque** | Integra com ClickUp (busca epic, cria task, sync frontmatter). Detecta tipo de story (Database, API, Frontend, Deployment, Security, Architecture, Integration) para configurar CodeRabbit. Popula Dev Notes APENAS com informacao extraida de docs de arquitetura. Fallback strategy para nomes de arquivos |

### 2.13 yolo-toggle.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Alternar modo de permissao: ask -> auto -> explore -> ask (ciclo) |
| **Executavel por JS?** | Sim -- usa `cycleMode()` de core/permissions |
| **Agente** | Qualquer agente (comando universal) |
| **Elicitation** | Nao |
| **Comando** | `*yolo` |
| **Destaque** | Atom-level task (mais simples possivel). Persiste em `.aios/config.yaml`. Tres modos: explore (read-only), ask (confirma antes), auto (full autonomy) |

### 2.14 orchestrate.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Iniciar o pipeline ADE Master Orchestrator para uma story |
| **Executavel por JS?** | Sim -- usa `MasterOrchestrator` |
| **Agente** | @master |
| **Elicitation** | Nao -- opcoes via CLI (--epic, --dry-run, --strict) |
| **Comando** | `*orchestrate {story-id}` |
| **Destaque** | Executa epics em sequencia (3->4->6->7), avalia quality gates entre epics, recovery automatico, salva estado para resume, atualiza dashboard |

### 2.15 orchestrate-resume.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Retomar execucao do orchestrator a partir do ultimo estado salvo |
| **Executavel por JS?** | Sim -- carrega de `.aios/master-orchestrator/{story-id}.json` |
| **Agente** | @master |
| **Elicitation** | Nao |
| **Comando** | `*orchestrate-resume {story-id}` |
| **Destaque** | Valida que estado e resumable (nao completed/corrupted), restaura e continua |

### 2.16 session-resume.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Lidar com resume de sessao quando detectado `.session-state.yaml` existente |
| **Executavel por JS?** | Sim -- usa `SessionState`, `loadSessionState` de core/orchestration |
| **Agente** | @master / @pm (Bob) |
| **Elicitation** | Sim -- apresenta 4 opcoes: [1] Continuar, [2] Revisar, [3] Recomecar, [4] Descartar |
| **Comando** | Invocado automaticamente na ativacao do pm quando sessao anterior detectada |
| **Destaque** | Detecta crashes (tempo desde ultima atualizacao), mostra resumo de progresso, suporta recovery parcial |

### 2.17 gotchas.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Listar e buscar gotchas (issues e workarounds) conhecidos da memoria do projeto |
| **Executavel por JS?** | Sim -- usa `GotchasMemory.listGotchas()`, `GotchasMemory.search()` |
| **Agente** | @dev |
| **Elicitation** | Nao |
| **Comando** | `*gotchas [--category] [--severity] [--unresolved] [search query]` |
| **Destaque** | Categorias: build, test, lint, runtime, integration, security. Severidades: critical, warning, info. Fonte: `.aios/gotchas.json` |

### 2.18 blocks/context-loading.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Block reutilizavel para carregar contexto AIOS (git state, gotchas, preferences, config) antes da execucao de um task |
| **Executavel por JS?** | Sim -- usa `loadContext()` de utils/context-loader |
| **Agente** | Qualquer (include block) |
| **Elicitation** | Nao |
| **Comando** | Incluido via `<!-- Include: blocks/context-loading.md -->` |
| **Destaque** | Carrega git status, gotchas filtrados por categoria, technical preferences, core-config.yaml. Executa em <2 segundos. Cache por sessao |

### 2.19 blocks/execution-pattern.md

| Campo | Valor |
|-------|-------|
| **Proposito** | Block de referencia que define como o agent waiting funciona com a Task tool (sequential, parallel, mixed) |
| **Executavel por JS?** | Nao -- documentacao/referencia pura |
| **Agente** | Qualquer (include block) |
| **Elicitation** | Nao |
| **Comando** | Incluido em ~8 skills |
| **Destaque** | Define anti-patterns claros (NUNCA usar sleep loops, polling, file checking). Confia no mecanismo de blocking nativo da Task tool. Economiza ~280 linhas de duplicacao |

### 2.20 qa-gate.md (detalhamento adicional)

| Campo | Valor |
|-------|-------|
| **Proposito** | Criar arquivo de decisao de quality gate standalone com veredicto claro (PASS/CONCERNS/FAIL/WAIVED) |
| **Executavel por JS?** | Instrucao para LLM (schema YAML + regras deterministicas) |
| **Agente** | @qa (Quinn) |
| **Elicitation** | Nao |
| **Comando** | Invocado por qa-review-story |
| **Destaque** | Prefixos de ID de issue: SEC-, PERF-, REL-, TEST-, MNT-, ARCH-, DOC-, REQ-. Suggested_owner por issue: dev/sm/po. Location configuravel via core-config.yaml |

---

## 3. Templates: Lista e Proposito

### 3.1 Localizacao

`C:\_sistemas\benchmark-test\quicktask-aios\.aios-core\development\templates\`

### 3.2 Templates Individuais

| Template | Proposito |
|----------|-----------|
| `aios-doc-template.md` | Template padrao para documentacao AIOS com suporte a i18n, inclui variantes para ADR, Guide, e API Reference. Define variaveis como `{{TITLE}}`, `{{VERSION}}`, `{{DATE}}`, `{{STATUS}}` |
| `research-prompt-tmpl.md` | Template estruturado para gerar prompts de deep research para criacao de agentes. Inclui templates pre-construidos por dominio: Copywriting, Product Management, Sales. Usa Handlebars-like syntax |
| `subagent-step-prompt.md` | Template reutilizavel para construir prompts de subagentes no Workflow Runtime Engine. Define variaveis como `{{AGENT_NAME}}`, `{{TASK_CONTENT}}`, `{{INPUT_DATA}}`. Exige output YAML block no final da resposta |

### 3.3 Templates de Squad (pasta squad/)

| Template | Proposito |
|----------|-----------|
| `agent-template.md` | Scaffold para criacao de novos agentes em squads |
| `checklist-template.md` | Scaffold para criacao de checklists de validacao |
| `data-template.yaml` | Scaffold para arquivos de dados (YAML) |
| `task-template.md` | Scaffold completo para tasks no formato AIOS V1.0, com frontmatter YAML, pre/post conditions, acceptance criteria, error handling, metadata |
| `template-template.md` | Meta-template para criar novos templates |
| `workflow-template.yaml` | Scaffold para workflows YAML com triggers, inputs, steps, branches, outputs, validation |
| `script-template.js` | Scaffold para scripts JS de squad |
| `tool-template.js` | Scaffold para ferramentas JS de squad |

### 3.4 Service Template (pasta service-template/)

| Arquivo | Proposito |
|---------|-----------|
| `client.ts.hbs` | Template Handlebars para cliente TypeScript de servico |
| `errors.ts.hbs` | Template para classes de erro customizadas |
| `index.ts.hbs` | Template para barrel export |
| `types.ts.hbs` | Template para definicoes de tipos |
| `package.json.hbs` | Template para package.json do servico |
| `README.md.hbs` | Template para README do servico |
| `jest.config.js` | Configuracao Jest pre-definida |
| `tsconfig.json` | Configuracao TypeScript pre-definida |
| `__tests__/index.test.ts.hbs` | Template para testes unitarios |

### 3.5 Squad Template (pasta squad-template/)

Scaffolding completo para criar um novo squad:

| Arquivo | Proposito |
|---------|-----------|
| `squad.yaml` | Definicao do squad (nome, descricao, agentes, workflows) |
| `package.json` | Dependencias e scripts do squad |
| `README.md` | Documentacao do squad |
| `.gitignore` | Exclusoes git para o squad |
| `LICENSE` | Licenca padrao |
| `agents/example-agent.yaml` | Exemplo de agente |
| `tasks/example-task.yaml` | Exemplo de task |
| `templates/example-template.md` | Exemplo de template |
| `workflows/example-workflow.yaml` | Exemplo de workflow |
| `tests/example-agent.test.js` | Exemplo de teste |

---

## 4. Agent Teams: Composicao e Proposito

### 4.1 Localizacao

`C:\_sistemas\benchmark-test\quicktask-aios\.aios-core\development\agent-teams\`

### 4.2 Times Disponiveis

#### Team All (`team-all.yaml`)

| Campo | Valor |
|-------|-------|
| **Descricao** | Inclui todos os agentes core do sistema |
| **Agentes** | aios-orchestrator, aios-developer, `*` (todos) |
| **Workflows** | brownfield-fullstack, brownfield-service, brownfield-ui, greenfield-fullstack, greenfield-service, greenfield-ui |
| **Quando usar** | Projetos que precisam de todas as capacidades |

#### Team Fullstack (`team-fullstack.yaml`)

| Campo | Valor |
|-------|-------|
| **Descricao** | Time capaz de full stack, frontend-only ou servico |
| **Agentes** | aios-orchestrator, analyst, pm, ux-expert, architect, po |
| **Workflows** | Todos os 6 workflows (brownfield + greenfield, fullstack + service + UI) |
| **Quando usar** | Projetos full-stack completos |

#### Team IDE Minimal (`team-ide-minimal.yaml`)

| Campo | Valor |
|-------|-------|
| **Descricao** | Minimo necessario para o ciclo IDE: PO -> SM -> Dev -> QA |
| **Agentes** | po, sm, dev, qa |
| **Workflows** | Nenhum workflow pre-definido |
| **Quando usar** | Ciclo basico de desenvolvimento no IDE |

#### Team No UI (`team-no-ui.yaml`)

| Campo | Valor |
|-------|-------|
| **Descricao** | Time sem UX ou planejamento de UI |
| **Agentes** | aios-orchestrator, analyst, pm, architect, po |
| **Workflows** | greenfield-service, brownfield-service |
| **Quando usar** | APIs, servicos backend, CLIs |

#### Team QA-Focused (`team-qa-focused.yaml`)

| Campo | Valor |
|-------|-------|
| **Descricao** | Time focado em qualidade com orquestracao de code review, testing e validacao de deployment via CodeRabbit |
| **Agentes** | dev, qa, github-devops |
| **Workflows** | code-quality-gate, pr-validation, deployment-safety-check |
| **Quando usar** | Pre-PR reviews, deployment gates, QA audits |
| **Destaque** | O mais detalhado dos 5 YAMLs -- inclui quality gates em 4 niveis (pre-commit, pre-PR, pre-merge, pre-deployment), thresholds de severity por CodeRabbit, workflow de uso completo |

---

## 5. Comparacao com BMAD v6.0.3

### 5.1 Numeros Gerais

| Aspecto | AIOS v4 | BMAD v6.0.3 |
|---------|---------|-------------|
| **Tasks/Workflows** | ~145 tasks + ~30 workflows | ~49 workflows (24 BMM + 9 TEA + 4 CIS + 12 BMB) |
| **Templates** | ~30 templates (3 dirs) | ~15 templates (distribuidos nos modulos) |
| **Agent Teams** | 5 teams YAML | 2 teams (default-party.csv + team-fullstack.yaml) |
| **Total de arquivos** | ~200+ (tasks+templates+teams) | ~732 (framework inteiro) |
| **Formato de tasks** | Markdown (.md) com frontmatter YAML | XML (.xml) + Markdown (.md) com steps separados |

### 5.2 Modelo de Tasks

| Aspecto | AIOS v4 | BMAD v6.0.3 |
|---------|---------|-------------|
| **Formato** | Arquivo unico .md por task com tudo inline | Workflow .md principal + N step files separados |
| **Definicao formal** | AIOS Task Format V1.0 (frontmatter YAML: entrada, saida, pre/post conditions, acceptance criteria) | Sem formato padrao -- steps e CSV de comandos |
| **Execution Modes** | 3 modos (YOLO, Interactive, Pre-Flight) presentes em quase todo task | Nao tem conceito equivalente -- cada workflow tem seu proprio estilo |
| **Self-Critique** | Embutido nos tasks (steps 5.5 e 6.5 obrigatorios) | Nao tem -- review e um workflow separado |
| **Engine principal** | run-workflow-engine.md (task) ou Task tool nativo | core/tasks/workflow.xml (engine universal para todos os workflows) |
| **Progressive Disclosure** | Nao usa -- carrega task inteiro | Sim -- mostra apenas step atual, previne "lost in the middle" |

### 5.3 Cobertura Funcional

| Area | AIOS v4 | BMAD v6.0.3 |
|------|---------|-------------|
| **Banco de Dados** | 19 tasks dedicados (db-*) | Nao tem -- responsabilidade do dev |
| **Design System** | 10 tasks (bootstrap-shadcn, extract-tokens, etc.) | Nao tem -- UX Design e um workflow de planejamento |
| **MCP Management** | 6 tasks (add/remove/search/list/setup) | Nao tem conceito de MCP |
| **Squad/Extension** | 10 tasks (squad-creator-*) | BMB module inteiro (3 agentes, 150+ arquivos) para criar agentes/workflows/modulos |
| **QA/Testing** | 20 tasks QA dedicados | TEA module inteiro (228 arquivos, 41 knowledge fragments) -- muito mais profundo em test architecture |
| **Inovacao/Criatividade** | 2 tasks (brainstorming, advanced-elicitation) | CIS module inteiro (6 agentes, 4 workflows de criatividade) |
| **Worktree/Git** | 5 tasks especializados | Nao tem -- git e responsabilidade do dev |
| **Epic Orchestration** | execute-epic-plan (wave-based, ~887 linhas) | Sprint Planning + Create Story + Dev Story (distribuido entre workflows) |
| **Analise** | 10 tasks de analise | 4 workflows de analysis (Product Brief, 3 types of Research) |
| **Documentacao** | 7 tasks + templates i18n | Document Project workflow (3 sub-workflows) + Tech Writer agent |

### 5.4 Pontos Fortes de Cada

**AIOS v4 -- Pontos fortes:**
- Granularidade extrema: ~145 tasks atomicos vs 49 workflows
- Sistema de build autonomo com recovery/resume/checkpoints
- 19 tasks de banco de dados (Supabase-focused)
- Design system pipeline integrado
- Epic orchestration wave-based com state persistence
- 3 execution modes (YOLO/Interactive/Pre-Flight) universais
- Self-critique embutido obrigatorio (13 steps do Coder Agent)
- Agent Teams configuraveis (5 presets)
- Integracao CodeRabbit em multiplas camadas

**BMAD v6.0.3 -- Pontos fortes:**
- Test Architecture profundo: 228 arquivos, 41 knowledge fragments, 9 workflows TEA
- Module de criatividade/inovacao completo (CIS: 6 agentes especializados)
- Engine de workflow universal (workflow.xml processa qualquer workflow)
- Progressive Disclosure (previne context overflow do LLM)
- Modularidade: 5 modulos plugaveis (core, bmm, tea, cis, bmb)
- BMB (Module Builder): meta-framework para criar o proprio framework
- Validacao de PRD extremamente rigorosa (13 validacoes distintas)
- CSV manifests para navegacao indexada
- Party Mode e Advanced Elicitation como features cross-cutting

### 5.5 Diferenca Filosofica

| Aspecto | AIOS v4 | BMAD v6.0.3 |
|---------|---------|-------------|
| **Abordagem** | Muitos tasks atomicos compostos por orquestracao | Poucos workflows grandes com steps internos |
| **Autonomia** | Alta -- loops autonomos com retry e self-healing | Moderada -- progressive disclosure exige interacao |
| **Extensibilidade** | Squads + tasks customizados | Modulos (BMB cria novos modulos/agentes/workflows) |
| **Target IDE** | Claude Code primarily | Multi-IDE (Cursor, Windsurf, Roo, Claude Code) |
| **State Management** | YAML/JSON files persistidos (session-state, build-state, epic-state) | Frontmatter do output file (stepsCompleted) |
| **Quality** | CodeRabbit + self-critique inline + QA gate | TEA knowledge base + workflow de review + adversarial review |

---

## Notas Finais

1. **Contagem real de tasks**: Foram identificados ~145 arquivos no diretorio tasks/, incluindo 1 YAML (health-check.yaml) e 5 blocks reutilizaveis no subdiretorio blocks/.

2. **Padrao AIOS Task Format V1.0**: A maioria dos tasks segue um formato padrao com frontmatter YAML definindo `task()`, `responsavel`, `responsavel_type`, `atomic_layer`, entradas, saidas, pre/post conditions e acceptance criteria. Isso foi gerado por uma ferramenta automatica (visivelmente repetitivo em muitos arquivos).

3. **Blocks como pattern de reutilizacao**: O subdiretorio `blocks/` contem 5 arquivos reutilizaveis que sao incluidos em multiplos tasks via `<!-- Include: blocks/{name}.md -->`, economizando centenas de linhas de duplicacao.

4. **Atomic layers identificadas**: Atom (yolo-toggle), Molecule (dev-apply-qa-fixes), Organism (build, develop-story, create-next-story), Strategy (qa-review-story), Orchestration (execute-epic-plan), Config (qa-run-tests).

5. **Agent team minimal vs maximal**: O time minimo para IDE (po + sm + dev + qa) contrasta com o "Team All" que inclui todos os agentes, refletindo a flexibilidade do sistema para diferentes contextos de uso.
