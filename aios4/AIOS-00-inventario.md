# Inventário Completo — AIOS-Core v4 (Synkra)

## Visão Geral

Projeto: `quicktask-aios/`
Framework: Synkra AIOS-Core v4.31.1

## Indice da Documentacao

| Doc | Conteudo |
|-----|---------|
| `AIOS-00-inventario.md` | Este arquivo — inventario completo |
| `AIOS-01-context-injection.md` | Synapse Engine — pipeline de injecao de contexto |
| `AIOS-02-autonomous-engine.md` | ADE — motor de desenvolvimento autonomo |
| `AIOS-03-constitution.md` | Constituicao — 6 artigos e enforcement |
| `AIOS-04-agents.md` | Visao consolidada dos 12 agentes |
| `AIOS-05-tasks-templates.md` | Tasks, templates e comparacao BMAD |
| `AIOS-06-como-funciona-autonomia.md` | Sintese: como AIOS alcanca autonomia |
| `AIOS-07-synapse-engine-deep.md` | **NOVO** — Analise profunda do Synapse (codigo-fonte) |
| `AIOS-08-execution-engine-deep.md` | **NOVO** — Analise profunda do ADE (codigo-fonte) |
| `AIOS-09-orchestration-deep.md` | **NOVO** — Sistema de orquestracao multi-agente |
| `AIOS-10-topologia-fluxos.md` | **NOVO** — Topologia completa e fluxos do sistema |
| `agents/AIOS-*.md` (12 files) | **NOVO** — Documentacao individual de cada agente |

---

## 1. Estrutura `.claude/` (34 arquivos)

### Hooks (3 arquivos)
| Arquivo | Tipo |
|---------|------|
| `hooks/synapse-engine.cjs` | **HOOK PRINCIPAL** — Motor de injeção de contexto |
| `hooks/precompact-session-digest.cjs` | Hook de pré-compactação de sessão |
| `hooks/README.md` | Documentação dos hooks |

### Rules (24 arquivos .md)

#### Agent-specific authority rules (12):
| Arquivo | Agente |
|---------|--------|
| `rules/agent-aios-master-authority.md` | aios-master |
| `rules/agent-analyst-authority.md` | analyst |
| `rules/agent-architect-authority.md` | architect |
| `rules/agent-data-engineer-authority.md` | data-engineer |
| `rules/agent-dev-authority.md` | dev |
| `rules/agent-devops-authority.md` | devops |
| `rules/agent-pm-authority.md` | pm |
| `rules/agent-po-authority.md` | po |
| `rules/agent-qa-authority.md` | qa |
| `rules/agent-sm-authority.md` | sm |
| `rules/agent-squad-creator-authority.md` | squad-creator |
| `rules/agent-ux-design-expert-authority.md` | ux-design-expert |

#### Regras globais/workflow (12):
| Arquivo | Categoria |
|---------|-----------|
| `rules/agent-context-loading.md` | Carregamento de contexto |
| `rules/constitution.md` | Constituição |
| `rules/context-brackets.md` | Sintaxe de brackets |
| `rules/custom-rules.md` | Regras customizáveis |
| `rules/debug-config.md` | Configuração de debug |
| `rules/git-conventions.md` | Convenções git |
| `rules/global-coding-standards.md` | Padrões de código |
| `rules/keyword-deploy.md` | Keyword: deploy |
| `rules/keyword-migration.md` | Keyword: migration |
| `rules/keyword-supabase.md` | Keyword: supabase |
| `rules/mcp-usage.md` | Uso de MCP |
| `rules/session-management.md` | Gerenciamento de sessão |
| `rules/test-conventions.md` | Convenções de teste |
| `rules/workflow-arch-review.md` | Workflow: arch review |
| `rules/workflow-epic-create.md` | Workflow: epic create |
| `rules/workflow-story-dev.md` | Workflow: story dev |

### Config (3 arquivos)
| Arquivo | Tipo |
|---------|------|
| `CLAUDE.md` | Instruções principais (AIOS-managed sections) |
| `settings.json` | Settings do Claude Code |
| `settings.local.json` | Settings locais (gitignored) |

---

## 2. Estrutura `.aios-core/`

### Raiz (10 arquivos)
| Arquivo | Tipo |
|---------|------|
| `constitution.md` | Constituição do framework |
| `user-guide.md` | Guia do usuário |
| `working-in-the-brownfield.md` | Guia brownfield |
| `core-config.yaml` | Configuração principal |
| `install-manifest.yaml` | Manifesto de instalação |
| `version.json` | Versão do framework |
| `package.json` | Dependências Node.js |
| `package-lock.json` | Lock de dependências |
| `index.js` | Entry point CJS |
| `index.esm.js` | Entry point ESM |

### CLI (`cli/`) — 42 arquivos .js
```
cli/
├── index.js
├── utils/
│   ├── output-formatter-cli.js
│   └── score-calculator.js
└── commands/
    ├── config/index.js
    ├── generate/index.js
    ├── manifest/ (3: index, regenerate, validate)
    ├── mcp/ (5: add, index, link, setup, status)
    ├── metrics/ (5: cleanup, index, record, seed, show)
    ├── migrate/ (7: analyze, backup, execute, index, rollback, update-imports, validate)
    ├── pro/index.js
    ├── qa/ (3: index, run, status)
    ├── validate/index.js
    └── workers/ (10: formatters/*, index, info, list, search-*, utils/pagination)
```

### Core (`core/`) — ~100+ arquivos .js

#### config/ (6 .js + 4 .json schemas)
- config-cache.js, config-loader.js, config-resolver.js
- env-interpolator.js, merge-utils.js, migrate-config.js
- schemas/: framework-config, local-config, project-config, user-config (.schema.json)

#### elicitation/ (5 .js)
- agent-elicitation.js, elicitation-engine.js, session-manager.js
- task-elicitation.js, workflow-elicitation.js

#### events/ (3 .js)
- dashboard-emitter.js, index.js, types.js

#### execution/ (11 .js) — **CRÍTICO PARA ADE**
- **autonomous-build-loop.js** — Loop de build autônomo
- **build-orchestrator.js** — Orquestrador de build
- **build-state-manager.js** — Gerenciador de estado
- **context-injector.js** — Injetor de contexto
- parallel-executor.js, parallel-monitor.js
- rate-limit-manager.js, result-aggregator.js
- semantic-merge-engine.js, subagent-dispatcher.js
- wave-executor.js

#### health-check/ (~30 .js)
- engine.js, base-check.js, check-registry.js, index.js
- checks/: deployment/ (6), local/ (9), project/ (9), repository/ (8), services/ (6)
- healers/: backup-manager.js, index.js
- reporters/: console.js, index.js, json.js, markdown.js

#### ideation/ (1 .js)
- ideation-engine.js

#### ids/ (7 .js) — Incremental Decision System
- circuit-breaker.js, framework-governor.js
- incremental-decision-engine.js, index.js
- registry-healer.js, verification-gate.js
- gates/: g1-epic-creation, g2-story-creation, g3-story-validation, g4-dev-context

#### manifest/ (1 .js)
- manifest-validator.js

#### mcp/ (5 .js)
- config-migrator.js, global-config-manager.js, index.js
- os-detector.js, symlink-manager.js

#### memory/ (2 .js)
- gotchas-memory.js
- __tests__/active-modules.verify.js

#### orchestration/ (36 .js + 1 .yaml) — **CRÍTICO**
- **bob-orchestrator.js** — Orchestrador "Bob"
- **master-orchestrator.js** — Orchestrador mestre
- **workflow-orchestrator.js** — Orchestrador de workflows
- agent-invoker.js, bob-status-writer.js, brownfield-handler.js
- checklist-runner.js, cli-commands.js, condition-evaluator.js
- context-manager.js, dashboard-integration.js, data-lifecycle-manager.js
- epic-context-accumulator.js, execution-profile-resolver.js
- executor-assignment.js, gate-evaluator.js, gemini-model-selector.js
- greenfield-handler.js, index.js, lock-manager.js
- message-formatter.js, parallel-executor.js, recovery-handler.js
- session-state.js, skill-dispatcher.js, subagent-prompt-builder.js
- surface-checker.js, task-complexity-classifier.js
- tech-stack-detector.js, terminal-spawner.js, workflow-executor.js
- executors/: epic-3 thru epic-6, epic-executor, index
- bob-surface-criteria.yaml

#### registry/ (5 .js + 1 .json + 1 .md)
- build-registry.js, registry-loader.js, validate-registry.js
- registry-schema.json, service-registry.json, README.md

### Development (`development/`)

#### agents/ (14 agentes, ~40 arquivos)
Cada agente com: `[name].md` + `agent-context.md` + `MEMORY.md`

| Agente | Arquivos |
|--------|----------|
| aios-master | aios-master.md, agent-context.md, MEMORY.md |
| analyst | analyst.md, agent-context.md, MEMORY.md |
| architect | architect.md, agent-context.md, MEMORY.md |
| data-engineer | data-engineer.md, agent-context.md, MEMORY.md |
| dev | dev.md, agent-context.md, MEMORY.md |
| devops | devops.md, agent-context.md, MEMORY.md |
| pm | pm.md, agent-context.md, MEMORY.md |
| po | po.md, agent-context.md, MEMORY.md |
| qa | qa.md, agent-context.md, MEMORY.md |
| sm | sm.md, agent-context.md, MEMORY.md |
| squad-creator | squad-creator.md, agent-context.md, MEMORY.md |
| ux-design-expert | ux-design-expert.md, agent-context.md, MEMORY.md |
| oalanicolas | MEMORY.md (apenas) |
| pedro-valerio | MEMORY.md (apenas) |
| sop-extractor | MEMORY.md (apenas) |
| squad | MEMORY.md (apenas) |

#### agent-teams/ (5 .yaml)
- team-all.yaml, team-fullstack.yaml, team-ide-minimal.yaml
- team-no-ui.yaml, team-qa-focused.yaml

#### tasks/ (~130 arquivos .md + 1 .yaml)
Categorias identificadas:
- **Build/ADE**: build-autonomous, build-resume, build-status, build, build-component
- **Orchestration**: orchestrate, orchestrate-resume, orchestrate-status, orchestrate-stop
- **Dev**: dev-develop-story, dev-apply-qa-fixes, dev-improve-code-quality, etc.
- **QA**: qa-review-story, qa-gate, qa-run-tests, qa-generate-tests, etc. (~17 arquivos)
- **PO**: po-backlog-add, po-close-story, po-manage-story-backlog, etc.
- **Database**: db-* (~15 arquivos)
- **Squad**: squad-creator-* (~11 arquivos)
- **Workflow**: run-workflow, create-workflow, validate-workflow, etc.
- **Yolo**: yolo-toggle.md
- **Blocks** (subdiretório): agent-prompt-template, context-loading, execution-pattern, finalization

#### scripts/ (~75 .js)
Principais:
- **Autonomia**: activation-runtime.js, unified-activation-pipeline.js, workflow-state-manager.js
- **Squad**: squad/ (9 .js: analyzer, designer, downloader, extender, generator, loader, migrator, publisher, validator)
- **Git**: git-wrapper.js, branch-manager.js, commit-message-generator.js
- **Recovery**: rollback-handler.js, conflict-resolver.js, backup-manager.js
- **Dev Context**: dev-context-loader.js, agent-config-loader.js
- **Métricas**: metrics-tracker.js, performance-analyzer.js, usage-tracker.js
- **Templates**: template-engine.js, template-validator.js
- **Elicitation**: elicitation-engine.js, elicitation-session-manager.js
- **Outros**: decision-recorder.js, pattern-learner.js, security-checker.js, etc.

#### templates/
- `service-template/`: 8 arquivos (.ts.hbs, .json, .js)
- `squad-template/`: .gitignore, LICENSE, package.json, tests/
- `squad/`: script-template.js, tool-template.js

---

## 3. .gitignore

Arquivos ignorados no repositório público:
```
.env, .env.local, .env.*.local, *.key, *.pem
node_modules/
dist/, build/, *.log, logs/, coverage/
*.db, *.db-journal
.DS_Store, Thumbs.db, .idea/, *.swp
.aios-core/local/               ← Configs locais do AIOS
.claude/settings.local.json     ← Settings locais do Claude
.aios/install-log.txt           ← Log de instalação
```

**Nota**: `.aios-core/` e `.claude/` NÃO estão no .gitignore (exceto `local/` e `settings.local.json`), significando que todo o framework é commitado no repo.

---

## 4. Contagem por Extensão

| Extensão | Quantidade (estimada) |
|----------|----------------------|
| .js | ~250+ |
| .md | ~180+ |
| .json | ~15+ |
| .yaml | ~8 |
| .cjs | 2 |
| .hbs | 5 |
| .ts.hbs | 4 |
| **TOTAL** | **~470+ arquivos** |

---

## 5. Observações

- O framework é **massivo**: ~470+ arquivos só em `.aios-core/` + `.claude/`
- O hook `synapse-engine.cjs` é o arquivo mais crítico — é o motor de injeção
- Há 12 agentes com prompts completos + 4 diretórios só com MEMORY.md
- ~130 task files — o maior acervo de "comandos" disponíveis
- ~75 scripts JS auxiliares — muitos parecem não ser chamados pelo hook
- O `core/orchestration/` tem 36+ arquivos — sistema de orquestração completo
- O `core/execution/` inclui `autonomous-build-loop.js` — potencial ADE real
