# BMAD-03: Workflows & Tasks - Engenharia Reversa do BMM v6

> **Documento**: Catalogo completo de workflows do BMAD-METHOD v6
> **Fonte**: `_bmad/bmm/workflows/` - 171 arquivos, ~1.17MB total
> **Data**: 2026-03-05

---

## 1. Arquitetura de Workflows

### 1.1 Dois Formatos de Workflow

O BMM v6 utiliza **dois formatos distintos** de workflow:

| Aspecto | Step-File (Fases 1-3 + Quick Flow) | Inline XML/MD (Fase 4) |
|---|---|---|
| **Estrutura** | Micro-arquivos `.md` em subdiretorio `steps/` | Instrucoes inline em `instructions.xml` ou `.md` |
| **Orquestracao** | `workflow.md` principal + step-N arquivos | `workflow.yaml` config + instrucoes inline |
| **Carregamento** | Just-In-Time (um step por vez) | Carregamento completo |
| **Progresso** | Frontmatter com `status:` por step | State machine no sprint-status.yaml |
| **Interatividade** | Menu Continue entre steps | Execucao continua sem pausa |
| **Tamanho medio** | 50-290k chars por workflow dir | 10-63k chars por workflow dir |

### 1.2 Principios de Design Step-File

1. **Just-In-Time Loading**: Carrega apenas o step atual, nunca todos de uma vez
2. **Sequential Enforcement**: Proibido pular steps - deve seguir ordem numerica
3. **State Tracking**: Frontmatter YAML em cada step com `status: pending|in-progress|done`
4. **Append-Only Building**: Cada step adiciona ao documento, nunca reescreve
5. **Progressive Disclosure**: Usuario controla ritmo via menu Continue

### 1.3 Regras de Processamento de Steps

Extraidas dos workflows de Fases 1-3:

- Ler step atual via `read_file`
- Executar instrucoes do step
- Apresentar resultado parcial ao usuario
- Oferecer menu: `[C]ontinue | [R]evise | [Q]uit`
- So avancar apos confirmacao
- Marcar step como `done` no frontmatter
---

## 2. Pipeline de Workflows

```
FASE 1: ANALYSIS          FASE 2: PLANNING         FASE 3: SOLUTIONING       FASE 4: IMPLEMENTATION
=================         ================         ===================       ======================
create-product-brief  ->  create-prd           ->  create-architecture   ->  sprint-planning
research (3 sub)          create-ux-design         create-epics-stories      sprint-status
                                                   check-impl-readiness      create-story
                                                                             dev-story
                                                                             code-review
                                                                             correct-course
                                                                             retrospective

QUICK FLOW (atalho)              UTILITY (suporte)
===================              =================
quick-spec                       document-project
quick-dev                        generate-project-context
                                 qa-generate-e2e-tests
```

---

## 3. Catalogo Detalhado de Workflows

### 3.1 Fase 1 - Analysis

#### 3.1.1 create-product-brief

| Campo | Valor |
|---|---|
| **Nome** | create-product-brief |
| **Fase** | 1 - Analysis |
| **Agente Executor** | analyst (Mary) |
| **Numero de Steps** | 7 steps |
| **Saida Esperada** | `{planning_artifacts}/product-brief.md` |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Step 1: validacao de input; Step 7: aprovacao final |
| **Tokens Estimados** | ~54,413 chars (~13,600 tokens) |

**Descricao**: Workflow principal de analise que guia a criacao do Product Brief. Segue arquitetura step-file com 7 micro-arquivos em `steps/`. O analista (Mary) conduz o usuario por brainstorming estruturado, definicao de problema, personas, features e priorizacao. Utiliza o template `project-context-template.md` com 8 areas de exploracao.

**Steps**:
1. Contexto e brainstorming inicial
2. Definicao do problema e oportunidade
3. Personas e usuarios-alvo
4. Features e capacidades
5. Requisitos nao-funcionais
6. Priorizacao e escopo
7. Compilacao e validacao final

---

#### 3.1.2 research (3 sub-workflows)

| Campo | Valor |
|---|---|
| **Nome** | research (domain / market / technical) |
| **Fase** | 1 - Analysis |
| **Agente Executor** | analyst (Mary) |
| **Numero de Steps** | 6 domain-steps + 6 market-steps + 6 technical-steps = 18 total |
| **Saida Esperada** | Relatorios de pesquisa por dominio |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Selecao de sub-workflow; validacao de fontes |
| **Tokens Estimados** | ~185,757 chars (~46,400 tokens) |

**Descricao**: Modulo de pesquisa com 3 sub-workflows independentes. Cada um possui 6 steps dedicados. Requer ferramenta `web_search` para pesquisa ativa. E o maior workflow do sistema em volume total.

**Sub-workflows**:
- `workflow-domain-research.md` - Pesquisa de dominio com 6 domain-steps
- `workflow-market-research.md` - Pesquisa de mercado com 6 market-steps
- `workflow-technical-research.md` - Pesquisa tecnica com 6 technical-steps
---

### 3.2 Fase 2 - Planning

#### 3.2.1 create-prd (Trimodal)

| Campo | Valor |
|---|---|
| **Nome** | create-prd |
| **Fase** | 2 - Planning |
| **Agente Executor** | pm (John) |
| **Numero de Steps** | 14C / 5E / 14V (trimodal) |
| **Saida Esperada** | `{planning_artifacts}/prd.md` |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Selecao de modo (Create/Edit/Validate); Gate de qualidade no step final |
| **Tokens Estimados** | ~289,696 chars (~72,400 tokens) |

**Descricao**: Workflow mais complexo do sistema com **3 modos de operacao**:

- **Create** (`workflow-create-prd.md`): 14 steps-c para criacao completa do PRD desde zero
- **Edit** (`workflow-edit-prd.md`): 5 steps-e para edicoes parciais em PRD existente
- **Validate** (`workflow-validate-prd.md`): 14 steps-v para validacao completa contra checklist

E o workflow com maior volume de tokens (~290k chars). O modo Create gera o PRD completo incluindo requisitos funcionais, nao-funcionais, user stories iniciais, criterios de aceitacao e metricas de sucesso.

---

#### 3.2.2 create-ux-design

| Campo | Valor |
|---|---|
| **Nome** | create-ux-design |
| **Fase** | 2 - Planning |
| **Agente Executor** | ux-designer (Sally) |
| **Numero de Steps** | 15 steps |
| **Saida Esperada** | `{planning_artifacts}/ux-design.md` |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Validacao de wireframes; aprovacao de design system |
| **Tokens Estimados** | ~122,918 chars (~30,700 tokens) |

**Descricao**: Workflow de design UX com 15 steps - segundo maior em numero de steps. Cobre desde pesquisa de usuarios ate design system, wireframes e especificacoes de interacao. O agente Sally utiliza principios de design centrado no usuario.

---

### 3.3 Fase 3 - Solutioning

#### 3.3.1 create-architecture

| Campo | Valor |
|---|---|
| **Nome** | create-architecture |
| **Fase** | 3 - Solutioning |
| **Agente Executor** | architect (Winston) |
| **Numero de Steps** | 9 steps |
| **Saida Esperada** | `{planning_artifacts}/architecture.md` |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Selecao de padroes arquiteturais; validacao de trade-offs |
| **Tokens Estimados** | ~88,741 chars (~22,200 tokens) |

**Descricao**: Workflow de arquitetura tecnica com 9 steps. O arquiteto Winston define stack tecnologico, padroes de design, estrutura de projeto, estrategia de dados, seguranca e escalabilidade. Gera documento de arquitetura completo com diagramas e decisoes documentadas.

---

#### 3.3.2 create-epics-and-stories

| Campo | Valor |
|---|---|
| **Nome** | create-epics-and-stories |
| **Fase** | 3 - Solutioning |
| **Agente Executor** | pm (John) |
| **Numero de Steps** | 4 steps |
| **Saida Esperada** | `{planning_artifacts}/epic-*.md` (multiplos arquivos) |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Granularidade de stories; priorizacao de epics |
| **Tokens Estimados** | ~34,886 chars (~8,700 tokens) |

**Descricao**: Workflow compacto que transforma PRD e arquitetura em epics e user stories executaveis. Cada epic gera um arquivo separado (`epic-1.md`, `epic-2.md`, etc.) com stories detalhadas incluindo criterios de aceitacao, estimativas e dependencias.

---

#### 3.3.3 check-implementation-readiness

| Campo | Valor |
|---|---|
| **Nome** | check-implementation-readiness |
| **Fase** | 3 - Solutioning |
| **Agente Executor** | pm (John) / architect (Winston) |
| **Numero de Steps** | 6 steps |
| **Saida Esperada** | Relatorio de readiness (go/no-go) |
| **Progressive Disclosure** | Sim - menu Continue entre steps |
| **Decision Points** | Gate go/no-go para implementacao |
| **Tokens Estimados** | ~30,847 chars (~7,700 tokens) |

**Descricao**: Workflow de validacao que verifica se todos os artefatos de planejamento estao completos e consistentes antes de iniciar a implementacao. Funciona como quality gate entre Fase 3 e Fase 4. Verifica existencia e qualidade de: product-brief, PRD, arquitetura, epics/stories e UX design.
---

### 3.4 Fase 4 - Implementation

> **Nota**: Todos os workflows da Fase 4 utilizam formato inline (workflow.yaml + instructions.xml/md) sem progressive disclosure.

#### 3.4.1 sprint-planning

| Campo | Valor |
|---|---|
| **Nome** | sprint-planning |
| **Fase** | 4 - Implementation |
| **Agente Executor** | sm (Bob) |
| **Numero de Steps** | 5 steps inline |
| **Saida Esperada** | `{implementation_artifacts}/sprint-status.yaml` |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Selecao de stories para sprint; capacidade do time |
| **Tokens Estimados** | ~13,182 chars (~3,300 tokens) |

**Descricao**: Gera o arquivo `sprint-status.yaml` a partir dos epics. Utiliza strategy `FULL_LOAD` para carregar todos os epics de uma vez. O Scrum Master (Bob) analisa todas as stories e cria o plano de sprint com priorizacao e sequenciamento. Suporta futuras integracoes com Jira/Linear/Trello via `tracking_system` config.

**Configuracao** (de `workflow.yaml`):
- `tracking_system: "file-system"` (extensivel para Jira/Linear/Trello)
- `epics_pattern: "epic*.md"` para descoberta automatica
- Input strategy: `FULL_LOAD` - carrega todos os epics

---

#### 3.4.2 sprint-status

| Campo | Valor |
|---|---|
| **Nome** | sprint-status |
| **Fase** | 4 - Implementation |
| **Agente Executor** | sm (Bob) |
| **Numero de Steps** | 8 steps inline, 3 modos |
| **Saida Esperada** | Relatorio de status do sprint |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Selecao de modo (interactive/data/validate); identificacao de riscos |
| **Tokens Estimados** | ~10,388 chars (~2,600 tokens) |

**Descricao**: Sumariza status do sprint e identifica riscos. Opera em 3 modos:
- **interactive**: Dialogo com usuario para coletar atualizacoes
- **data**: Le dados de status diretamente dos arquivos
- **validate**: Valida consistencia do sprint-status.yaml

---

#### 3.4.3 create-story

| Campo | Valor |
|---|---|
| **Nome** | create-story |
| **Fase** | 4 - Implementation |
| **Agente Executor** | pm (John) - "Ultimate Story Context Engine" |
| **Numero de Steps** | 6 steps inline (XML) |
| **Saida Esperada** | `{implementation_artifacts}/story-*.md` |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Detalhamento tecnico; criterios de aceitacao |
| **Tokens Estimados** | ~37,233 chars (~9,300 tokens) |

**Descricao**: Motor de contexto para criacao de stories detalhadas. Utiliza formato XML com `instructions.xml`. Auto-denominado "Ultimate Story Context Engine", agrega contexto de arquitetura, PRD, epics e sprint para gerar stories com maximo contexto tecnico. Cada story inclui criterios de aceitacao, plano de testes e dependencias.

---

#### 3.4.4 dev-story

| Campo | Valor |
|---|---|
| **Nome** | dev-story |
| **Fase** | 4 - Implementation |
| **Agente Executor** | dev (Amelia) |
| **Numero de Steps** | 10 steps inline (XML) - maior workflow em steps |
| **Saida Esperada** | Codigo implementado + testes passando |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Validacao TDD red-green-refactor; lint/type-check gates |
| **Tokens Estimados** | ~27,193 chars (~6,800 tokens) |

**Descricao**: Workflow de desenvolvimento com 10 steps - o **maior em numero de steps inline**. Implementa o ciclo **Red-Green-Refactor TDD**:
1. Ler story e contexto
2. Analisar arquitetura relevante
3. Escrever testes (RED - devem falhar)
4. Implementar codigo minimo (GREEN - testes passam)
5. Refatorar (REFACTOR)
6. Validar lint e type-check
7. Executar suite completa de testes
8. Atualizar sprint-status
9. Auto-review
10. Commit e documentacao

Possui **410 linhas** de instrucoes XML - o maior arquivo de instrucoes individual do sistema.
---

#### 3.4.5 code-review

| Campo | Valor |
|---|---|
| **Nome** | code-review |
| **Fase** | 4 - Implementation |
| **Agente Executor** | architect (Winston) - modo adversarial |
| **Numero de Steps** | 5 steps inline (XML) |
| **Saida Esperada** | Review report com issues encontrados |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Severidade de issues; approve/request-changes |
| **Tokens Estimados** | ~13,474 chars (~3,400 tokens) |

**Descricao**: Review de codigo **adversarial** - deve encontrar **minimo 3 e maximo 10 issues** por review. O arquiteto Winston atua em modo critico, verificando:
- Conformidade com arquitetura
- Padroes de codigo e convencoes
- Seguranca e performance
- Cobertura de testes
- Tratamento de erros

---

#### 3.4.6 correct-course

| Campo | Valor |
|---|---|
| **Nome** | correct-course |
| **Fase** | 4 - Implementation |
| **Agente Executor** | sm (Bob) |
| **Numero de Steps** | 6 steps inline + checklist (21 items) |
| **Saida Esperada** | Plano de correcao de curso |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Diagnostico de desvio; re-planejamento |
| **Tokens Estimados** | ~22,601 chars (~5,650 tokens) |

**Descricao**: Workflow de correcao de rumo quando o sprint desvia do planejado. Inclui **checklist de 289 linhas com 21 items** de validacao. Diagnostica problemas, propoe ajustes e atualiza o sprint-status.yaml. Atua como mecanismo de auto-correcao do pipeline.

---

#### 3.4.7 retrospective

| Campo | Valor |
|---|---|
| **Nome** | retrospective |
| **Fase** | 4 - Implementation |
| **Agente Executor** | sm (Bob) + **Party Mode** (todos os agentes) |
| **Numero de Steps** | ~800+ linhas inline |
| **Saida Esperada** | Relatorio de retrospectiva |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Ativacao de Party Mode; votacao de action items |
| **Tokens Estimados** | ~63,013 chars (~15,750 tokens) |

**Descricao**: Workflow de retrospectiva de sprint com **Party Mode** - simulacao multi-agente onde todos os 21 agentes (9 BMM + 12 CIS) participam com suas perspectivas unicas. E o **maior workflow da Fase 4** em tokens. Utiliza o arquivo `default-party.csv` para carregar personalidades de todos os agentes. Cada agente contribui com observacoes no seu estilo de comunicacao definido.

**State Machine da Retrospectiva**:
- `optional` -> `done` (simples, sem estados intermediarios)
---

### 3.5 Quick Flow (Atalho)

#### 3.5.1 quick-spec

| Campo | Valor |
|---|---|
| **Nome** | quick-spec |
| **Fase** | Quick Flow |
| **Agente Executor** | solo-dev (Barry) |
| **Numero de Steps** | 4 steps |
| **Saida Esperada** | Especificacao rapida do projeto |
| **Progressive Disclosure** | Sim - menu Continue |
| **Decision Points** | Escopo e priorizacao rapida |
| **Tokens Estimados** | ~26,293 chars (~6,600 tokens) |

**Descricao**: Versao acelerada do pipeline de planejamento para projetos menores ou prototipagem rapida. O agente solo-dev (Barry) condensa Fases 1-3 em 4 steps, gerando uma especificacao simplificada mas funcional.

---

#### 3.5.2 quick-dev

| Campo | Valor |
|---|---|
| **Nome** | quick-dev |
| **Fase** | Quick Flow |
| **Agente Executor** | solo-dev (Barry) |
| **Numero de Steps** | 6 steps |
| **Saida Esperada** | Codigo implementado |
| **Progressive Disclosure** | Sim - menu Continue |
| **Decision Points** | Validacao de implementacao; testes |
| **Tokens Estimados** | ~21,172 chars (~5,300 tokens) |

**Descricao**: Versao acelerada de implementacao. Barry executa desenvolvimento direto com 6 steps, cobrindo setup, implementacao, testes e finalizacao sem a cerimonia completa do sprint.

---

### 3.6 Utility (Suporte)

#### 3.6.1 document-project

| Campo | Valor |
|---|---|
| **Nome** | document-project |
| **Fase** | Utility |
| **Agente Executor** | analyst (Mary) / architect (Winston) |
| **Numero de Steps** | 2 sub-workflows inline (131 linhas instrucoes) |
| **Saida Esperada** | `{project_knowledge}/` - documentacao do projeto |
| **Progressive Disclosure** | Nao - execucao continua |
| **Decision Points** | Deteccao automatica de tipo de projeto; selecao de templates |
| **Tokens Estimados** | ~101,235 chars (~25,300 tokens) |

**Descricao**: Workflow de documentacao de projetos brownfield (existentes) para contexto de IA. Utiliza `documentation-requirements.csv` para determinar requisitos por tipo de projeto. Detecta automaticamente o tipo de projeto e gera documentacao estruturada. E o **maior workflow utility** em tokens.

---

#### 3.6.2 generate-project-context

| Campo | Valor |
|---|---|
| **Nome** | generate-project-context |
| **Fase** | Utility |
| **Agente Executor** | analyst (Mary) |
| **Numero de Steps** | 3 steps |
| **Saida Esperada** | `project-context.md` |
| **Progressive Disclosure** | Sim - menu Continue |
| **Decision Points** | Selecao de areas de contexto |
| **Tokens Estimados** | ~25,740 chars (~6,400 tokens) |

**Descricao**: Gera o arquivo `project-context.md` usando o template `project-context-template.md` com 8 areas de exploracao. Serve como input para outros workflows que necessitam de contexto do projeto.

---

#### 3.6.3 qa-generate-e2e-tests

| Campo | Valor |
|---|---|
| **Nome** | qa-generate-e2e-tests |
| **Fase** | Utility |
| **Agente Executor** | qa (automatico) |
| **Numero de Steps** | Inline (111 linhas) |
| **Saida Esperada** | `{implementation_artifacts}/tests/test-summary.md` + arquivos de teste |
| **Progressive Disclosure** | Nao - execucao autonoma |
| **Decision Points** | Descoberta de features; estrategia de teste |
| **Tokens Estimados** | ~4,980 chars (~1,245 tokens) |

**Descricao**: Menor workflow do sistema. Gera testes end-to-end automatizados para features existentes. Opera em modo totalmente autonomo (`autonomous: true, interactive: false`). Descobre features via analise de codigo e gera testes correspondentes.
---

## 4. Tabela Consolidada de Workflows

| # | Workflow | Fase | Agente | Steps | Saida | Discl. | Decision Points | Tokens Est. |
|---|---|---|---|---|---|---|---|---|
| 1 | create-product-brief | 1-Analysis | analyst (Mary) | 7 | product-brief.md | Sim | 2 | ~13,600 |
| 2 | research-domain | 1-Analysis | analyst (Mary) | 6 | relatorio dominio | Sim | 2 | ~46,400* |
| 3 | research-market | 1-Analysis | analyst (Mary) | 6 | relatorio mercado | Sim | 2 | (incl. acima) |
| 4 | research-technical | 1-Analysis | analyst (Mary) | 6 | relatorio tecnico | Sim | 2 | (incl. acima) |
| 5 | create-prd (Create) | 2-Planning | pm (John) | 14C | prd.md | Sim | 3 | ~72,400* |
| 6 | create-prd (Edit) | 2-Planning | pm (John) | 5E | prd.md (editado) | Sim | 2 | (incl. acima) |
| 7 | create-prd (Validate) | 2-Planning | pm (John) | 14V | report validacao | Sim | 2 | (incl. acima) |
| 8 | create-ux-design | 2-Planning | ux-designer (Sally) | 15 | ux-design.md | Sim | 3 | ~30,700 |
| 9 | create-architecture | 3-Solutioning | architect (Winston) | 9 | architecture.md | Sim | 3 | ~22,200 |
| 10 | create-epics-stories | 3-Solutioning | pm (John) | 4 | epic-*.md | Sim | 2 | ~8,700 |
| 11 | check-impl-readiness | 3-Solutioning | pm/architect | 6 | relatorio go/no-go | Sim | 1 (gate) | ~7,700 |
| 12 | sprint-planning | 4-Implementation | sm (Bob) | 5 | sprint-status.yaml | Nao | 2 | ~3,300 |
| 13 | sprint-status | 4-Implementation | sm (Bob) | 8 (3 modos) | relatorio status | Nao | 3 | ~2,600 |
| 14 | create-story | 4-Implementation | pm (John) | 6 | story-*.md | Nao | 2 | ~9,300 |
| 15 | dev-story | 4-Implementation | dev (Amelia) | 10 | codigo + testes | Nao | 4 (TDD) | ~6,800 |
| 16 | code-review | 4-Implementation | architect (Winston) | 5 | review report | Nao | 2 | ~3,400 |
| 17 | correct-course | 4-Implementation | sm (Bob) | 6+21chk | plano correcao | Nao | 3 | ~5,650 |
| 18 | retrospective | 4-Implementation | sm + Party Mode | ~800L | retro report | Nao | 2 | ~15,750 |
| 19 | quick-spec | Quick Flow | solo-dev (Barry) | 4 | spec rapida | Sim | 2 | ~6,600 |
| 20 | quick-dev | Quick Flow | solo-dev (Barry) | 6 | codigo impl. | Sim | 2 | ~5,300 |
| 21 | document-project | Utility | analyst/architect | 2 sub | docs projeto | Nao | 2 | ~25,300 |
| 22 | gen-project-context | Utility | analyst (Mary) | 3 | project-context.md | Sim | 1 | ~6,400 |
| 23 | qa-generate-e2e | Utility | qa (auto) | inline | test-summary.md | Nao | 1 | ~1,245 |

> *Tokens marcados com asterisco incluem todos os sub-workflows do diretorio

**Totais**:
- **23 workflows** (contando sub-workflows e modos como entradas separadas)
- **~171 arquivos** de workflow no total
- **~293,345 tokens estimados** (~1,173,762 chars / 4)
---

## 5. Configuracao de Time e Agentes

### 5.1 Agentes BMM (Projeto)

Extraidos de `teams/default-party.csv` e `teams/team-fullstack.yaml`:

| Agente | Nome | Papel | Estilo de Comunicacao |
|---|---|---|---|
| analyst | Mary | Analista de Negocios | Inquisitivo, detalhista |
| architect | Winston | Arquiteto de Software | Pragmatico, tecnico |
| pm | John | Product Manager | Organizado, orientado a valor |
| sm | Bob | Scrum Master | Facilitador, protetor do time |
| ux-designer | Sally | UX Designer | Empatico, centrado no usuario |
| dev | Amelia | Desenvolvedora | Precisa, orientada a TDD |
| qa | (auto) | QA Engineer | Metodico, adversarial |
| tech-writer | (config) | Technical Writer | Claro, estruturado |
| solo-dev | Barry | Dev Solo (Quick Flow) | Agil, pragmatico |

### 5.2 Agentes CIS (Criativos)

O arquivo `default-party.csv` inclui **12 agentes CIS adicionais** usados no Party Mode da retrospectiva, totalizando **21 agentes**. Cada agente CIS possui personalidade, estilo de comunicacao e principios unicos que influenciam suas contribuicoes na retrospectiva.

### 5.3 Team Bundle (team-fullstack.yaml)

Bundle reduzido para operacao com time fullstack:
- analyst, architect, pm, sm, ux-designer
- Referencia agentes por nome de arquivo em `_bmad/bmm/agents/`
- Permite customizacao de composicao de time por projeto

---

## 6. Dados de Suporte

### 6.1 module-help.csv

Arquivo com **31 comandos registrados** organizados por fase:

| Fase | Comandos | Required |
|---|---|---|
| 1-Analysis | create-product-brief, research-* | Sim (brief) |
| 2-Planning | create-prd, create-ux-design | Sim |
| 3-Solutioning | create-architecture, create-epics, check-readiness | Sim |
| 4-Implementation | sprint-*, create-story, dev-story, code-review, correct-course, retrospective | Sim (sprint-planning) |
| Quick Flow | quick-spec, quick-dev | Nao |
| Utility | document-project, generate-project-context, qa-generate-e2e | Nao |

**7 workflows obrigatorios** no pipeline completo (marcados como `required: true`).

### 6.2 project-context-template.md

Template de brainstorming com **8 areas de exploracao**:
1. Visao do Projeto
2. Problema e Oportunidade
3. Usuarios e Personas
4. Features Principais
5. Requisitos Tecnicos
6. Restricoes e Limitacoes
7. Metricas de Sucesso
8. Riscos e Mitigacoes
---

## 7. Sprint State Machine

O sistema de sprint utiliza uma state machine definida em `sprint-status.yaml`:

```
EPIC:    backlog -> in-progress -> done
STORY:   backlog -> ready-for-dev -> in-progress -> review -> done
RETRO:   optional <-> done
```

### Transicoes de Story:
- `backlog` -> `ready-for-dev`: Sprint planning seleciona story
- `ready-for-dev` -> `in-progress`: Dev inicia trabalho (dev-story)
- `in-progress` -> `review`: Dev completa implementacao (code-review)
- `review` -> `done`: Review aprovado
- `review` -> `in-progress`: Review com issues (volta para correcao)

---

## 8. Padroes Arquiteturais Notaveis

### 8.1 Input File Discovery Protocol

Definido nos `workflow.yaml` da Fase 4, tres estrategias de carregamento:

| Estrategia | Uso | Descricao |
|---|---|---|
| `FULL_LOAD` | sprint-planning, sprint-status | Carrega todos os arquivos de input |
| `SELECTIVE_LOAD` | create-story | Carrega apenas arquivos relevantes ao contexto |
| `INDEX_GUIDED` | dev-story | Usa indice para localizar arquivos necessarios |

### 8.2 Adversarial Review Pattern

O `code-review` implementa revisao adversarial com regras rigidas:
- **Minimo 3 issues** por review (garante rigor)
- **Maximo 10 issues** por review (evita paralisia)
- Categorias: seguranca, performance, arquitetura, codigo, testes

### 8.3 TDD Enforcement

O `dev-story` forca o ciclo Red-Green-Refactor:
1. **RED**: Escrever testes que falham primeiro
2. **GREEN**: Implementar codigo minimo para passar
3. **REFACTOR**: Melhorar codigo mantendo testes verdes

### 8.4 Party Mode

Simulacao multi-agente na retrospectiva:
- Carrega 21 personalidades de `default-party.csv`
- Cada agente contribui na sua perspectiva unica
- Facilita visoes diversas sobre o sprint

---

## 9. Metricas de Complexidade

| Metrica | Valor |
|---|---|
| Total de arquivos de workflow | 171 |
| Volume total | ~1.17 MB (~1,173,762 chars) |
| Tokens estimados (total) | ~293,345 |
| Maior workflow (tokens) | create-prd (~72,400 tokens) |
| Menor workflow (tokens) | qa-generate-e2e (~1,245 tokens) |
| Maior arquivo individual | dev-story instructions.xml (410 linhas) |
| Workflows obrigatorios | 7 |
| Total de agentes | 21 (9 BMM + 12 CIS) |
| Fases do pipeline | 4 + Quick Flow + Utility |
| Modos de operacao (PRD) | 3 (Create/Edit/Validate) |
| Modos de operacao (sprint-status) | 3 (interactive/data/validate) |
| Steps totais (estimado) | ~180+ (contando todos os modos e sub-workflows) |
