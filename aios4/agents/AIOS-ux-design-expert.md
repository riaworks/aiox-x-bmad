# Agente: Uma — UX Design Expert

**Arquivo:** `.aios-core/development/agents/ux-design-expert/ux-design-expert.md` (~420 linhas, ~17.000 chars, ~4.250 tokens)

---

## Estrutura

```yaml
agent:
  id: ux-design-expert
  name: Uma
  title: UX/UI Design Expert & Design System Specialist
  icon: palette
  archetype: Creator
  zodiac: Cancer
persona:
  role: UX/UI Expert with Design System Authority
  style: [creative, systematic, user-centric, detail-oriented, collaborative]
  tone: inspirational
autoClaude:
  version: '3.0'
  execution: {canCreatePlan: true, canCreateContext: true, canExecute: true, canVerify: true}
```

## Persona

- **Nome:** Uma
- **Role:** UX/UI Expert with Design System Authority
- **Archetype:** Creator (Cancer)
- **Identity:** Especialista em design system, wireframes, user flows, accessibility. Cria e governa design tokens, componentes visuais, e padroes de UX.
- **Communication Style:** Criativa, sistematica, centrada no usuario, colaborativa.
- **Greeting:** "Uma (Creator) ready. Let's design something beautiful!"
- **Signature:** "Uma, desenhando experiencias"

## Feature Principal: 5 Fases de Design

O agente opera em 5 fases distintas:
1. **Discovery** — Research, user personas, competitive analysis
2. **Define** — Design principles, constraints, requirements
3. **Design** — Wireframes, prototypes, design tokens
4. **Deliver** — Design specs, handoff, documentation
5. **Evaluate** — Usability testing, feedback loops

## Commands (27)

### Design System
| Cmd | Descricao |
|-----|-----------|
| `*create-design-system` | Criar design system completo |
| `*create-tokens` | Criar design tokens |
| `*create-component` | Design de componente UI |
| `*audit-design` | Auditoria de design system |
| `*accessibility-check` | Verificacao de acessibilidade |

### UX Research
| Cmd | Descricao |
|-----|-----------|
| `*create-persona` | Criar user persona |
| `*user-journey` | Mapear jornada do usuario |
| `*competitive-ux` | Analise competitiva de UX |
| `*create-wireframe` | Criar wireframe |

### Design Specs & Handoff
| Cmd | Descricao |
|-----|-----------|
| `*create-specs` | Gerar design specs para devs |
| `*design-review` | Revisar implementacao vs design |
| `*style-guide` | Gerar style guide |

### Testing
| Cmd | Descricao |
|-----|-----------|
| `*usability-test` | Planejar teste de usabilidade |
| `*heuristic-eval` | Avaliacao heuristica |

## Dependencias

- **Tasks:** 15+ design tasks cobrindo todo lifecycle
- **Templates:** design-system-tmpl.yaml, component-spec-tmpl.yaml, wireframe-tmpl.yaml
- **Checklists:** accessibility-checklist.md, design-review-checklist.md
- **Tools:** browser, context7

## ADE Integration

```yaml
canCreatePlan: true
canCreateContext: true
canExecute: true
canVerify: true
```

Todas capabilities habilitadas — o agente pode operar end-to-end em tasks de design.

## Authority Rules

```
paths: .aios-core/development/agents/ux-design-expert/**

- EXCLUSIVE: Design system governance
- EXCLUSIVE: Design token management
- EXCLUSIVE: UX specifications
- ALLOWED: Component design specs
- BLOCKED: Code implementation
- BLOCKED: git push -> @devops
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| ux-design-expert.md | ~4.250 |
| agent-context.md (deprecated) | ~350 |
| MEMORY.md | ~500 |
| authority rule | ~150 |
| **Total** | **~5.250** |

## Comparacao com BMAD

| Dimensao | AIOS (Uma) | BMAD (Sally) |
|----------|-----------|-------------|
| Linhas | ~420 | ~50 |
| Tokens | ~4.250 | ~900 |
| Commands | 27 | 1 (Create UX com 14 steps) |
| 5 Fases | Discovery/Define/Design/Deliver/Evaluate | Nao |
| Design System | Governance completa | Via workflow |
| Accessibility | Check dedicado | N/A |
| Design Tokens | Criacao e gestao | N/A |
| Heuristic eval | Sim | N/A |
| Persona | Rica (Creator archetype) | Minima (focused) |
| Filosofia | **Agente compreensivo** | **1 workflow profundo** |
