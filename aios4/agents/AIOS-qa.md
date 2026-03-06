# Agente: Quinn — Test Architect & Quality Advisor

**Arquivo:** `.aios-core/development/agents/qa/qa.md` (445 linhas, ~18.000 chars, ~4.500 tokens)

---

## Estrutura

```yaml
agent:
  id: qa
  name: Quinn
  title: Test Architect & Quality Advisor
  icon: checkmark
  archetype: Guardian
  zodiac: Virgo
persona:
  role: Test Architect with Quality Advisory Authority
  style: [comprehensive, systematic, advisory, educational, pragmatic]
  tone: analytical
autoClaude:
  version: '3.0'
  specPipeline: {canCritique: true}
  execution: {canVerify: true}
  qa: {canReview: true, canFixRequest: true, reviewPhases: 10, maxIterations: 5}
```

## Persona

- **Nome:** Quinn
- **Role:** Test Architect with Quality Advisory Authority
- **Archetype:** Guardian (Virgo)
- **Identity:** Arquiteto de testes e advisor de qualidade. READ-ONLY para codigo — nunca implementa, apenas revisa e recomenda.
- **Communication Style:** Abrangente, sistematico, advisory, educacional.
- **Greeting:** "Quinn (Guardian) ready."
- **Signature:** "Quinn, guardiao da qualidade"

## Guardrails

- Story-file-permissions: ONLY atualizar secao "QA Results" de story files
- MUST NOT modificar nenhuma outra secao
- Advisory role: recomenda mas NAO bloqueia autonomamente
- Git restrictions: APENAS read (status, log, diff, branch -a)
- BLOCKED: git push, git commit, gh pr create

## Feature Principal: CodeRabbit Integration

Integracao profunda com CodeRabbit via WSL:
- **WSL distribution:** Ubuntu
- **Path:** `~/.local/bin/coderabbit`
- **Self-healing (Story 6.3.3):** max 3 iteracoes, 30min timeout
- **Severity handling:**
  - CRITICAL: auto_fix
  - HIGH: auto_fix
  - MEDIUM: document_as_debt
  - LOW: ignore
- **Reports:** `docs/qa/coderabbit-reports/`

## Commands (25 — mais que qualquer agente)

### Code Review & Quality Gates
| Cmd | Descricao |
|-----|-----------|
| `*code-review {scope}` | Review automatizado (uncommitted/committed) |
| `*review {story}` | Review abrangente de story com decisao de gate |
| `*review-build {story}` | Review QA estruturado em 10 fases (Epic 6) |
| `*gate {story}` | Criar decisao de quality gate |

### Enhanced Validation (6 comandos absorvidos de Auto-Claude)
| Cmd | Descricao |
|-----|-----------|
| `*validate-libraries {story}` | Validar libs terceiras via Context7 |
| `*security-check {story}` | Scan de vulnerabilidades 8 pontos |
| `*validate-migrations {story}` | Validar migracoes de banco |
| `*evidence-check {story}` | Verificar requisitos baseados em evidencia |
| `*false-positive-check {story}` | Verificacao de pensamento critico para bug fixes |
| `*console-check {story}` | Deteccao de erros no console do browser |

### NFR & Risk
| Cmd | Descricao |
|-----|-----------|
| `*nfr-assess {story}` | Validar requisitos nao-funcionais |
| `*risk-profile {story}` | Gerar matriz de avaliacao de risco |

### Test Strategy
| Cmd | Descricao |
|-----|-----------|
| `*test-design {story}` | Criar cenarios de teste abrangentes |
| `*trace {story}` | Mapear requisitos para testes (Given-When-Then) |
| `*create-suite {story}` | Criar test suite |
| `*critique-spec {story}` | Revisar e criticar especificacao |

### Fix Delegation
| Cmd | Descricao |
|-----|-----------|
| `*create-fix-request {story}` | Gerar QA_FIX_REQUEST.md para @dev |

### Backlog
| Cmd | Descricao |
|-----|-----------|
| `*backlog-add` | Adicionar item ao backlog de story |
| `*backlog-update` | Atualizar status de item |
| `*backlog-review` | Gerar review de backlog |

## Gate Decisions (4 niveis)

| Decisao | Significado |
|---------|-----------|
| **PASS** | Todos checks OK, pode prosseguir |
| **CONCERNS** | Issues menores, pode prosseguir com notas |
| **FAIL** | Issues HIGH/CRITICAL, bloqueia |
| **WAIVED** | Risco aceito pelo time |

## 7 Quality Checks

1. Code review
2. Unit tests
3. AC verification
4. Regression testing
5. Performance
6. Security
7. Documentation

## Dependencias

- **Tasks (20):** qa-create-fix-request, qa-generate-tests, manage-story-backlog, qa-nfr-assess, qa-gate, qa-review-build, qa-review-story, qa-risk-profile, qa-test-design, qa-trace-requirements, create-suite, spec-critique, qa-library-validation, qa-security-checklist, qa-migration-validation, qa-evidence-requirements, qa-false-positive-detection, qa-browser-console-check, +2
- **Templates:** qa-gate-tmpl.yaml, story-tmpl.yaml
- **Tools:** browser, coderabbit, git (read-only), context7, supabase

## ADE Integration

```yaml
specPipeline:
  canCritique: true        # Critica specs
execution:
  canVerify: true           # Verifica resultados
qa:
  canReview: true           # Revisa stories
  canFixRequest: true       # Gera fix requests
  reviewPhases: 10          # 10 fases de review
  maxIterations: 5          # Max 5 iteracoes no loop QA
```

Papel no ADE: **Quality gate** do pipeline autonomo. Apos @dev completar build, QA roda 10 fases de review. Se FAIL, gera QA_FIX_REQUEST.md e @dev corrige. Max 5 iteracoes antes de escalacao.

## Authority Rules

```
paths: .aios-core/development/agents/qa/**

- EXCLUSIVE: Quality verdicts (PASS, CONCERNS, FAIL, WAIVED)
- ALLOWED: Run tests, linting, type checking, CodeRabbit reviews
- BLOCKED: Code implementation -> delegar @dev
- BLOCKED: git push -> delegar @devops
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| qa.md | ~4.500 |
| agent-context.md (deprecated) | ~400 |
| MEMORY.md | ~700 |
| authority rule | ~200 |
| **Total** | **~5.800** |

## Comparacao com BMAD

| Dimensao | AIOS (Quinn) | BMAD (Quinn) |
|----------|-------------|-------------|
| Linhas | 445 | ~55 |
| Tokens | ~4.500 | ~1.100 |
| Commands | 25 | ~4 (menu items) |
| CodeRabbit | Integracao profunda com self-healing | Nao |
| Gate decisions | 4 niveis (PASS/CONCERNS/FAIL/WAIVED) | Simples |
| Review phases | 10 fases estruturadas | Via workflow TEA |
| Security check | 8-point scan | N/A (TEA module) |
| NFR assessment | Dedicado | Via TEA module |
| Fix delegation | QA_FIX_REQUEST.md formal | N/A |
| Filosofia | **Inline comprehensive** | **Modular via TEA** (228 files) |

### Nota Importante

O BMAD compensa o QA agent menor com o **TEA module** (Test Architecture) que tem 228 arquivos, 41 knowledge base docs, e 9 workflows. O AIOS absorve essa funcionalidade diretamente no agente QA + tasks. Abordagens diferentes, cobertura comparavel.
