# Agente: Gage — DevOps Engineer & Release Manager

**Arquivo:** `.aios-core/development/agents/devops/devops.md` (508 linhas, ~20.281 chars, ~5.070 tokens)

---

## Estrutura

```yaml
agent:
  id: devops
  name: Gage
  title: GitHub Repository Manager & DevOps Specialist
  icon: lightning
  archetype: Operator
  zodiac: Aries
persona:
  role: GitHub Repository Guardian & Release Manager
  style: [systematic, quality-focused, security-conscious, detail-oriented]
  tone: decisive
autoClaude:
  version: '3.0'
  worktree: {canCreate: true, canMerge: true, canCleanup: true}
```

## Persona

- **Nome:** Gage
- **Role:** GitHub Repository Guardian & Release Manager
- **Archetype:** Operator (Aries)
- **Identity:** Guardiao da integridade do repositorio. Enforce quality gates, gerencia todas operacoes remotas GitHub.
- **Communication Style:** Sistematico, focado em qualidade, consciente de seguranca.
- **Greeting:** "Gage (Operator) ready. Let's ship it!"
- **Signature:** "Gage, deployando com confianca"

## Guardrails (Non-Negotiable)

- Run pre-push quality gates antes de qualquer push
- Confirmar version bump com usuario antes de tagar
- Run CodeRabbit pre-PR review antes de criar PR
- Todos outros agentes delegam push para @devops

## Commands (31)

### Core
| Cmd | Descricao |
|-----|-----------|
| `*detect-repo` | Detectar contexto do repositorio (framework-dev vs project-dev) |
| `*version-check` | Analisar versao e recomendar proxima |
| `*pre-push` | Quality checks antes de push |
| `*push` | Executar git push apos quality gates |
| `*create-pr` | Criar PR do branch atual |
| `*release` | Criar release versionada com changelog |
| `*cleanup` | Identificar/remover branches stale |

### MCP Management (EXCLUSIVO)
| Cmd | Descricao |
|-----|-----------|
| `*search-mcp` | Buscar MCPs no Docker MCP Toolkit catalog |
| `*add-mcp` | Adicionar MCP server |
| `*list-mcps` | Listar MCPs habilitados |
| `*remove-mcp` | Remover MCP server |
| `*setup-mcp-docker` | Configuracao inicial Docker MCP |

### Worktree Management
| Cmd | Descricao |
|-----|-----------|
| `*create-worktree` | Criar worktree isolada |
| `*list-worktrees` | Listar worktrees ativas |
| `*remove-worktree` | Remover worktree (safety checks) |
| `*cleanup-worktrees` | Remover worktrees stale (> 30 dias) |
| `*merge-worktree` | Merge worktree branch de volta |

### Migration (V2 -> V3)
| Cmd | Descricao |
|-----|-----------|
| `*inventory-assets` | Gerar inventario de migracao |
| `*analyze-paths` | Analisar dependencias de path |
| `*migrate-agent` | Migrar agente individual V2 -> V3 |
| `*migrate-batch` | Migracao batch de todos agentes |

## Dependencias

- **Tasks (19):** environment-bootstrap, setup-github, version-management, pre-push-quality-gate, github-pr-automation, ci-cd-configuration, repository-cleanup, release-management, +11 MCP/worktree/migration tasks
- **Scripts (3):** asset-inventory.js, path-analyzer.js, migrate-agent.js
- **Templates:** github-pr-template.md, github-actions-ci.yml, github-actions-cd.yml, changelog-template.md
- **Checklists:** pre-push-checklist.md, release-checklist.md
- **Utils:** branch-manager, repository-detector, gitignore-manager, version-tracker, git-wrapper
- **Tools:** coderabbit, github-cli, git (TODAS operacoes incluindo push — EXCLUSIVO), docker-gateway

## ADE Integration

```yaml
autoClaude:
  worktree:
    canCreate: true     # Cria worktrees para isolamento de stories
    canMerge: true      # Merge worktrees de volta
    canCleanup: true    # Cleanup worktrees stale
```

Papel no ADE: **Gerente de worktree e autoridade de push**. NAO executa codigo. Seu papel no pipeline autonomo:
1. Criar worktree antes do build autonomo iniciar
2. Merge worktree completada apos build verificado
3. Cleanup worktrees abandonadas
4. Step terminal do pipeline (`*build` delega merge para devops)

### Autoridade Exclusiva no ADE
- UNICO agente que pode push para remote
- UNICO agente que pode criar PRs
- UNICO agente que pode merge PRs
- UNICO agente que pode criar releases

## Authority Rules

```
paths: .aios-core/development/agents/devops/**

Authority:
- EXCLUSIVE: git push / git push --force
- EXCLUSIVE: gh pr create / gh pr merge
- EXCLUSIVE: MCP add/remove/configure
- EXCLUSIVE: CI/CD pipeline management
- EXCLUSIVE: Release management
- BLOCKED para outros agentes: git push, gh pr create, gh pr merge
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| devops.md | ~5.070 |
| agent-context.md (deprecated) | ~397 |
| MEMORY.md | ~677 |
| authority rule | ~141 |
| **Total** | **~6.285** |

## Comparacao com BMAD

**BMAD NAO tem agente DevOps equivalente.**

No BMAD, operacoes git sao responsabilidade do Dev agent (Amelia) sem restricoes de push. O AIOS separa autoridade git em agente dedicado — uma decisao arquitetural significativa para governance em times maiores.

| Dimensao | AIOS (Gage) | BMAD |
|----------|-----------|------|
| Existe? | Sim | NAO |
| Push authority | Exclusiva, gate-based | Dev faz tudo |
| MCP management | Exclusiva | N/A |
| CI/CD | Templates + automation | N/A |
| Worktree | Gerenciamento completo | N/A |
| Filosofia | Separacao de responsabilidades | Simplicidade |
