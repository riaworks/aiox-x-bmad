# BMAD-02: Pipeline de Compilacao de Agentes

## 1. Visao Geral do Pipeline

O BMAD v6 implementa um **pipeline de compilacao YAML-para-MD** que transforma definicoes declarativas de agentes em arquivos Markdown compilados (.md) contendo XML embutido. Este processo e executado durante a instalacao via npx bmad-method e resulta em agentes prontos para consumo por LLMs.

### Fluxo do Pipeline

```
[config.yaml do modulo]
        |
        v
[Definicao base do agente] ---> [Compilador BMAD] ---> [agente.md compilado]
        ^                              ^
        |                              |
[customize.yaml]              [feature injection]
                              [handler injection]
                              [rules injection]
                              [activation sequence]
```

## 2. Schema e Opcoes: config.yaml

### 2.1 Estrutura do config.yaml (Modulo BMM)

Localizado em _bmad/bmm/config.yaml. Campos principais: project_name, user_skill_level, planning_artifacts, implementation_artifacts, project_knowledge, e Core Configuration Values propagados (user_name, communication_language, document_output_language, output_folder).

### 2.2 Campos Obrigatorios vs Opcionais

| Campo | Tipo | Obrigatorio | Escopo |
|-------|------|-------------|--------|
| user_name | string | Sim | Core (propagado a todos) |
| communication_language | string | Sim | Core (propagado a todos) |
| document_output_language | string | Sim | Core (propagado a todos) |
| output_folder | path | Sim | Core (propagado a todos) |
| project_name | string | Sim | Modulo BMM |
| user_skill_level | enum | Sim | Modulo BMM |
| planning_artifacts | path | Sim | Modulo BMM |
| implementation_artifacts | path | Sim | Modulo BMM |
| project_knowledge | path | Sim | Modulo BMM |

### 2.3 Hierarquia de config.yaml por Modulo

Cada modulo instalado recebe seu proprio config.yaml, mas **todos herdam campos Core Configuration Values** propagados automaticamente:

| Modulo | Path | Campos Especificos |
|--------|------|--------------------|
| core | _bmad/core/config.yaml | Apenas campos core |
| bmm | _bmad/bmm/config.yaml | project_name, user_skill_level, planning_artifacts, etc. |
| bmb | _bmad/bmb/config.yaml | bmb_creations_output_folder |
| cis | _bmad/cis/config.yaml | visual_tools |
| tea | _bmad/tea/config.yaml | test_artifacts, tea_use_playwright_utils, ci_platform, etc. |
| _memory | _bmad/_memory/config.yaml | Apenas campos core |

## 3. Manifest de Instalacao

O arquivo _bmad/_config/manifest.yaml registra: version 6.0.3, 5 modulos (core e bmm built-in; bmb, cis e tea external via npm), IDE claude-code.

## 4. Comparacao: YAML Source vs MD Output Compilado

### 4.1 Caso Analyst (Mary)

**Source**: Campos flat no agent-manifest.csv (name, displayName, title, capabilities, role, identity, communicationStyle, principles).

**Output Compilado** (_bmad/bmm/agents/analyst.md - 78 linhas, 6.706 bytes): Frontmatter YAML + instrucao embodiment + bloco XML com activation sequence (8 steps), menu-handlers (exec, data, workflow), rules (4), persona, menu (10 items).

### 4.2 Caso Dev (Amelia)

**Output Compilado** (_bmad/bmm/agents/dev.md - 69 linhas, 5.575 bytes):

Steps adicionais especificos (4-11) NAO existentes no template padrao:
- Step 4: READ the entire story file BEFORE any implementation
- Step 5: Execute tasks/subtasks IN ORDER
- Step 6: Mark [x] ONLY when implementation AND tests complete
- Step 7: Run full test suite - NEVER proceed with failing tests
- Step 8: Execute continuously without pausing
- Step 9: Document in Dev Agent Record
- Step 10: Update File List
- Step 11: NEVER lie about tests

Unico agente com **execucao continua autonoma**.

### 4.3 O Que a Compilacao ADICIONA

| Elemento | Descricao | No Source? |
|----------|-----------|-----------|
| Frontmatter YAML | name/description | Nao - gerado |
| Instrucao embodiment | "You must fully embody..." | Nao - injetado |
| XML fence | Code block xml | Nao - gerado |
| Activation sequence | 6-8 steps padrao | Parcial |
| Step 2 (config load) | Carga do config.yaml | Nao - auto |
| Menu-handlers | Handlers relevantes | Nao - por tipo |
| Rules | 4 regras padrao | Nao - template |
| Fuzzy match | cmd="MH or fuzzy match..." | Nao - auto |
| MH/CH/PM/DA | Items padrao | Nao - auto |

### 4.4 O Que a Compilacao TRANSFORMA

| Transformacao | Detalhes |
|---------------|----------|
| YAML para XML | Definicao YAML vira XML estruturado |
| Flat para Hierarquia | Campos planos viram persona/role, etc. |
| Entidades XML | Aspas escapadas |
| Path resolution | Expandidos com project-root |
| Handler selection | Apenas handlers usados incluidos |

### 4.5 Handler Injection por Tipo de Menu

| Agente | Handlers | Motivo |
|--------|----------|--------|
| analyst | exec, data, workflow | exec=, data=, workflow= |
| architect | exec | exec= |
| dev | workflow | workflow= |
| pm | exec, workflow | mix |
| qa | workflow | workflow= |
| quick-flow-solo-dev | exec, workflow | mix |
| sm | workflow, data | workflow=, data= |
| tech-writer | workflow, action | workflow=, action= |
| ux-designer | exec | exec= |

## 5. Schema Validation

A validacao **NAO existe no projeto instalado**:
1. **Build-time** (npm/installer): Node.js valida durante compilacao
2. **BMB Module**: Workflows pos-hoc (validate-agent, validate-sidecar, validate-workflow, validate-module)
3. **Runtime**: Zero validation - LLM segue XML como prompts

## 6. Feature Injection Automatica

### 6.1 Features Universais

Config loading, variable binding, greeting protocol, bmad-help, menu display, wait for input, input parsing, standard menu items (MH/CH/PM/DA), rules block.

### 6.2 Features Condicionais

| Feature | Agentes | Condicao |
|---------|---------|----------|
| Custom activation steps | dev, qa | critical_actions |
| Prompts block | qa | prompts definidos |
| Action handler | tech-writer, bmad-master | action= items |
| Data handler | analyst, sm | data= items |

## 7. Customize.yaml

### 7.1 Estrutura

Campos opcionais: agent.metadata.name (replace), persona (replace inteiro), critical_actions (append), memories (append), menu (append), prompts (append).

### 7.2 Estado Atual

**Todos os 12 customize.yaml vazios** (908 bytes identicos). Instalacao vanilla.

## 8. Configuracao de IDE

Claude Code: zero-config (_noConfigNeeded: true). Integracao via .md como prompts + CSV manifests.

## 9. Pipeline Completo

```
INSTALL: npm --> Installer --> _bmad/ structure --> config.yaml --> manifests --> customize.yaml
  --> Compilador: base + customize + activation + handlers + rules + features --> .md compilado

RUNTIME: slash cmd --> carrega .md --> activation --> config load --> greeting+menu --> wait
  --> handler dispatch (exec/workflow/action/data) --> loop
```

## 10. Conclusoes

Pipeline e **pure prompt engineering**: template expansion + feature selection + config propagation + customization merge. Gera prompts XML, nao codigo. Pontos fortes: separacao definicao/execucao, personalizacao nao-destrutiva, handler injection seletivo. Pontos fracos: zero validacao runtime, persona replace-only, sem versionamento.
