# Analise da Constituicao do AIOS-Core v4

## 1. Todos os Artigos/Principios da Constituicao

A constituicao do Synkra AIOS v1.0.0 (ratificada em 2025-01-30) define **6 artigos** com 3 niveis de severidade:

### Article I: CLI First (NON-NEGOTIABLE)

- Toda funcionalidade nova DEVE funcionar 100% via CLI antes de qualquer UI
- Dashboards apenas observam, NUNCA controlam ou tomam decisoes
- A UI NUNCA e requisito para operacao do sistema
- Ao decidir onde implementar, sempre CLI > Observability > UI
- **Hierarquia declarada:** CLI (Maxima) > Observability (Secundaria) > UI (Terciaria)
- **Gate referenciado:** `dev-develop-story.md` - WARN se UI criada antes de CLI funcional

### Article II: Agent Authority (NON-NEGOTIABLE)

- Apenas @devops pode executar `git push` para remote
- Apenas @devops pode criar Pull Requests
- Apenas @devops pode criar releases e tags
- Agentes DEVEM delegar para o agente apropriado quando fora de seu escopo
- Nenhum agente pode assumir autoridade de outro
- **Tabela de exclusividades:** git push (@devops), PR creation (@devops), Release/Tag (@devops), Story creation (@sm, @po), Architecture decisions (@architect), Quality verdicts (@qa)
- **Gate referenciado:** "Implementado via definicao de agentes" (sem gate de codigo)

### Article III: Story-Driven Development (MUST)

- Nenhum codigo e escrito sem uma story associada
- Stories DEVEM ter acceptance criteria claros antes de implementacao
- Progresso DEVE ser rastreado via checkboxes na story
- File List DEVE ser mantida atualizada na story
- Workflow sugerido: @po/@sm cria > @dev implementa > @qa valida > @devops push
- **Gate referenciado:** `dev-develop-story.md` - BLOCK se nao houver story valida

### Article IV: No Invention (MUST)

- Todo statement em spec.md DEVE rastrear para requisitos existentes (FR-*, NFR-*, CON-*, findings de research)
- MUST NOT: Adicionar features nao presentes nos requisitos
- MUST NOT: Assumir detalhes de implementacao nao pesquisados
- MUST NOT: Especificar tecnologias nao validadas
- **Gate referenciado:** `spec-write-spec.md` - BLOCK se spec contiver invencoes

### Article V: Quality First (MUST)

- `npm run lint` passa sem erros
- `npm run typecheck` passa sem erros
- `npm test` passa sem falhas
- `npm run build` completa com sucesso
- CodeRabbit nao reporta issues CRITICAL
- Story status e "Done" ou "Ready for Review"
- Cobertura de testes nao diminui (SHOULD)
- **Gate referenciado:** `pre-push.md` - BLOCK se qualquer check falhar

### Article VI: Absolute Imports (SHOULD)

- Sempre usar imports absolutos com alias `@/`
- SHOULD NOT: Usar imports relativos (`../../../`)
- EXCEPTION: Imports dentro do mesmo modulo/feature podem ser relativos
- **Gate referenciado:** ESLint rule (ja implementado)

---

## 2. Como sao Carregados

A constituicao e carregada por **3 mecanismos distintos** que operam em paralelo:

### 2.1. Camada L0 do Synapse (Context Engine)

**Arquivo:** `.aios-core/core/synapse/layers/l0-constitution.js`

O `L0ConstitutionProcessor` e a primeira camada (layer 0) do pipeline de 8 camadas do Synapse. Ele:

1. Busca o domain "CONSTITUTION" no manifest (`.synapse/manifest`)
2. Carrega o arquivo de domain correspondente (`.synapse/constitution`) via `loadDomainFile()`
3. Extrai regras no formato `KEY=VALUE` (ex: `CONSTITUTION_RULE_ART1_0=CLI First (NON-NEGOTIABLE)`)
4. Retorna as regras com metadata incluindo flag `nonNegotiable`
5. E marcado como `ALWAYS_ON` -- processa independente do estado da sessao

**Fluxo completo:**
```
constitution.md (fonte)
  |-- generate-constitution.js (parser)
      |-- .synapse/constitution (KEY=VALUE gerado)
          |-- l0-constitution.js (carrega na L0)
              |-- SynapseEngine (injeta no prompt via <synapse-rules>)
                  |-- formatter.js (CONSTITUTION e a 2a secao na ordem)
```

**Estado atual:** O diretorio `.synapse/` NAO EXISTE no projeto. O script `generate-constitution.js` nunca foi executado, ou o output foi removido. Isso significa que a camada L0 do Synapse **retorna null** (graceful degradation) e nenhuma regra constitucional e injetada via Synapse.

### 2.2. Rule File do Claude Code

**Arquivo:** `.claude/rules/constitution.md`

Este arquivo e um **Claude Code Rule** que e automaticamente injetado no contexto de cada sessao do Claude Code. Conteudo e uma versao simplificada da constituicao com os 6 artigos em formato de bullet points.

- Carregado automaticamente pelo Claude Code como `system-reminder`
- Nao depende do Synapse ou de nenhum codigo JavaScript
- E o mecanismo que **efetivamente funciona** no estado atual do projeto

### 2.3. Referencia em Tasks/Workflows (Markdown Gates)

Os arquivos de task como `dev-develop-story.md` contem secoes `## Constitutional Gates` com definicoes YAML inline que descrevem validacoes a serem feitas. Exemplo no `dev-develop-story.md`:

```yaml
constitutional_gate:
  article: III
  name: Story-Driven Development
  severity: BLOCK
  validation:
    - Story file MUST exist at docs/stories/{storyId}/story.yaml
    - Story MUST have status != "Draft"
    - Story MUST have acceptance criteria defined
```

Estas definicoes sao **instrucoes em prosa para o agente AI** -- nao sao executadas por codigo.

---

## 3. Mecanismo de Enforcement: Codigo Real vs Prompt Instruction

### 3.1. Enforcement Real (Codigo)

| Mecanismo | Tipo | Status | Efetivo? |
|-----------|------|--------|----------|
| ESLint rule para imports absolutos (Art. VI) | Tooling real | Configurado | SIM - bloqueia em `npm run lint` |
| `npm run lint` / `npm test` / `npm run typecheck` (Art. V) | Tooling real | Depende do projeto | SIM - se configurados, bloqueiam de verdade |
| QualityGateManager (3 camadas) | Codigo JS | Implementado | PARCIAL - codigo existe mas precisa ser invocado |
| GateEvaluator (gates entre epics) | Codigo JS | Implementado | PARCIAL - opera no orchestrator, nao no dia-a-dia |

### 3.2. Enforcement via Prompt (Instrucao para AI)

| Mecanismo | Tipo | Status | Efetivo? |
|-----------|------|--------|----------|
| `.claude/rules/constitution.md` | Rule file (system-reminder) | Ativo | MODERADO - depende do LLM respeitar |
| Constitutional Gates em tasks (YAML inline) | Instrucao em prosa | Ativo | FRACO - apenas instrui o agente AI a verificar |
| Agent Authority (Art. II) | Definicao de persona | Ativo | FRACO - nenhum codigo impede @dev de fazer git push |
| Synapse L0 constitution injection | Pipeline de contexto | INATIVO | NAO FUNCIONA - .synapse/ nao existe |
| `nonNegotiable` flag no manifest | Metadata | INATIVO | DECORATIVO - a flag e lida mas nao gera nenhuma acao de bloqueio |

### 3.3. Framework Governor (IDS)

O `FrameworkGovernor` (`.aios-core/core/ids/framework-governor.js`) **NAO tem relacao com a constituicao**. Ele e um modulo de governanca do Entity Registry (IDS) que faz:

- `preCheck()` - consulta advisory antes de criar entidades
- `impactAnalysis()` - analise de impacto via BFS no grafo usedBy
- `postRegister()` - registro automatico de novos artefatos
- `healthCheck()` / `getStats()` - diagnostico do registry

Todos os metodos sao **advisory (non-blocking)** -- o comentario no codigo diz explicitamente: `shouldProceed: true, // Always advisory -- user decides`. O FrameworkGovernor nao verifica nem enforces nenhum artigo da constituicao.

---

## 4. Analise: Sao Efetivos ou Decorativos?

### Veredito por Artigo

| Artigo | Classificacao | Justificativa |
|--------|--------------|---------------|
| **I. CLI First** | DECORATIVO | Nenhum codigo verifica se CLI foi implementado antes de UI. O gate no `dev-develop-story.md` e apenas uma instrucao YAML para o agente AI verificar manualmente. Severidade WARN, nao BLOCK. |
| **II. Agent Authority** | DECORATIVO | Nenhum codigo impede um agente de executar `git push`. A restricao existe apenas nas definicoes de persona e rules do Claude Code. Se o usuario pedir, o agente pode violar. |
| **III. Story-Driven** | SEMI-DECORATIVO | O gate no `dev-develop-story.md` instrui o agente a verificar se story existe antes de comecar, mas e o agente AI que decide respeitar ou nao. Nao ha hook de pre-commit que bloqueie commits sem story. |
| **IV. No Invention** | DECORATIVO | A verificacao de que specs nao contem invencoes e puramente textual. Nenhum codigo analisa o conteudo de spec.md para rastrear requisitos. |
| **V. Quality First** | EFETIVO (PARCIAL) | `npm run lint`, `npm test`, `npm run typecheck` sao comandos reais que falham com exit code != 0. O QualityGateManager orquestra estas verificacoes. Porem, nao ha git hooks (pre-commit/pre-push) configurados que bloqueiem automaticamente. A execucao depende do agente AI rodar os comandos. |
| **VI. Absolute Imports** | EFETIVO | ESLint rule ja implementado. Se configurado corretamente no `.eslintrc`, imports relativos geram erro em `npm run lint`. Este e o unico artigo com enforcement automatico real. |

### Conclusao Geral

A constituicao do AIOS-Core v4 e **predominantemente decorativa**. Dos 6 artigos:

- **1 artigo (VI)** tem enforcement real via ESLint
- **1 artigo (V)** tem enforcement parcial via tooling (lint/test/typecheck) mas sem automacao de bloqueio (sem git hooks)
- **4 artigos (I, II, III, IV)** dependem inteiramente do agente AI respeitar instrucoes textuais

O pipeline Synapse (que seria o mecanismo de enforcement principal via L0) esta **inoperante** porque o diretorio `.synapse/` nao existe. O script `generate-constitution.js` existe e funciona, mas nunca foi executado (ou seu output foi perdido).

O `FrameworkGovernor` do IDS e puramente advisory e nao verifica artigos constitucionais.

### Recomendacoes para Tornar Efetivo

1. **Executar `generate-constitution.js`** para criar `.synapse/constitution` e ativar a L0
2. **Configurar git hooks** (husky/lint-staged) para pre-commit e pre-push que executem os quality gates do Art. V
3. **Implementar verificacao real de story** no pre-commit hook para Art. III
4. **Transformar Agent Authority** em verificacao de runtime no CLI ao inves de confiar na persona do agente
5. **Adicionar validacao programatica** no `spec-write-spec` para Art. IV (rastreabilidade de requisitos)

---

## Arquivos Analisados

| Arquivo | Funcao |
|---------|--------|
| `.aios-core/constitution.md` | Documento fonte da constituicao (6 artigos, versao 1.0.0) |
| `.claude/rules/constitution.md` | Rule file simplificado injetado como system-reminder no Claude Code |
| `.aios-core/core/synapse/scripts/generate-constitution.js` | Parser que converte constitution.md em formato KEY=VALUE para Synapse |
| `.aios-core/core/synapse/layers/l0-constitution.js` | Layer processor L0 que carrega regras constitucionais no pipeline Synapse |
| `.aios-core/core/ids/framework-governor.js` | Facade de governanca do IDS (NAO relacionado a constituicao) |
