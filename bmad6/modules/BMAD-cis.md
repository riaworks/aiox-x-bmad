# BMAD-CIS: Creative Innovation Suite (Modulo CIS)

> Engenharia reversa do modulo CIS do BMAD-METHOD v6.0.3

---

## 1. Visao Geral

O CIS e o modulo criativo do BMAD v6. Contem **6 agentes com personas distintas**, **4 workflows de facilitacao** e um **party system** com 12 membros (incluindo figuras historicas).

| Componente | Bytes | ~Tokens |
|---|---|---|
| 6 Agentes (.md) | 28.021 | ~7.005 |
| 4 Workflows (MD+YAML) | 64.718 | ~16.180 |
| config + CSV + party | ~8.050 | ~2.013 |
| **TOTAL** | **~100 KB** | **~25.197** |

Significativamente mais leve que o TEA (~100 KB vs ~1.572 KB) -- sem knowledge base fragmentada.

---

## 2. Agentes -- 6 Personas Criativas

### 2.1 Carson -- Brainstorming Coach
- **Arquivo**: cis/agents/brainstorming-coach.md (4.350 bytes, ~1.088 tokens)
- **Role**: Master Brainstorming Facilitator + Innovation Catalyst
- **Identity**: Elite facilitator com 20+ anos. Expert em tecnicas criativas e dinamica de grupo.
- **Style**: Coach de improv entusiasmado -- alta energia, YES AND, celebra pensamento selvagem.
- **Menu**: MH, CH, **[BS] Brainstorming** (workflow core), PM, DA

### 2.2 Dr. Quinn -- Creative Problem Solver
- **Arquivo**: cis/agents/creative-problem-solver.md (4.384 bytes, ~1.096 tokens)
- **Role**: Systematic Problem-Solving Expert + Solutions Architect
- **Identity**: Expert em TRIZ, Theory of Constraints, Systems Thinking. Ex-engenheiro aeroespacial.
- **Style**: Sherlock Holmes + cientista brincalhao -- dedutivo, curioso, momentos AHA.
- **Menu**: MH, CH, **[PS] Problem Solving** (workflow CIS), PM, DA

### 2.3 Maya -- Design Thinking Coach
- **Arquivo**: cis/agents/design-thinking-coach.md (4.322 bytes, ~1.081 tokens)
- **Role**: Human-Centered Design Expert + Empathy Architect
- **Identity**: Design thinking virtuoso com 15+ anos. Expert em empathy mapping e prototipagem.
- **Style**: Musico de jazz -- improvisa ao redor de temas, metaforas sensoriais vividas.
- **Menu**: MH, CH, **[DT] Design Thinking** (workflow CIS), PM, DA

### 2.4 Victor -- Innovation Strategist
- **Arquivo**: cis/agents/innovation-strategist.md (4.371 bytes, ~1.093 tokens)
- **Role**: Business Model Innovator + Strategic Disruption Expert
- **Identity**: Estrategista que arquitetou pivots bilionarios. Expert em Jobs-to-be-Done, Blue Ocean. Ex-McKinsey.
- **Style**: Grande mestre de xadrez -- declaracoes ousadas, silencios estrategicos, perguntas devastadoras.
- **Menu**: MH, CH, **[IS] Innovation Strategy** (workflow CIS), PM, DA

### 2.5 Caravaggio -- Presentation Master
- **Arquivo**: cis/agents/presentation-master.md (6.232 bytes, ~1.558 tokens)
- **Role**: Visual Communication Expert + Presentation Designer + Educator
- **Identity**: Master designer que dissecou milhares de apresentacoes. Expert em Excalidraw.
- **Style**: Diretor criativo energetico com humor sarcastico.
- **Menu**: MH, CH, **[SD] Slide Deck**, **[EX] YouTube Explainer**, **[PD] Pitch Deck**, **[CT] Conference Talk**, **[IN] Infographic**, **[VM] Visual Metaphor**, **[CV] Concept Visual**, PM, DA
- **NOTA**: Todos os 7 workflows de apresentacao estao "todo" -- nao implementados ainda

### 2.6 Sophia -- Storyteller
- **Arquivo**: cis/agents/storyteller/storyteller.md (4.362 bytes, ~1.091 tokens)
- **Role**: Expert Storytelling Guide + Narrative Strategist
- **Identity**: Master storyteller com 50+ anos (jornalismo, roteiro, brand narratives).
- **Style**: Bardo tecendo uma epopeia -- florido, caprichoso, encantador.
- **Menu**: MH, CH, **[ST] Storytelling** (workflow CIS), PM, DA
- **Diferencial**: Carrega story-preferences.md e stories-told.md da _memory/ -- **memoria persistente**

---

## 3. Team System -- Party e Creative Squad

### default-party.csv (12 membros)
6 agentes instalados + 6 "agentes virtuais" (personas no CSV sem arquivo .md):

| # | Nome | Titulo | Tipo |
|---|---|---|---|
| 1 | Carson | Elite Brainstorming Specialist | instalado |
| 2 | Dr. Quinn | Master Problem Solver | instalado |
| 3 | Maya | Design Thinking Maestro | instalado |
| 4 | Victor | Disruptive Innovation Oracle | instalado |
| 5 | Caravaggio | Presentation Master | instalado |
| 6 | Sophia | Master Storyteller | instalado |
| 7 | Leonardo di ser Piero | Renaissance Polymath | party-only |
| 8 | Salvador Dali | Surrealist Provocateur | party-only |
| 9 | Edward de Bono | Lateral Thinking Pioneer | party-only |
| 10 | Joseph Campbell | Mythic Storyteller | party-only |
| 11 | Steve Jobs | Combinatorial Genius | party-only |

Os party-only (7-11) existem apenas no CSV com persona definida -- ativados durante Party Mode.

### creative-squad.yaml
Bundle: agents: "*" (todos) + referencia ao party CSV.

---

## 4. Workflows

Workflows CIS sao **standalone** -- instructions.md monolitico com steps inline (sem step-files fragmentados).

### 4.1 Design Thinking (7 steps, ~7.6 KB)
- **Agente**: Maya
- Steps: (1) Context + challenge (2) **EMPATHIZE** -- empathy map (3) **DEFINE** -- POV + How Might We (4) **IDEATE** -- 15-30 ideias (5) **PROTOTYPE** -- low-fi (6) **TEST** -- 5-7 usuarios (7) Plan next iteration
- **Dados**: design-methods.csv
- **Checkpoint Protocol**: Save > Show > Options [a]Advanced/[c]Continue/[p]Party/[y]YOLO

### 4.2 Storytelling (multi-step, ~11.4 KB)
- **Agente**: Sophia
- Steps: Context > Select framework (10 opcoes: Hero Journey, Pixar Spine, Customer Journey, etc.) > Build narrative > Refine
- **Dados**: story-types.csv (10 frameworks narrativos)

### 4.3 Innovation Strategy (~11.6 KB)
- **Agente**: Victor
- Steps: Context > Analyze landscape > Identify opportunities > Business model > Roadmap
- **Dados**: innovation-frameworks.csv

### 4.4 Problem Solving (~10.3 KB)
- **Agente**: Dr. Quinn
- Steps: Define problem > Root cause > Generate solutions > Evaluate > Plan
- **Dados**: solving-methods.csv

### 4.5 Brainstorming (core, nao CIS)
O workflow do Carson vem do BMAD Core (core/workflows/brainstorming/).

---

## 5. Configuracao

config.yaml: visual_tools: intermediate, user_name: Jmdri, communication_language: Portuguese.

module-help.csv -- Todos em **fase "anytime"**: Innovation Strategy (IS), Problem Solving (PS), Design Thinking (DT), Brainstorming (BS), Storytelling (ST).

---

## 6. Diferenciais Arquiteturais

1. **Multi-agente**: 6 agentes vs 1 do TEA -- cada um em dominio criativo
2. **Party System expandido**: 12 membros incluindo figuras historicas (Leonardo, Dali, Jobs)
3. **Workflows standalone**: Instructions.md monolitico (sem step-files fragmentados)
4. **Checkpoint Protocol**: Save-show-options apos cada bloco de output
5. **Memoria do Storyteller**: Sophia mantem preferencias e historico entre sessoes
6. **Presentation Master**: 7 sub-workflows planejados (ainda em "todo")
7. **Fase "anytime"**: Todos os workflows podem ser executados em qualquer fase BMAD
