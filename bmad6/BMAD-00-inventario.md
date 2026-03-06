# BMAD-METHOD v6 -- Inventario Completo da Instalacao

> Engenharia reversa do framework BMAD-METHOD v6.0.3
> Instalacao: _bmad/ dentro de quicktask-bmad/
> Data da instalacao: 2026-02-25
> IDE configurada: Claude Code
> Total geral de arquivos: **656**

---

## 1. Arvore Completa de Diretorios

_bmad/ contem 656 arquivos distribuidos em 7 modulos:

| Modulo   | Arquivos | Descricao                          |
|----------|----------|------------------------------------|
| _config  | 28       | Manifestos, customizacao, IDE      |
| _memory  | 4        | Memoria persistente de agentes     |
| core     | 27       | Engine central, tasks, workflows   |
| bmm      | 185      | BMad Method - ciclo de vida SDLC   |
| bmb      | 153      | BMad Builder - meta-construcao     |
| tea      | 228      | Test Architecture Enterprise       |
| cis      | 31       | Creative Intelligence Suite        |
| **TOTAL**| **656**  |                                    |

### Estrutura _config/ [28 arquivos]

- agents/ -- 20 arquivos customize.yaml, um por agente
- custom/ -- pasta vazia para customizacoes futuras
- ides/ -- claude-code.yaml
- manifest.yaml -- manifesto principal v6.0.3
- agent-manifest.csv -- 21 agentes
- files-manifest.csv -- 655 arquivos com hashes SHA-256
- workflow-manifest.csv -- 51 workflows
- task-manifest.csv -- 7 tasks
- tool-manifest.csv -- vazio
- bmad-help.csv -- 56 entradas de help

### Estrutura _memory/ [4 arquivos]

- config.yaml
- storyteller-sidecar/stories-told.md
- storyteller-sidecar/story-preferences.md
- tech-writer-sidecar/documentation-standards.md

### Estrutura core/ [27 arquivos]

- agents/bmad-master.md
- tasks/ -- 7 arquivos: workflow.xml, help.md, shard-doc.xml, editorial-review-prose.xml, editorial-review-structure.xml, review-adversarial-general.xml, index-docs.xml
- workflows/advanced-elicitation/ -- 2 arquivos
- workflows/brainstorming/ -- 12 arquivos, 8 steps
- workflows/party-mode/ -- 7 arquivos, 3 steps

### Estrutura bmm/ [185 arquivos]

- agents/ -- 9 agentes: analyst, architect, dev, pm, qa, sm, tech-writer, ux-designer, quick-flow-solo-dev
- data/ -- 1 arquivo
- teams/ -- 2 arquivos
- workflows/1-analysis/create-product-brief/ -- 9 arquivos, 7 steps
- workflows/1-analysis/research/ -- 22 arquivos com 3x6 steps
- workflows/2-plan-workflows/create-prd/ -- 44 arquivos com 15c+5e+14v steps
- workflows/2-plan-workflows/create-ux-design/ -- 17 arquivos, 15 steps
- workflows/3-solutioning/check-implementation-readiness/ -- 8 arquivos, 6 steps
- workflows/3-solutioning/create-architecture/ -- 13 arquivos, 9 steps
- workflows/3-solutioning/create-epics-and-stories/ -- 6 arquivos, 4 steps
- workflows/4-implementation/ -- code-review[3], correct-course[3], create-story[4], dev-story[3], retrospective[2], sprint-planning[4], sprint-status[2]
- workflows/bmad-quick-flow/ -- quick-dev[7,6steps], quick-spec[6,4steps]
- workflows/document-project/ -- 13 arquivos
- workflows/generate-project-context/ -- 5 arquivos, 3 steps
- workflows/qa-generate-e2e-tests/ -- 3 arquivos

### Estrutura bmb/ [153 arquivos]

- agents/ -- 3: agent-builder, module-builder, workflow-builder
- workflows/agent/ -- 41 arquivos: 8c+9e+7v steps, 12 data, 2 templates
- workflows/module/ -- 42 arquivos: 14b+8c+5e+8v steps, 4 data, 2 templates
- workflows/workflow/ -- 60 arquivos: 13c+7e+15v steps, 15 data, 5 templates

### Estrutura tea/ [228 arquivos]

- agents/tea.md
- teams/default-party.csv
- testarch/knowledge/ -- 40 arquivos de conhecimento sobre testing
- workflows/testarch/ -- 185 arquivos nos 9 sub-workflows:
  atdd[20], automate[19], ci[20], framework[16], nfr-assess[22],
  teach-me-testing[28], test-design[20], test-review[21], trace[19]

### Estrutura cis/ [31 arquivos]

- agents/ -- 6: brainstorming-coach, creative-problem-solver, design-thinking-coach, innovation-strategist, presentation-master, storyteller
- teams/ -- 2 arquivos
- workflows/ -- design-thinking[5], innovation-strategy[5], problem-solving[5], storytelling[5]
---

## 2. Lista Completa de Arquivos com Tamanho

### Top 30 maiores arquivos por linhas

| # | Arquivo | Linhas | Chars | Modulo |
|---|---------|--------|-------|--------|
| 1 | bmm/workflows/4-implementation/retrospective/instructions.md | 1.444 | 60.743 | BMM |
| 2 | bmm/workflows/document-project/workflows/full-scan-instructions.md | 1.106 | 43.027 | BMM |
| 3 | tea/testarch/knowledge/contract-testing.md | 979 | 31.949 | TEA |
| 4 | tea/workflows/testarch/teach-me-testing/workflow-plan-teach-me-testing.md | 950 | 35.016 | TEA |
| 5 | tea/testarch/knowledge/api-testing-patterns.md | 915 | 27.891 | TEA |
| 6 | tea/testarch/knowledge/feature-flags.md | 750 | 23.958 | TEA |
| 7 | tea/testarch/knowledge/selective-testing.md | 732 | 22.572 | TEA |
| 8 | tea/testarch/knowledge/playwright-config.md | 730 | 21.956 | TEA |
| 9 | tea/testarch/knowledge/error-handling.md | 725 | 23.678 | TEA |
| 10 | tea/testarch/knowledge/email-auth.md | 721 | 25.274 | TEA |
| 11 | tea/workflows/testarch/trace/trace-template.md | 708 | 21.899 | TEA |
| 12 | tea/testarch/knowledge/ci-burn-in.md | 675 | 21.000 | TEA |
| 13 | tea/testarch/knowledge/nfr-criteria.md | 670 | 27.340 | TEA |
| 14 | tea/testarch/knowledge/test-quality.md | 664 | 25.244 | TEA |
| 15 | tea/workflows/testarch/trace/checklist.md | 647 | 21.919 | TEA |
| 16 | tea/testarch/knowledge/test-healing-patterns.md | 644 | 22.032 | TEA |
| 17 | tea/testarch/knowledge/risk-governance.md | 615 | 21.574 | TEA |
| 18 | _config/files-manifest.csv | 613 | 97.844 | _config |
| 19 | tea/testarch/knowledge/probability-impact.md | 601 | 19.801 | TEA |
| 20 | tea/workflows/testarch/automate/checklist.md | 582 | 23.667 | TEA |
| 21 | tea/testarch/knowledge/api-request.md | 563 | 17.692 | TEA |
| 22 | tea/testarch/knowledge/auth-session.md | 548 | 16.763 | TEA |
| 23 | tea/testarch/knowledge/selector-resilience.md | 527 | 20.311 | TEA |
| 24 | tea/testarch/knowledge/network-recorder.md | 527 | 16.026 | TEA |
| 25 | tea/testarch/knowledge/visual-debugging.md | 524 | 17.419 | TEA |
| 26 | tea/testarch/knowledge/data-factories.md | 500 | 15.831 | TEA |
| 27 | bmm/workflows/1-analysis/research/technical-steps/step-06-research-synthesis.md | 487 | 21.056 | BMM |
| 28 | tea/testarch/knowledge/network-first.md | 486 | 16.813 | TEA |
| 29 | tea/testarch/knowledge/component-tdd.md | 486 | 16.635 | TEA |
| 30 | bmm/workflows/1-analysis/research/market-steps/step-06-research-completion.md | 476 | 19.090 | BMM |

### Arquivos CSV principais

| Arquivo | Linhas | Chars | Descricao |
|---------|--------|-------|-----------|
| _config/files-manifest.csv | 613 | 97.844 | Inventario com hashes SHA-256 |
| _config/bmad-help.csv | 64 | 22.017 | Mapa de comandos 56 entradas |
| _config/agent-manifest.csv | 21 | 16.272 | 21 agentes registrados |
| _config/workflow-manifest.csv | 51 | 10.876 | 51 workflows |
| bmm/teams/default-party.csv | 20 | 11.223 | Times BMM |
| core/workflows/brainstorming/brain-methods.csv | 61 | 16.265 | Metodos brainstorming |
| bmb/workflows/agent/data/communication-presets.csv | 61 | 10.104 | Presets comunicacao |
| bmm/module-help.csv | 31 | 9.213 | Help BMM |

### Arquivos XML

| Arquivo | Linhas | Chars | Descricao |
|---------|--------|-------|-----------|
| core/tasks/workflow.xml | 234 | 13.089 | ENGINE CENTRAL |
| bmm/workflows/4-implementation/dev-story/instructions.xml | 410 | 21.827 | Dev story |
| bmm/workflows/4-implementation/create-story/instructions.xml | 346 | 19.052 | Create story |
| bmm/workflows/4-implementation/code-review/instructions.xml | 226 | 10.485 | Code review |
| core/tasks/editorial-review-structure.xml | 207 | 13.497 | Review estrutural |
| core/workflows/advanced-elicitation/workflow.xml | 117 | 6.889 | Elicitacao avancada |
---

## 3. Mapa: Arquivo Lido por Agente/Workflow

### 21 Agentes

| Agente | Modulo | Arquivo | Slash |
|--------|--------|---------|-------|
| BMad Master | core | core/agents/bmad-master.md | /bmad-master |
| Mary - Analyst | bmm | bmm/agents/analyst.md | /analyst |
| Winston - Architect | bmm | bmm/agents/architect.md | /architect |
| Amelia - Dev | bmm | bmm/agents/dev.md | /dev |
| John - PM | bmm | bmm/agents/pm.md | /pm |
| Quinn - QA | bmm | bmm/agents/qa.md | /qa |
| Barry - Quick Flow | bmm | bmm/agents/quick-flow-solo-dev.md | /quick-flow-solo-dev |
| Bob - SM | bmm | bmm/agents/sm.md | /sm |
| Paige - Tech Writer | bmm | bmm/agents/tech-writer/tech-writer.md | /tech-writer |
| Sally - UX Designer | bmm | bmm/agents/ux-designer.md | /ux-designer |
| Bond - Agent Builder | bmb | bmb/agents/agent-builder.md | /agent-builder |
| Morgan - Module Builder | bmb | bmb/agents/module-builder.md | /module-builder |
| Wendy - Workflow Builder | bmb | bmb/agents/workflow-builder.md | /workflow-builder |
| Carson - Brainstorming | cis | cis/agents/brainstorming-coach.md | /brainstorming-coach |
| Dr Quinn - Problem Solver | cis | cis/agents/creative-problem-solver.md | /creative-problem-solver |
| Maya - Design Thinking | cis | cis/agents/design-thinking-coach.md | /design-thinking-coach |
| Victor - Innovation | cis | cis/agents/innovation-strategist.md | /innovation-strategist |
| Caravaggio - Presentation | cis | cis/agents/presentation-master.md | /presentation-master |
| Sophia - Storyteller | cis | cis/agents/storyteller/storyteller.md | /storyteller |
| Murat - TEA | tea | tea/agents/tea.md | /tea |

### 7 Tasks core

| Task | Arquivo | Via |
|------|---------|-----|
| workflow.xml | core/tasks/workflow.xml | Engine de todos os .yaml |
| help | core/tasks/help.md | /help |
| editorial-review-prose | core/tasks/editorial-review-prose.xml | /editorial-review-prose |
| editorial-review-structure | core/tasks/editorial-review-structure.xml | /editorial-review-structure |
| review-adversarial-general | core/tasks/review-adversarial-general.xml | /review-adversarial-general |
| shard-doc | core/tasks/shard-doc.xml | /shard-doc |
| index-docs | core/tasks/index-docs.xml | /index-docs |

---

## 4. Estimativa de Tokens por Modulo

> Regra: 1 token aprox 4 chars

| Modulo | Chars | Tokens | Linhas | Arquivos |
|--------|-------|--------|--------|----------|
| **core** | 187.050 | ~46.763 | 3.866 | 27 |
| **bmm** | 1.243.247 | ~310.812 | 32.058 | 185 |
| **bmb** | 766.901 | ~191.725 | 23.493 | 153 |
| **tea** | 1.573.187 | ~393.297 | 48.087 | 228 |
| **cis** | 129.991 | ~32.498 | 2.591 | 31 |
| **_config** | 168.116 | ~42.029 | - | 28 |
| **_memory** | 6.579 | ~1.645 | - | 4 |
| **TOTAL** | **4.075.071** | **~1.018.768** | **111.967** | **656** |



---

## 5. Conteudo Completo de .claude/

- **settings.local.json**: 24 regras de permissao do projeto QuickTask, nao do BMAD
- **CLAUDE.md**: Do projeto QuickTask, nao do BMAD. O BMAD nao modifica o CLAUDE.md
- **76 Slash Commands**: 21 agent + 55 workflow/task
- **Ausentes**: Rules files, Hooks, MCP configs

---

## 6. Gitignore vs Presente

.gitignore: node_modules, dist, .env, prisma/*.db

_bmad/ e .claude/ sao 100% versionados. _bmad-output/ e criada em runtime.

---

## 7. Resumo Estatistico Final

| Metrica | Valor |
|---------|-------|
| Total de arquivos | **656** |
| Total de linhas | **111.967** |
| Total de caracteres | **4.075.071** |
| Tokens estimados | **~1.018.768** ~1M |
| Tipos de arquivo | .md 552, .yaml 64, .csv 28, .xml 10, .json 1, .groovy 1 |
| Modulos | 5: core, bmm, bmb, tea, cis |
| Agentes | 21 |
| Workflows | 51 |
| Tasks | 7 |
| Slash commands | 76 |
| Versao | 6.0.3 |
