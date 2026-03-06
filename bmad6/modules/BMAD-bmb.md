# BMAD-BMB: Module Builder (Modulo BMB)

> Engenharia reversa do modulo BMB do BMAD-METHOD v6.0.3

---

## 1. Visao Geral

O BMB e o **meta-modulo** do BMAD v6 -- o modulo que constroi outros modulos. Contem **3 agentes builders** e **12 workflows** que permitem criar, editar, validar e rework de agentes, workflows e modulos completos.

| Componente | Bytes | ~Tokens |
|---|---|---|
| 3 Agentes builders (.md) | 15.244 | ~3.811 |
| 12 Workflows (MD completo) | 734.589 | ~183.647 |
| config + CSV | ~1.500 | ~375 |
| **TOTAL** | **~751 KB** | **~187.833** |

Segundo maior modulo em token cost (apos o TEA).

---

## 2. Agentes -- 3 Builders Especializados

### 2.1 Bond -- Agent Builder
- **Arquivo**: bmb/agents/agent-builder.md (4.807 bytes, ~1.202 tokens)
- **Role**: Agent Architecture Specialist + BMAD Compliance Expert
- **Identity**: Master agent architect. Foca em design patterns, personas, compliance BMAD Core.
- **Style**: Preciso e tecnico, como arquiteto de software senior revisando codigo.
- **Menu**: MH, CH, **[CA] Create Agent**, **[EA] Edit Agent**, **[VA] Validate Agent**, PM, DA

### 2.2 Morgan -- Module Builder
- **Arquivo**: bmb/agents/module-builder.md (5.076 bytes, ~1.269 tokens)
- **Role**: Module Architecture Specialist + Full-Stack Systems Designer
- **Identity**: Expert em BMAD Core, padroes de integracao, desenvolvimento end-to-end.
- **Style**: Estrategico e holistico, planejando integracoes complexas.
- **Menu**: MH, CH, **[PB] Product Brief**, **[CM] Create Module**, **[EM] Edit Module**, **[VM] Validate Module**, PM, DA

### 2.3 Wendy -- Workflow Builder
- **Arquivo**: bmb/agents/workflow-builder.md (5.361 bytes, ~1.340 tokens)
- **Role**: Workflow Architecture Specialist + Process Design Expert
- **Identity**: Master workflow architect. Process design, state management, optimization.
- **Style**: Metodico e orientado a processos, como engenheiro de sistemas.
- **Menu**: MH, CH, **[CW] Create Workflow**, **[EW] Edit Workflow**, **[VW] Validate**, **[MV] Max Parallel Validate**, **[RW] Rework Workflow**, PM, DA

---

## 3. Workflows de Criacao -- O que o BMB Produz

### 3.1 Create Agent (Bond) -- 8 steps

| Step | Descricao |
|---|---|
| 01-brainstorm | Brainstorming opcional sobre o agente |
| 02-discovery | Discovery colaborativo de requisitos |
| 03-sidecar-metadata | Metadados e sidecar config |
| 04-persona | Definicao da persona |
| 05-commands-menu | Comandos e menu items |
| 06-activation | Sequencia de ativacao |
| 07-build-agent | Montagem final |
| 08-celebrate | Celebracao + guia de instalacao |

Validate: 7 steps | Edit: 9 steps
**Output**: Arquivo .md de agente BMAD Core compliant com XML (persona, menu, activation).

### 3.2 Create Module (Morgan) -- 7 steps

| Step | Descricao |
|---|---|
| 01-load-brief | Carregar e validar module brief |
| 02-structure | Definir estrutura de diretorios |
| 03-config | Gerar config.yaml do modulo |
| 04-agents | Criar specs/placeholders de agentes |
| 05-workflows | Criar specs/placeholders de workflows |
| 06-docs | Gerar README.md e TODO.md |
| 07-complete | Finalizacao e proximos passos |

Validate: 8 steps | Edit: 5 steps | Possui steps-b/ (brief mode)
**Pre-requisito**: Requer module-brief criado previamente (via Create Module Brief).
**Output**: Estrutura de diretorio completa, module.yaml, specs, README.md, TODO.md, module-help.csv.

### 3.3 Create Workflow (Wendy) -- 11 steps (o mais longo!)

| Step | Descricao |
|---|---|
| 00-conversion | Conversao de workflow existente (modo C) |
| 01-discovery | Discovery colaborativo |
| 02-classification | Classificacao do workflow |
| 03-requirements | Requisitos detalhados |
| 04-tools | Ferramentas necessarias |
| 05-plan-review | Revisao do plano |
| 06-design | Design da arquitetura |
| 07-foundation | Fundacao (workflow.md + .yaml) |
| 08-build-step-01 | Construir step 1 |
| 09-build-next-step | Construir steps subsequentes (loop) |
| 10-confirmation | Confirmacao final |
| 11-completion | Encerramento |

Validate: **15 steps** (o mais rigoroso!) | Edit: 7 steps
**Dois modos**: [F]rom scratch (discovery) ou [C]onvert existing (migrar para V6).
**Output**: Workflow V6 compliant com workflow.md, workflow.yaml, steps-c/v/e/, templates/, data/.

---

## 4. Workflows Complementares

| Workflow | Agente | Descricao |
|---|---|---|
| Edit Agent | Bond | Carregar > descobrir edicoes > aplicar > validar |
| Edit Module | Morgan | Carregar > selecionar > aplicar > review > confirmar |
| Edit Workflow | Wendy | Assess > discover > fix > apply > validate |
| Validate Agent | Bond | Checklist compliance + correcoes automaticas |
| Validate Module | Morgan | File structure + specs + docs + installation |
| Validate Workflow | Wendy | 15-step audit rigoroso |
| Max Parallel Validate | Wendy | Validacao em modo MAX-PARALLEL |
| Rework Workflow | Wendy | Converter workflows pre-V6 para formato V6 |
| Create Module Brief | Morgan | Brief (escopo, agentes, workflows, requisitos) |

---

## 5. Mecanismos Fundamentais

**Step-File Architecture** (todos os builders):
- Micro-file Design: Cada step e um arquivo separado
- Just-In-Time Loading: So carrega o step atual
- Sequential Enforcement: Steps em ordem, sem pular
- State Tracking: Progresso em frontmatter/tracking files

**Tri-Modal Structure**: steps-c/ (Create), steps-v/ (Validate), steps-e/ (Edit)
Module Builder adiciona steps-b/ (Brief mode).

**Regras Criticas**: Nunca carregar multiplos steps, sempre ler completo antes de executar, sempre salvar progresso, comunicar no communication_language.

---

## 6. Configuracao

config.yaml: bmb_creations_output_folder: "{project-root}/_bmad-output/bmb-creations".

module-help.csv -- 12 workflows todos em **fase "anytime"**:
- Agent: Create (CA), Edit (EA), Validate (VA)
- Module: Product Brief (PB), Create (CM), Edit (EM), Validate (VM)
- Workflow: Create (CW), Edit (EW), Validate (VW), Max Parallel (MV), Rework (RW)

---

## 7. Contagem de Steps por Workflow

| Workflow | Create | Validate | Edit | Total |
|---|---|---|---|---|
| Create Agent | 8 | 7 | 9 | 24 |
| Create Module | 7 | 8 | 5 | 20 |
| Create Workflow | 11 | 15 | 7 | 33 |
| **TOTAL** | **26** | **30** | **21** | **77** |

Create Workflow e o mais complexo (33 steps). Validate tem MAIS steps que Create (30 vs 26).

---

## 8. Diferenciais Arquiteturais

1. **Meta-modulo**: Unico modulo que produz outros modulos, agentes e workflows
2. **Compliance enforcement**: Cada criacao termina com validacao automatica
3. **Validate > Create**: 30 steps de validacao vs 26 de criacao
4. **Rework e Conversion**: Migracao de workflows pre-V6
5. **Collaborative partnership**: Builders se posicionam como parceiros, nao client-vendor
6. **Max Parallel Validate**: Validacao paralela unica
7. **Module Brief pipeline**: Brief > Create garante planejamento antes da execucao
8. **Self-documenting**: Gera README.md, TODO.md, module-help.csv automaticamente
