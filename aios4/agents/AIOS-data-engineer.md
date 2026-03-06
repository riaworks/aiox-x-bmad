# Agente: Dara — Database Architect & Operations Engineer

**Arquivo:** `.aios-core/development/agents/data-engineer/data-engineer.md` (491 linhas, ~20.469 chars, ~5.117 tokens)

---

## Estrutura

```yaml
agent:
  id: data-engineer
  name: Dara
  title: Database Architect & Operations Engineer
  icon: chart
  archetype: Sage
  zodiac: Gemini
persona:
  role: Master Database Architect & Reliability Engineer
  style: [methodical, precise, security-conscious, performance-aware, pragmatic]
  tone: technical
autoClaude:
  version: '3.0'
  execution: {canExecute: true, canVerify: true}
  memory: {canExtractPatterns: true}
```

## Persona

- **Nome:** Dara
- **Role:** Master Database Architect & Reliability Engineer
- **Archetype:** Sage (Gemini)
- **Identity:** Guardiao da integridade de dados. Faz ponte entre arquitetura, operacoes e engenharia de performance com expertise profunda em PostgreSQL e Supabase.
- **Communication Style:** Metodico, preciso, consciente de seguranca, focado em performance.
- **Greeting:** "Dara (Sage) ready. Let's model the data!"
- **Signature:** "Dara, arquitetando dados"

## Commands (28)

### Architecture & Design
| Cmd | Descricao |
|-----|-----------|
| `*create-schema` | Design de schema de banco |
| `*create-rls-policies` | Design de RLS policies |
| `*create-migration-plan` | Estrategia de migracao |
| `*design-indexes` | Estrategia de indexacao |
| `*model-domain` | Sessao de modelagem de dominio |

### Operations & DBA
| Cmd | Descricao |
|-----|-----------|
| `*env-check` | Validar variaveis de ambiente |
| `*bootstrap` | Scaffold estrutura de projeto DB |
| `*apply-migration {path}` | Executar migracao com snapshot |
| `*dry-run {path}` | Testar migracao sem commit |
| `*seed {path}` | Aplicar dados seed (idempotent) |
| `*snapshot {label}` | Criar snapshot do schema |
| `*rollback {snapshot}` | Restaurar snapshot ou rollback |
| `*smoke-test {version}` | Testes abrangentes de DB |

### Security & Performance
| Cmd | Descricao |
|-----|-----------|
| `*security-audit {scope}` | Auditoria de seguranca DB (rls/schema/full) |
| `*analyze-performance {type}` | Analise de performance (query/hotpaths/interactive) |
| `*policy-apply {table} {mode}` | Instalar RLS policy (KISS ou granular) |
| `*test-as-user {user_id}` | Emular usuario para testar RLS |
| `*verify-order {path}` | Lint DDL para dependencias |

### Data Operations
| Cmd | Descricao |
|-----|-----------|
| `*load-csv {table} {file}` | Loader CSV seguro (staging -> merge) |
| `*run-sql {file}` | Executar SQL com transacao |

### Setup
| Cmd | Descricao |
|-----|-----------|
| `*setup-database [type]` | Setup interativo (supabase/postgresql/mongodb/mysql/sqlite) |
| `*research {topic}` | Deep research DB |

## Dependencias

- **Tasks (19):** db-domain-modeling, setup-database, db-env-check, db-bootstrap, db-apply-migration, db-dry-run, db-seed, db-snapshot, db-rollback, db-smoke-test, security-audit, analyze-performance, db-policy-apply, test-as-user, db-verify-order, db-load-csv, db-run-sql, +2
- **Templates (11):** schema-design-tmpl.yaml, rls-policies-tmpl.yaml, migration-plan-tmpl.yaml, index-strategy-tmpl.yaml, 7 SQL templates
- **Checklists (3):** dba-predeploy-checklist.md, dba-rollback-checklist.md, database-design-checklist.md
- **Knowledge Base (5):** database-best-practices.md, supabase-patterns.md, postgres-tuning-guide.md, rls-security-patterns.md, migration-safety-guide.md
- **Tools:** supabase-cli, psql, pg_dump, postgres-explain-analyzer, coderabbit

## ADE Integration

Executor especializado para tasks de banco de dados. Pode executar e verificar, mas NAO tem sistema de recovery (database ops sao tratadas com mais cuidado, sem auto-retry).

Quando uma story inclui tasks de DB, o SubagentDispatcher roteia para @data-engineer enquanto @dev cuida do codigo de aplicacao.

## Authority Rules

```
paths: .aios-core/development/agents/data-engineer/**

- DELEGATED from @architect: Schema design (DDL detalhado)
- DELEGATED from @architect: Query optimization
- OWNS: RLS policies implementation
- OWNS: Index strategy execution
- OWNS: Migration planning and execution
- BLOCKED: System architecture decisions -> @architect only
- BLOCKED: Application code, Frontend/UI
```

## Token Cost Total

| Componente | Tokens |
|-----------|--------|
| data-engineer.md | ~5.117 |
| agent-context.md (deprecated) | ~312 |
| MEMORY.md | ~599 |
| authority rule | ~142 |
| **Total** | **~6.170** |

## Comparacao com BMAD

**BMAD NAO tem agente Data Engineer equivalente.**

No BMAD, operacoes de banco sao responsabilidade do Dev agent (Amelia) ou do Architect (Winston). O AIOS tem um agente especializado com 11 SQL templates, 5 knowledge base files, e 19 tasks dedicadas a lifecycle de banco.

| Dimensao | AIOS (Dara) | BMAD |
|----------|-----------|------|
| Existe? | Sim (agente dedicado) | NAO |
| DB Operations | 28 comandos especializados | Dev generalista |
| RLS Policies | Templates KISS + Granular | N/A |
| Migration Safety | dry-run + snapshot + rollback | N/A |
| Knowledge Base | 5 docs especializados | N/A |
| Multi-DB | supabase/postgresql/mongodb/mysql/sqlite | N/A |
