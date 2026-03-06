# BMAD-04 -- Integracao com IDE (Claude Code)

> Analise da camada de integracao do BMAD-METHOD v6.0.3 com Claude Code
> Localizacao: quicktask-bmad/.claude/
> Total de slash commands: **76**

---

## 1. Visao Geral da Integracao

O BMAD-METHOD v6 se integra ao Claude Code exclusivamente atraves da pasta .claude/:

| Componente | Presente | Descricao |
|------------|----------|-----------|
| .claude/commands/ | Sim | 76 arquivos .md de slash commands |
| .claude/settings.local.json | Sim | Permissoes do projeto |
| .claude/rules/ | Nao | Ausente - sem rules files |
| .claude/hooks/ | Nao | Ausente - sem hooks |
| .claude/mcp.json | Nao | Ausente - sem MCP |
| CLAUDE.md | Sim | Do projeto, NAO do BMAD |

A integracao e minimalista: o BMAD injeta apenas slash commands no .claude/commands/. Nao modifica CLAUDE.md, nao cria rules, nao configura hooks nem MCP.

---

## 2. Quantos Slash Commands: 76 Total

### Distribuicao por tipo

| Tipo | Quantidade | Descricao |
|------|------------|-----------|
| Agent Commands | 21 | Carregam persona de agente |
| Workflow Commands | 49 | Executam workflows |
| Task Commands | 6 | Executam tasks standalone |
| **TOTAL** | **76** | |

### Distribuicao por modulo

| Modulo | Agents | Workflows | Tasks | Total |
|--------|--------|-----------|-------|-------|
| Core | 1 | 2 | 6 | 9 |
| BMM | 9 | 23 | 0 | 32 |
| BMB | 3 | 12 | 0 | 15 |
| TEA | 1 | 9 | 0 | 10 |
| CIS | 6 | 4 | 0 | 10 |
| **TOTAL** | **21** | **50** | **6** | **76** |

---

## 3. Lista COMPLETA de Slash Commands

### 3.1 Agent Commands [21]

Todos seguem o mesmo padrao: carregam o arquivo .md do agente e ativam a persona.

#### Core [1]

| Slash Command | Agente | Descricao |
|---------------|--------|-----------|
| /bmad-master | BMad Master | Executor principal e orquestrador de workflows |

#### BMM [9]

| Slash Command | Agente | Descricao |
|---------------|--------|-----------|
| /analyst | Mary - Business Analyst | Pesquisa de mercado, analise competitiva |
| /architect | Winston - Architect | Sistemas distribuidos, cloud, API design |
| /dev | Amelia - Developer | Execucao de stories, TDD |
| /pm | John - Product Manager | Criacao de PRD, discovery |
| /qa | Quinn - QA Engineer | Automacao de testes, coverage |
| /quick-flow-solo-dev | Barry - Quick Flow | Spec e dev rapido, minimo de cerimonia |
| /sm | Bob - Scrum Master | Sprint planning, story preparation |
| /tech-writer | Paige - Technical Writer | Documentacao, diagramas Mermaid |
| /ux-designer | Sally - UX Designer | User research, interaction design |

#### BMB [3]

| Slash Command | Agente | Descricao |
|---------------|--------|-----------|
| /agent-builder | Bond - Agent Building Expert | Criar/editar/validar agentes BMAD |
| /module-builder | Morgan - Module Creation Master | Criar/editar/validar modulos BMAD |
| /workflow-builder | Wendy - Workflow Building Master | Criar/editar/validar workflows BMAD |

#### CIS [6]

| Slash Command | Agente | Descricao |
|---------------|--------|-----------|
| /brainstorming-coach | Carson - Elite Brainstorming | Facilitacao de sessoes de brainstorming |
| /creative-problem-solver | Dr Quinn - Master Problem Solver | TRIZ, Theory of Constraints |
| /design-thinking-coach | Maya - Design Thinking Maestro | Empathy mapping, prototyping |
| /innovation-strategist | Victor - Disruptive Innovation Oracle | Blue Ocean, Jobs-to-be-Done |
| /presentation-master | Caravaggio - Visual Communication | Apresentacoes, Excalidraw |
| /storyteller | Sophia - Master Storyteller | Narrativas, storytelling |

#### TEA [1]

| Slash Command | Agente | Descricao |
|---------------|--------|-----------|
| /tea | Murat - Master Test Architect | Risk-based testing, ATDD, CI/CD |
### 3.2 Workflow Commands [49]

#### Core [2]

| Slash Command | Descricao | Workflow |
|---------------|-----------|---------|
| /brainstorming | Sessoes de brainstorming interativo | core/workflows/brainstorming/workflow.md |
| /party-mode | Discussao multi-agente | core/workflows/party-mode/workflow.md |

#### BMM [23]

| Slash Command | Descricao | Fase |
|---------------|-----------|------|
| /market-research | Pesquisa de mercado | 1-analysis |
| /domain-research | Pesquisa de dominio | 1-analysis |
| /technical-research | Pesquisa tecnica | 1-analysis |
| /create-product-brief | Criar product brief | 1-analysis |
| /create-prd | Criar PRD do zero | 2-planning |
| /validate-prd | Validar PRD | 2-planning |
| /edit-prd | Editar PRD existente | 2-planning |
| /create-ux-design | Criar design UX | 2-planning |
| /create-architecture | Criar arquitetura tecnica | 3-solutioning |
| /create-epics-and-stories | Criar epicos e stories | 3-solutioning |
| /check-implementation-readiness | Checar prontidao | 3-solutioning |
| /sprint-planning | Planejamento de sprint | 4-implementation |
| /sprint-status | Status do sprint | 4-implementation |
| /create-story | Criar story spec | 4-implementation |
| /dev-story | Implementar story | 4-implementation |
| /code-review | Code review adversarial | 4-implementation |
| /retrospective | Retrospectiva pos-epic | 4-implementation |
| /correct-course | Correcao de rota | anytime |
| /quick-spec | Tech spec rapido | anytime |
| /quick-dev | Implementacao rapida | anytime |
| /document-project | Documentar projeto brownfield | anytime |
| /generate-project-context | Gerar contexto para LLM | anytime |
| /qa-generate-e2e-tests | Gerar testes E2E | 4-implementation |

#### BMB [12]

| Slash Command | Descricao |
|---------------|-----------|
| /create-agent | Criar agente BMAD |
| /edit-agent | Editar agente |
| /validate-agent | Validar agente |
| /create-module-brief | Brief de modulo |
| /create-module | Criar modulo completo |
| /edit-module | Editar modulo |
| /validate-module | Validar modulo |
| /create-workflow | Criar workflow |
| /edit-workflow | Editar workflow |
| /validate-workflow | Validar workflow |
| /validate-max-parallel-workflow | Validar workflow paralelo |
| /rework-workflow | Converter para v6 |

#### CIS [4]

| Slash Command | Descricao |
|---------------|-----------|
| /design-thinking | Processo de design thinking |
| /innovation-strategy | Estrategia de inovacao |
| /problem-solving | Resolucao de problemas |
| /storytelling | Narrativas e storytelling |

#### TEA [8]

| Slash Command | Descricao |
|---------------|-----------|
| /teach-me-testing | Ensino progressivo de testing |
| /testarch-atdd | Testes de aceitacao TDD |
| /testarch-automate | Expansao de cobertura |
| /testarch-ci | Pipeline de CI/CD |
| /testarch-framework | Setup de framework |
| /testarch-nfr | Avaliacao de NFRs |
| /testarch-test-design | Design de plano de testes |
| /testarch-test-review | Review de qualidade |
| /testarch-trace | Rastreabilidade |

### 3.3 Task Commands [6]

| Slash Command | Descricao | Modulo |
|---------------|-----------|--------|
| /help | Orientacao de proximos passos | Core |
| /index-docs | Gerar indice de documentos | Core |
| /shard-doc | Fragmentar documentos grandes | Core |
| /editorial-review-prose | Revisao de prosa | Core |
| /editorial-review-structure | Revisao estrutural | Core |
| /review-adversarial-general | Revisao adversarial critica | Core |
---

## 4. Padroes de Slash Commands

### 4.1 Padrao Agent Command

Todos os 21 agent commands seguem o mesmo template:

```
---
name: nome-do-agente
description: descricao do agente
---

<agent-activation CRITICAL=TRUE>
1. LOAD the FULL agent file from project-root/_bmad/[modulo]/agents/[agente].md
2. READ its entire contents
3. FOLLOW every step in the <activation> section
4. DISPLAY the welcome/greeting
5. PRESENT the numbered menu
6. WAIT for user input
</agent-activation>
```

**Mecanismo**: O slash command nao contem a persona. Ele instrui o LLM a carregar o arquivo .md do agente em runtime, ler o XML embutido nele, e seguir as instrucoes de ativacao.

### 4.2 Padrao Workflow Command - Tipo A: Carga Direta

Usado para workflows .md que contem instrucoes diretamente:

```
IT IS CRITICAL THAT YOU FOLLOW THIS COMMAND: LOAD the FULL
@project-root/_bmad/[modulo]/workflows/[path]/workflow.md,
READ its entire contents and follow its directions exactly!
```

Exemplos: /brainstorming, /party-mode, /create-product-brief, /create-prd, /create-agent

### 4.3 Padrao Workflow Command - Tipo B: Via workflow.xml Engine

Usado para workflows .yaml que precisam do engine central:

```
<steps CRITICAL=TRUE>
1. Always LOAD the FULL @project-root/_bmad/core/tasks/workflow.xml
2. READ its entire contents - CORE OS for EXECUTING the workflow-config
3. Pass yaml path as workflow-config parameter to workflow.xml
4. Follow workflow.xml instructions EXACTLY
5. Save outputs after EACH section
</steps>
```

Exemplos: /dev-story, /sprint-planning, /code-review, /testarch-atdd, /storytelling

### 4.4 Padrao Task Command

Usado para tasks standalone:

```
Read the entire task file at: project-root/_bmad/core/tasks/[task].xml
Follow all instructions in the task file exactly as written.
```

Exemplos: /help, /editorial-review-prose, /shard-doc

---

## 5. Settings e Configuracao

### 5.1 settings.local.json

Localizado em .claude/settings.local.json, contem 24 permissoes do **projeto** QuickTask:

- WebSearch, WebFetch para npmjs.com e prisma.io
- Bash: npm, npx prisma, npx tsc, npx eslint, npx vitest, ls, curl
- Nenhuma permissao especifica do BMAD

O BMAD nao injeta permissoes proprias. As permissoes sao do projeto host.

### 5.2 IDE Configuration YAML

Localizado em _bmad/_config/ides/claude-code.yaml:



Minimalista: apenas registra que Claude Code foi configurado. Nenhuma configuracao adicional e necessaria porque os slash commands sao a unica integracao.
---

## 6. CLAUDE.md

O arquivo CLAUDE.md na raiz do projeto NAO e gerado nem modificado pelo BMAD:

Conteudo: Project info (QuickTask REST API, Express 5, Prisma 7, TypeScript), Key Commands (vitest, tsc, eslint, prisma).

O BMAD coloca toda sua configuracao dentro de _bmad/_config/. Nao polui o CLAUDE.md.

---

## 7. Como os Commands Mapeiam para Workflows

### Fluxo de execucao

Usuario digita /slash-command -> .claude/commands/bmad-*.md carregado -> tres caminhos:

1. **Agent Command**: Carrega agente .md, ativa persona, mostra menu, espera input
2. **Workflow .md**: Carrega e segue instrucoes diretamente do workflow.md
3. **Workflow .yaml**: Carrega workflow.xml engine + workflow.yaml config, engine processa steps
4. **Task**: Carrega task .xml/.md, segue instrucoes diretamente

### Mapeamento Command -> Workflow -> Agente via bmad-help.csv

O arquivo _bmad/_config/bmad-help.csv contem o mapeamento completo:

| Campo | Descricao |
|-------|-----------|
| module | Modulo dono do workflow |
| phase | Fase do ciclo: 1-analysis, 2-planning, 3-solutioning, 4-implementation, anytime |
| name | Nome legivel |
| code | Codigo curto de 2 letras |
| sequence | Ordem sugerida dentro da fase |
| workflow-file | Caminho do arquivo de workflow |
| command | Nome do slash command |
| required | Se e obrigatorio no fluxo |
| agent-name | ID do agente designado |
| agent-command | Comando de ativacao do agente |
| description | Descricao do que faz |
| output-location | Onde salva os artefatos |

### Ciclo de vida completo BMM

A sequencia recomendada de slash commands para um projeto greenfield:

1. /bmad-master -- Entrar no BMAD
2. /brainstorming -- Ideacao
3. /market-research, /domain-research, /technical-research -- Pesquisa
4. /create-product-brief -- Product Brief
5. /create-prd -- PRD
6. /validate-prd -- Validar PRD
7. /create-ux-design -- Design UX
8. /create-architecture -- Arquitetura
9. /create-epics-and-stories -- Epicos e Stories
10. /check-implementation-readiness -- Gate de prontidao
11. /sprint-planning -- Planejar sprint
12. /create-story -- Preparar cada story
13. /dev-story -- Implementar story
14. /code-review -- Revisar codigo
15. /retrospective -- Retrospectiva

---

## 8. Agent Customization

Cada agente possui um arquivo de customizacao em _bmad/_config/agents/[modulo]-[agente].customize.yaml:



Permite ao usuario:
- Renomear o agente
- Substituir a persona inteira
- Adicionar acoes criticas
- Injetar memorias persistentes
- Adicionar itens de menu customizados
- Definir prompts customizados

---

## 9. Resumo da Integracao

| Aspecto | Detalhe |
|---------|---------|
| Mecanismo principal | 76 slash commands em .claude/commands/ |
| Padroes de command | 3: Agent, Workflow direto, Workflow via engine |
| Engine central | core/tasks/workflow.xml processa todos .yaml |
| Config do BMAD | _bmad/_config/, nunca .claude/ |
| CLAUDE.md | Intocado pelo BMAD |
| Rules/Hooks/MCP | Nenhum - integracao zero-config |
| Customizacao | 20 arquivos .customize.yaml por agente |
| Versionamento | Tudo versionado no git |
