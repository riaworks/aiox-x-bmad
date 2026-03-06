# BMAD-TEA: Test Architecture Enterprise (Modulo TEA)

> Engenharia reversa do modulo TEA do BMAD-METHOD v6.0.3

---

## 1. Visao Geral

O TEA e o modulo mais denso do BMAD v6. Encapsula uma **knowledge base** (41 fragments, ~683 KB), um **agente** (Murat), e **9 workflows** com arquitetura tri-modal.

| Componente | Bytes | ~Tokens |
|---|---|---|
| Agente tea.md | 7.238 | ~1.800 |
| Knowledge Base (41 fragments) | 682.676 | ~170.669 |
| Workflows (MD+YAML) | 872.512 | ~218.128 |
| **TOTAL** | **~1.572 KB** | **~393.085** |

O knowledge loading seletivo carrega apenas 2-5 fragments por sessao (~75-90% economia).

## 2. Agente Murat

- **Nome**: Murat | **Titulo**: Master Test Architect and Quality Advisor
- **Identity**: Risk-based testing, fixture architecture, ATDD, API/UI automation, CI/CD governance
- **Communication**: "Strong opinions, weakly held." Risk calculations e impact assessments.
- **Ativacao**: 11 steps (config.yaml > tea-index.csv > knowledge fragments > greeting > menu > wait)
- **Menu**: MH, CH, TMT, TF, AT, TA, TD, TR, NR, CI, RV, PM, DA
- **Autonomia**: autonomous: true, interactive: false, iterative: true

## 3. Knowledge Base -- 41 Fragments

**Mecanismo**: tea-index.csv (id, name, description, tags, tier, fragment_file) funciona como catalogo.
- **core** (12): fixture-architecture, network-first, data-factories, risk-governance, probability-impact, test-quality, test-levels, test-priorities, test-healing-patterns, selector-resilience, overview, api-request, auth-session, playwright-cli
- **extended** (16): component-tdd, playwright-config, ci-burn-in, selective-testing, error-handling, nfr-criteria, timing-debugging, network-recorder, intercept-network-call, recurse, log, file-utils, burn-in, network-error-monitor, fixtures-composition, adr-quality-readiness
- **specialized** (13): feature-flags, contract-testing, email-auth, visual-debugging, api-testing-patterns, pactjs-utils-overview/consumer/provider/request, pact-mcp

Total: **682.676 bytes**. Fragment maior: contract-testing.md (31.949 bytes).

## 4. Workflows -- Arquitetura Tri-Modal

Cada workflow: workflow.md (entry C/R/V/E) + workflow.yaml (config) + checklist.md + steps-c/ + steps-v/ + steps-e/
Progressive Disclosure: JIT Loading de UM step por vez.

| Workflow | Cmd | Steps Create | Output |
|---|---|---|---|
| Teach Me Testing | TMT | 12 | 7 sessoes educacionais, certificado |
| Test Design | TD | 5+resume | test-design-architecture.md + test-design-qa.md + handoff.md |
| ATDD | AT | 8+resume | atdd-checklist com testes falhando |
| Test Automation | TA | 8+resume | Suite priorizados + DoD |
| Test Review | RV | 8+resume | Review report scoring 0-100 |
| Trace Requirements | TR | 5+resume | Traceability matrix + gate PASS/FAIL |
| Test Framework | TF | 5+resume | Scaffold Playwright/Cypress |
| CI Setup | CI | 4+resume | Pipeline config (GH Actions/GitLab/Azure/Harness) |
| NFR Assessment | NR | 9+resume | NFR report por categoria |

## 5. Configuracao

config.yaml: tea_use_playwright_utils: true, tea_use_pactjs_utils: true, risk_threshold: p1.
Fases: 0-Learning (TMT), 3-Solutioning (TD, TF, CI), 4-Implementation (AT, TA, RV, NR, TR).

## 6. Diferenciais

1. Knowledge Base mais densa do BMAD (41 fragments, ~683 KB)
2. CSV Index como catalogo (selecao por tags/tier)
3. Sub-processos paralelos (ATDD, Test Review)
4. Dual-output mode (Test Design gera docs para dev e QA)
5. Gate decisions formais (PASS/CONCERNS/FAIL/WAIVED)
6. CI templates multi-plataforma (4 plataformas)
7. TEA Academy (7 sessoes, persistence, certificado)
8. Pact/Contract testing nativo com PactFlow MCP
