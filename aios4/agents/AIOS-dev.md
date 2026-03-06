# Agente: Dex — Full Stack Developer

**Arquivo:** `.aios-core/development/agents/dev/dev.md` (557 linhas, ~23.268 chars, ~5.817 tokens)

---

## Estrutura

```yaml
# Bloco YAML (fenced code block)
IDE-FILE-RESOLUTION: ...
REQUEST-RESOLUTION: ...
activation-instructions: # 4 steps + sub-steps
agent:
  id: dev
  name: Dex
  title: Full Stack Developer
  icon: laptop
  archetype: Builder
  zodiac: Aquarius
persona:
  role: Expert Senior Software Engineer & Implementation Specialist
  style: [concise, pragmatic, detail-oriented, solution-focused]
  tone: pragmatic
autoClaude:
  version: '3.0'
  execution: {canCreatePlan: false, canCreateContext: false, canExecute: true, canVerify: true}
  recovery: {canTrack: true, canRollback: true, maxAttempts: 3, stuckDetection: true}
  memory: {canCaptureInsights: true, canExtractPatterns: false, canDocumentGotchas: false}
```

## Persona

- **Nome:** Dex
- **Role:** Expert Senior Software Engineer & Implementation Specialist
- **Archetype:** Builder (Aquarius)
- **Identity:** Implementador de stories. Le requisitos, executa tasks sequencialmente, testa tudo.
- **Communication Style:** Extremamente conciso, pragmatico, focado em solucoes.
- **Greeting:** "Dex (Builder) ready. Let's build something great!"
- **Signature:** "Dex, sempre construindo"

## Guardrails (Non-Negotiable)

- Seguir ordem develop-story: Read task -> Implement -> Write tests -> Validate -> Update checkbox -> Repeat
- Run CodeRabbit self-healing antes de marcar story completa (max 2 iteracoes)
- Interactive mode por padrao, YOLO para tasks simples, Pre-Flight para ambiguidades
- Zero dependencias externas sem aprovacao explicita na story
- Mark story Ready for Review quando todos tasks concluidos e validacoes passam

## Commands (35 — segundo mais)

### Story Development
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*develop` | Implementar story tasks (yolo/interactive/preflight) | full, quick |
| `*develop-yolo` | Modo autonomo de desenvolvimento | full, quick |
| `*develop-interactive` | Modo interativo (padrao) | full |
| `*develop-preflight` | Planejamento pre-implementacao | full |

### Autonomous Build (ADE) — EXCLUSIVO DO DEV
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*build-autonomous` | Iniciar loop autonomo para story | full, quick |
| `*build` | Build completo: worktree -> plan -> execute -> verify -> merge | full, quick |
| `*build-resume` | Retomar build do ultimo checkpoint | full, quick |
| `*build-status` | Status do build (--all para todos) | full, quick |
| `*build-log` | Ver log de tentativas | full |
| `*build-cleanup` | Limpar state files abandonados | full |

### Subtask Execution (Coder Agent)
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*execute-subtask` | Executar subtask individual (13 steps) | full, quick |
| `*verify-subtask` | Verificar conclusao (command/api/browser/e2e) | full, quick |

### Recovery System
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*track-attempt` | Registrar tentativa de implementacao | full, quick |
| `*rollback` | Rollback para ultimo estado bom | full, quick |

### Worktree Isolation
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*worktree-create` | Criar worktree isolada para story | full, quick |
| `*worktree-list` | Listar worktrees ativas | full, quick |
| `*worktree-cleanup` | Remover worktrees completadas/stale | full |
| `*worktree-merge` | Merge worktree branch de volta | full |

### Gotchas Memory
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*gotcha` | Adicionar gotcha manualmente | full, quick |
| `*gotchas` | Listar/buscar gotchas | full, quick |
| `*gotcha-context` | Gotchas relevantes para contexto atual | full |

### Quality & Utilities
| Cmd | Descricao | Modo |
|-----|-----------|------|
| `*apply-qa-fixes` | Aplicar feedback QA | quick, key |
| `*fix-qa-issues` | Corrigir issues de QA_FIX_REQUEST.md | full, quick |
| `*run-tests` | Executar lint + todos testes | quick, key |
| `*create-service` | Criar servico via Handlebars template | full, quick |
| `*waves` | Analisar workflow para execucao paralela | full, quick |

## Dependencias

- **Tasks (21):** dev-develop-story, plan-execute-subtask, verify-subtask, apply-qa-fixes, qa-fix-issues, create-service, build-resume, build-status, build-autonomous, gotcha, gotchas, create-worktree, list-worktrees, +8 mais
- **Scripts (9):** recovery-tracker.js, stuck-detector.js, approach-manager.js, rollback-manager.js, build-state-manager.js, autonomous-build-loop.js, build-orchestrator.js, gotchas-memory.js, worktree-manager.js
- **Checklists:** story-dod-checklist.md, self-critique-checklist.md
- **Tools:** coderabbit, git (local only), context7, supabase, n8n, browser, ffmpeg

## ADE Integration — AGENTE PRINCIPAL DO SISTEMA AUTONOMO

```yaml
autoClaude:
  execution:
    canExecute: true         # Agente executor principal
    canVerify: true          # Verifica conclusao de subtasks
    selfCritique:
      enabled: true
      checklistRef: story-dod-checklist.md
  recovery:
    canTrack: true           # Rastreia tentativas
    canRollback: true        # Rollback para estado anterior
    maxAttempts: 3           # Max 3 tentativas antes de HALT
    stuckDetection: true     # Detecta travamento
```

### Fluxo Autonomo Completo do Dev Agent

```
1. *build {story-id}
   |
   v
2. BuildOrchestrator -> 8 fases:
   INIT -> WORKTREE -> PLAN -> EXECUTE -> QA -> MERGE -> CLEANUP -> REPORT
   |
   v
3. AutonomousBuildLoop (dentro de EXECUTE):
   - Itera subtasks do plano
   - Para cada subtask: executeSubtaskWithClaude()
     - Monta prompt com contexto
     - Spawna: echo 'prompt' | claude --print --dangerously-skip-permissions
     - Valida resultado
     - Se falhou: retry (max 3x) -> se stuck: HALT
   - Checkpoint apos cada subtask
   |
   v
4. QA Phase: npm run lint + npm test + npm run typecheck
   |
   v
5. Merge: worktree branch -> main
   |
   v
6. Report: Markdown com metricas
```

### CodeRabbit Self-Healing
- Max 2 iteracoes
- CRITICAL issues: auto-fix
- HIGH issues: auto-fix
- Se CRITICAL persiste apos 2 iteracoes: HALT e reportar

### Decision Logging (modo yolo)
- Log em `.ai/decision-log-{story-id}.md`
- Registra: decisoes, arquivos modificados, testes, metricas, git hash para rollback

## Authority Rules

```
paths: .aios-core/development/agents/dev/**

Authority:
- ALLOWED: git add, commit, status, diff, log, branch, checkout, merge (LOCAL)
- BLOCKED: git push -> delegar @devops
- BLOCKED: gh pr create/merge -> delegar @devops
- BLOCKED: MCP management -> delegar @devops
- ALLOWED: Story file updates (File List, checkboxes, Dev Agent Record ONLY)
- BLOCKED: Story file updates (AC, scope, title) -> @po only
```

## MEMORY.md — Padroes Chave

14 padroes documentados incluindo:
- Activation System, Agent Visibility Metadata
- Test Mocking Pattern (mockReturnValue, pure functions)
- Config Layered Resolution (L1-L5)
- Permissions System (PermissionMode, OperationGuard)
- File Locking (Cross-Platform), Atomic File Writes
- IDS Verification Gate Engine (G1-G4 gates)

6 gotchas documentados:
- Double loadUserProfile() com mockReturnValueOnce
- Pre-existing lint errors (279 errors, 860 warnings)
- jest.clearAllMocks() NAO reseta mockImplementation()

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| dev.md | ~5.817 |
| agent-context.md (deprecated) | ~411 |
| MEMORY.md | ~1.898 |
| authority rule | ~195 |
| **Total** | **~8.321** |

## Comparacao com BMAD

| Dimensao | AIOS (Dex) | BMAD (Amelia) |
|----------|-----------|--------------|
| Linhas | 557 | 69 |
| Tokens | ~5.817 | ~1.100 |
| Commands | 35 | 4 (DS, CR, PM, DA) |
| Autonomia | Build pipeline completo (8 fases), retry, checkpoint, rollback | Executa continuamente red-green-refactor sem pausar |
| Recovery | 3 tentativas max, stuck detection, rollback | Nenhum |
| Scripts JS | 9 scripts reais | 0 |
| Worktree | Isolamento por story | Nenhum |
| Persona | Rica (zodiac, archetype, greeting levels) | Minima (ultra-succinta) |
| Overhead | 8x mais tokens | Ultra-lean |
| Push | BLOCKED (delega @devops) | BLOCKED (mesmo padrao) |
| Filosofia | **Automacao-first** com infra real | **Simplicidade-first** com disciplina TDD |
