# BMAD-01: Core Engine - Engenharia Reversa Completa

> **Framework:** BMAD-METHOD v6.0.3
> **Componente:** Core Engine (`_bmad/core/`)
> **Data da analise:** 2026-03-05
> **Metodo:** Leitura exaustiva de todos os arquivos fonte

---

## 1. INVENTARIO DE COMPONENTES

### 1.1 Tabela Mestra

| Arquivo | Linhas | Bytes | Formato | Classificacao |
|---------|--------|-------|---------|---------------|
| core/tasks/workflow.xml | 234 | 13.089 | XML | PROMPT ENGINEERING (engine) |
| core/agents/bmad-master.md | 56 | 4.780 | MD+XML | PROMPT ENGINEERING (orquestrador) |
| core/tasks/help.md | 86 | 4.360 | Markdown | PROMPT ENGINEERING (roteamento) |
| core/tasks/shard-doc.xml | 107 | 5.789 | XML | PROMPT ENG + CLI bridge |
| core/tasks/editorial-review-prose.xml | 101 | 6.321 | XML | PROMPT ENGINEERING (review) |
| core/tasks/editorial-review-structure.xml | 207 | 13.497 | XML | PROMPT ENGINEERING (review) |
| core/tasks/review-adversarial-general.xml | 48 | 2.307 | XML | PROMPT ENGINEERING (review) |
| core/tasks/index-docs.xml | 64 | 2.394 | XML | PROMPT ENGINEERING (utilitario) |
| core/workflows/party-mode/workflow.md | 194 | 5.725 | Markdown | PROMPT ENGINEERING (workflow) |
| core/workflows/party-mode/steps/step-01-agent-loading.md | 138 | 5.172 | Markdown | PROMPT ENGINEERING |
| core/workflows/party-mode/steps/step-02-discussion-orchestration.md | 187 | 6.633 | Markdown | PROMPT ENGINEERING |
| core/workflows/party-mode/steps/step-03-graceful-exit.md | 168 | 7.111 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/workflow.md | 58 | 3.084 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/brain-methods.csv | 61 | 16.265 | CSV | DADOS (60 tecnicas) |
| core/workflows/brainstorming/template.md | 15 | 245 | Markdown | TEMPLATE |
| core/workflows/brainstorming/steps/step-01-setup.md | 197 | ~7.500 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-01b-*.md | 122 | ~4.600 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-02a-*.md | 225 | ~8.500 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-02b-*.md | 237 | ~9.000 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-02c-*.md | 209 | ~7.900 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-02d-*.md | 264 | ~10.000 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-03-facilitation.md | 399 | ~15.100 | Markdown | PROMPT ENGINEERING |
| core/workflows/brainstorming/steps/step-04-organization.md | 303 | ~11.500 | Markdown | PROMPT ENGINEERING |
| core/workflows/advanced-elicitation/workflow.xml | 117 | 6.889 | XML | PROMPT ENGINEERING |
| core/workflows/advanced-elicitation/methods.csv | 51 | 9.911 | CSV | DADOS (50 metodos) |
| **TOTAL** | **3.848** | **~184.573** | -- | -- |

### 1.2 Tokens Estimados por Componente

Regra de estimativa: 1 token ~= 4 caracteres (bytes em ASCII/UTF-8 simples).

| Componente | Bytes | Tokens Estimados |
|-----------|-------|-----------------|
| workflow.xml (engine principal) | 13.089 | ~3.272 |
| bmad-master.md (orquestrador) | 4.780 | ~1.195 |
| Tasks (help, shard, editorial x2, adversarial, index) | 34.668 | ~8.667 |
| Party Mode (workflow + 3 steps) | 24.641 | ~6.160 |
| Brainstorming (workflow + template + CSV + 8 steps) | 91.295 | ~22.824 |
| Advanced Elicitation (workflow + CSV) | 16.800 | ~4.200 |
| **TOTAL CORE ENGINE** | **~184.573** | **~46.143** |

**Observacao critica:** Em execucao real, o LLM NUNCA carrega tudo de uma vez. O design usa progressive disclosure -- cada step e carregado sob demanda pelo micro-file architecture. Pico realista de instrucao por turno: **~8.000-15.000 tokens** (vs ~46.000 se carregasse tudo de uma vez).

---
## 2. WORKFLOW.XML -- O CORACAO DO SISTEMA

### 2.1 Dados Tecnicos

- **Arquivo:** `_bmad/core/tasks/workflow.xml`
- **Linhas:** 234 (exatas)
- **Bytes:** 13.089
- **Formato:** XML com tags semanticas customizadas
- **Classificacao:** PROMPT ENGINEERING -- nao e codigo executavel

### 2.2 O Que REALMENTE Faz

O workflow.xml e o **interpretador universal de workflows do BMAD**. Ele nao e parseado por nenhum XML parser ou runtime computacional -- e **lido inteiramente como prompt** pelo LLM, que entao **simula** um engine de execucao de workflows.

O LLM recebe o texto do workflow.xml como instrucao, e a partir dele:

1. Interpreta tags XML como diretivas de comportamento
2. Simula um state machine (Load -> Process -> Complete)
3. Avalia condicoes via compreensao semantica (nao via evaluator booleano)
4. Gerencia fluxo de steps sequencialmente ou via branching
5. Controla checkpoints de output e interacao com usuario

**Define 5 componentes fundamentais:**
- (1) Regras criticas ("Always read COMPLETE files", "Execute ALL steps IN EXACT ORDER", "NEVER skip a step")
- (2) Fluxo macro de 3 fases (Load/Initialize, Process Each Step, Completion)
- (3) Linguagem de tags suportadas (action, check, ask, goto, invoke-*)
- (4) Protocolos reutilizaveis (discover_inputs, execution modes)
- (5) Modos de execucao (normal vs yolo)

### 2.3 Fluxo Completo de Execucao

```
ENTRADA: Usuario seleciona workflow (ou task direta)
    |
    v
[FASE 1: LOAD / INITIALIZE]
    |
    +---> Ler arquivo workflow (*.md ou *.yaml)
    |       |
    |       +---> Extrair frontmatter YAML
    |       |       - name, description, config_source
    |       |       - input/output specs
    |       |       - installed_path, steps[]
    |       |
    |       +---> Resolver config_source
    |       |       - Se config_source definido: carregar arquivo referenciado
    |       |       - Senao: usar config.yaml padrao
    |       |
    |       +---> Resolver variaveis {campo}
    |       |       - {project-root} -> raiz do projeto
    |       |       - {user_name} -> do config.yaml
    |       |       - {communication_language} -> do config.yaml
    |       |       - {date} -> gerado pelo sistema
    |       |       - {output_folder} -> do config.yaml
    |       |
    |       +---> Executar discover_inputs (se aplicavel)
    |               - Ver secao 2.10 para as 3 estrategias
    |
    v
[FASE 2: PROCESS EACH STEP]
    |
    +---> Para cada step na lista sequencial:
    |       |
    |       +---> Carregar arquivo do step (micro-file)
    |       |       - Ex: ./steps/step-01-setup.md
    |       |
    |       +---> Interpretar conteudo do step:
    |       |       - <action> -> executar acao
    |       |       - <action if="..."> -> executar condicionalmente
    |       |       - <check if="..."> -> avaliar condicao semantica
    |       |       - <ask> -> perguntar ao usuario
    |       |       - <template-output> -> CHECKPOINT (para e espera)
    |       |       - <critical> -> nao pulavel mesmo em YOLO
    |       |       - <goto step=x> -> pular para step x
    |       |       - <invoke-workflow> -> sub-workflow
    |       |       - <invoke-task> -> tarefa auxiliar
    |       |       - <invoke-protocol> -> protocolo reutilizavel
    |       |       - <if> / <for-each> / <repeat> -> controle de fluxo
    |       |       - <optional> -> pode ser pulado
    |       |
    |       +---> Em template-output (modo normal):
    |       |       - Gerar conteudo para arquivo de saida
    |       |       - PARAR e mostrar menu interativo:
    |       |         [a] Advanced Elicitation (refinar com 50 metodos)
    |       |         [c] Continue (aceitar e prosseguir)
    |       |         [p] Party Mode (consultar equipe de agentes)
    |       |         [y] YOLO mode (pular todos os checkpoints futuros)
    |       |       - Aguardar decisao do usuario
    |       |
    |       +---> Avancar para proximo step
    |
    v
[FASE 3: COMPLETION]
    |
    +---> Verificar se todos os steps obrigatorios foram executados
    +---> Gerar resumo de outputs produzidos
    +---> Apresentar resultado final ao usuario
    +---> Se invocado como sub-workflow: retornar ao parent
```
### 2.4 Como "Parseia" YAML

**Nao existe parser real.** O LLM le texto YAML como linguagem natural e extrai campos por compreensao semantica. Nao ha `JSON.parse()`, `yaml.load()`, ou qualquer funcao programatica.

**Sequencia de resolucao:**

1. Ler frontmatter do arquivo workflow (entre `---`)
2. Extrair campo `config_source` (se presente)
3. Carregar arquivo de configuracao referenciado (ou `config.yaml` padrao)
4. Resolver referencias do tipo `{config_source}:field` -> valor do campo no config
5. Resolver variaveis de sistema (`{date}`, `{project-root}`)
6. Para campos sem valor: perguntar ao usuario interativamente

**Exemplo concreto de resolucao:**

```yaml
# frontmatter do workflow
config_source: "{project-root}/_bmad/core/config.yaml"
user_name: "{config_source}:user_name"
```

O LLM "resolve" mentalmente: config_source aponta para config.yaml -> le config.yaml -> extrai user_name: "Jmdri" -> substitui {config_source}:user_name por "Jmdri".

### 2.5 Progressive Disclosure (Micro-File Architecture)

O LLM **nunca ve todos os steps de uma vez**. Este e o principio fundamental do design BMAD para otimizar uso de contexto.

**Mecanismo:**

1. Workflow principal lista os steps como referencias a arquivos
2. Em cada turno, o LLM carrega APENAS o step atual
3. Ao completar um step, carrega o proximo arquivo
4. Steps anteriores saem do contexto ativo (ficam no historico da conversa)

**Impacto real no brainstorming (caso extremo):**

- Total: 11 arquivos, 2.090 linhas, ~91KB, ~22.824 tokens
- Por turno: apenas 1 step ativo = ~200-400 linhas = ~6.000-10.000 tokens
- Economia: **~57-74% de reducao** no uso de contexto por turno

**Comparacao:**

| Abordagem | Tokens por turno | % do total |
|-----------|-----------------|-----------|
| Monolitica (tudo junto) | ~22.824 | 100% |
| Progressive disclosure | ~6.000-10.000 | ~26-44% |

### 2.6 Decisao de Proximo Step

O workflow.xml define 5 mecanismos para determinar o proximo step:

1. **Ordem sequencial** (padrao): Steps executados na ordem declarada. Regra explicita: "Execute ALL steps IN EXACT ORDER"
2. **Branching condicional**: `<if>` e `<check if>` avaliam condicoes semanticamente
3. **Routing por selecao do usuario**: Opcoes numeradas apresentadas via `<ask>`, usuario escolhe
4. **Goto explicito**: `<goto step=x>` pula diretamente para step especificado
5. **Sub-workflow**: `<invoke-workflow>` inicia outro workflow, retorna ao completar

**Prioridade:** Condicoes explicitas > goto > selecao do usuario > ordem sequencial.

### 2.7 Condicoes e Branching

As condicoes sao avaliadas por **compreensao semantica** do LLM, NAO por um evaluator booleano programatico.

**Exemplos reais do codigo-fonte:**

- `if="file not found or not markdown"` -- linguagem natural, nao regex
- `if="user selected option 2"` -- depende do historico da conversa
- `check if="all required fields populated"` -- avaliacao semantica de completude

**Implicacao:** O resultado de uma condicao depende da interpretacao do LLM naquele momento, nao de um valor deterministico. Dois LLMs diferentes (ou o mesmo LLM em momentos diferentes) podem avaliar a mesma condicao de forma distinta.

### 2.8 Append-Only Construction Pattern

O padrao de construcao de documentos no BMAD segue um modelo append-only com checkpoints:

```
[Step N] Template em branco criado via Write (arquivo novo)
    |
    v
[Step N+1] template-output gera conteudo para uma secao
    |
    +---> Conteudo escrito no arquivo via append/edit
    +---> CHECKPOINT: LLM PARA execucao
    +---> Menu interativo apresentado ao usuario:
    |       [a] Advanced Elicitation - refinar secao com metodos especializados
    |       [c] Continue - aceitar secao e prosseguir
    |       [p] Party Mode - consultar agentes para feedback
    |       [y] YOLO - pular todos os checkpoints futuros
    |
    v
[Step N+2] Proximo template-output gera proxima secao
    |
    +---> Edit no arquivo existente (append da nova secao)
    +---> CHECKPOINT novamente (exceto em modo YOLO)
    ...
```

**Resultado:** O documento final e construido incrementalmente, secao por secao, com o usuario podendo revisar/refinar cada parte antes de prosseguir. Em modo YOLO, todos os checkpoints sao pulados e o LLM age como expert user.
### 2.9 Interacao com config.yaml

O `config.yaml` (`_bmad/core/config.yaml`) e o arquivo central de configuracao do projeto. No projeto QuickTask-BMAD:

```yaml
# CORE Module Configuration
# Generated by BMAD installer
# Version: 6.0.3
# Date: 2026-02-25T23:56:12.514Z

user_name: Jmdri
communication_language: Portuguese
document_output_language: Portuguese
output_folder: "{project-root}/_bmad-output"
```

**Campos utilizados pelo workflow.xml:**

| Campo | Uso |
|-------|-----|
| `user_name` | Saudacao, personalizacao de outputs |
| `communication_language` | Idioma de toda comunicacao com usuario |
| `document_output_language` | Idioma dos documentos gerados |
| `output_folder` | Diretorio destino de todos os artefatos |

**Momento de carga:** O config.yaml e carregado em dois momentos:
1. **bmad-master.md** activation step 2: "IMMEDIATE ACTION REQUIRED - BEFORE ANY OUTPUT"
2. **workflow.xml** fase Load/Initialize: resolver variaveis de config_source

### 2.10 Protocolo discover_inputs (linhas 137-221)

O discover_inputs e o protocolo que permite ao workflow carregar contexto relevante do projeto antes de processar steps.

**3 estrategias de carregamento:**

| Estrategia | Quando Usar | Mecanismo |
|-----------|------------|-----------|
| **FULL_LOAD** | Documentos sharded (fragmentados) | Carrega TODOS os arquivos .md do diretorio sharded |
| **SELECTIVE_LOAD** | Shard especifico necessario | Carrega apenas o shard nomeado na configuracao |
| **INDEX_GUIDED** | Muitos documentos, contexto variavel | Le index.md primeiro, depois carrega apenas os documentos relevantes ao step atual |

"DO NOT BE LAZY - even 5% chance" -- mandato explicito no codigo-fonte. O LLM e instruido a carregar documentos mesmo que haja apenas pequena probabilidade de serem relevantes.

**Impacto no contexto:** Com discover_inputs ativo, o consumo de tokens por turno pode saltar de ~4.000-5.000 para **15.000-25.000 tokens**, dependendo da quantidade de documentos relevantes.

### 2.11 Modos de Execucao

| Modo | Comportamento | Ativacao |
|------|-------------|---------|
| **normal** | Para em CADA `template-output`. Mostra menu [a/c/p/y]. Espera usuario decidir. | Padrao |
| **yolo** | Pula TODOS os checkpoints futuros. Simula expert user que aceita tudo. NAO pula tags `<critical>`. | Selecionado com [y] no menu |

**Observacao sobre YOLO:** Mesmo em modo YOLO, tags marcadas como `<critical>` NAO sao puladas. Este e um mecanismo de seguranca para garantir que decisoes irreversiveis sempre passem pelo usuario.

---

## 3. BMAD-MASTER.MD -- O ORQUESTRADOR

### 3.1 Dados Tecnicos

- **Arquivo:** `_bmad/core/agents/bmad-master.md`
- **Linhas:** 56
- **Bytes:** 4.780
- **Formato:** Markdown com bloco de codigo XML embutido (frontmatter YAML + XML dentro de code fence)
- **Classificacao:** PROMPT ENGINEERING (orquestrador)

### 3.2 Estrutura do Agente

O bmad-master.md usa uma estrutura hibrida:

```
---
name: "bmad master"                                    # frontmatter YAML
description: "BMad Master Executor..."
---

[Instrucao de persona em prosa]                        # Markdown

xml (dentro de code fence)
<agent id="bmad-master.agent.yaml" ...>
  <activation>                                         # 9 steps de ativacao
    <step n="1">...</step>
    ...
    <menu-handlers>...</menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>                               # Role, identity, communication_style
  <menu>...</menu>                                     # 6 items interativos
</agent>
```

### 3.3 Sequencia de Ativacao (9 Steps)

1. Carregar persona do proprio arquivo (ja em contexto)
2. **IMMEDIATE ACTION:** Carregar config.yaml, armazenar variaveis de sessao. Se falhar, PARAR.
3. Memorizar `{user_name}` do config
4. Informar sobre `/bmad-help`
5. Saudar usuario em `{communication_language}`, mostrar menu numerado
6. Reiterar disponibilidade do `/bmad-help`
7. **PARAR e ESPERAR input** -- nao executar items automaticamente
8. Processar input: numero -> menu item[n], texto -> fuzzy match case-insensitive
9. Executar menu item: extrair atributos (workflow, exec, action, etc.) e seguir handler

### 3.4 Sistema de Menu

| Cmd | Item | Tipo | Acao |
|-----|------|------|------|
| MH | Redisplay Menu Help | display | Re-apresentar lista de opcoes |
| CH | Chat with Agent | inline | Conversa livre com bmad-master |
| LT | List Available Tasks | action | Listar tasks de `task-manifest.csv` |
| LW | List Workflows | action | Listar workflows de `workflow-manifest.csv` |
| PM | Start Party Mode | exec | Executar `party-mode/workflow.md` |
| DA | Dismiss Agent | exit | Encerrar sessao do agente |

### 3.5 Sistema de Roteamento

O bmad-master roteia comandos via 4 mecanismos:

| Atributo | Mecanismo |
|----------|-----------|
| `action="#id"` | Busca prompt com `id="id"` no XML do proprio agente, segue conteudo |
| `action="text"` | Segue o texto diretamente como instrucao inline |
| `exec="path"` | Carrega e executa o arquivo no path especificado |
| `workflow="path"` | Inicia workflow via workflow.xml engine |

**Fuzzy matching:** Input do usuario e comparado case-insensitive por substring. Se multiplos matches, pede clarificacao. Se nenhum match, mostra "Not recognized".

### 3.6 Troca de Agentes

O bmad-master **NAO troca agente diretamente** dentro da mesma sessao. O design assume que o IDE hook carrega o agente correto em uma nova sessao. O bmad-master e o unico agente que roda como orquestrador; outros agentes sao carregados em contextos separados quando necessario.

---
## 4. TASKS -- UTILITARIOS

### 4.1 help.md (86 linhas, 4.360 bytes)

- **Formato:** Markdown puro
- **Funcao:** Sistema de recomendacao contextual baseado em fases de projeto
- **Mecanismo:** Le `bmad-help.csv` que mapeia fases -> tasks/workflows recomendados
- **Fases:** 1-discover -> 2-define -> 3-build -> 4-ship
- **Campo `required=true`:** Bloqueia avanco para proxima fase se task obrigatoria nao foi executada
- **Classificacao:** PROMPT ENGINEERING (roteamento inteligente)

### 4.2 shard-doc.xml (107 linhas, 5.789 bytes)

- **Formato:** XML
- **Funcao:** Fragmentar documentos grandes em shards menores
- **UNICO COMPONENTE COM CODIGO REAL:** Invoca `npx @kayvan/markdown-tree-parser explode`
- **Mecanismo:** Recebe documento Markdown, executa CLI externo para split por headers, gera multiplos arquivos .md + index.md
- **Classificacao:** PROMPT ENGINEERING + CLI bridge (<1% do total e codigo real)

### 4.3 editorial-review-prose.xml (101 linhas, 6.321 bytes)

- **Formato:** XML
- **Funcao:** Copy-editor clinico para revisao de prosa tecnica
- **Baseline:** Microsoft Writing Style Guide
- **Output:** Tabela de 3 colunas (localizacao | problema | correcao sugerida)
- **Principio:** Foco em clareza, concisao, e consistencia terminologica
- **Classificacao:** PROMPT ENGINEERING (review)

### 4.4 editorial-review-structure.xml (207 linhas, 13.497 bytes)

- **Formato:** XML (maior task individual)
- **Funcao:** Editor estrutural de documentos
- **5 modelos de referencia:** Tutorial, Reference, Explanation, Prompt/Task, Strategic/Pyramid
- **Acoes disponiveis:** CUT (remover), MERGE (fundir secoes), MOVE (reposicionar), CONDENSE (comprimir), QUESTION (questionar necessidade), PRESERVE (manter sem alteracao)
- **Classificacao:** PROMPT ENGINEERING (review)

### 4.5 review-adversarial-general.xml (48 linhas, 2.307 bytes)

- **Formato:** XML (menor task)
- **Funcao:** Reviewer adversarial com persona cinica
- **Mandato:** Minimo 10 problemas encontrados por revisao
- **Filosofia:** Buscar falhas, inconsistencias, gaps, e suposicoes nao validadas
- **Classificacao:** PROMPT ENGINEERING (review)

### 4.6 index-docs.xml (64 linhas, 2.394 bytes)

- **Formato:** XML
- **Funcao:** Gerar/atualizar arquivo index.md para diretorios de documentos
- **Mecanismo:** Lista todos os .md do diretorio, gera indice com links e descricoes
- **Usado por:** discover_inputs no modo INDEX_GUIDED
- **Classificacao:** PROMPT ENGINEERING (utilitario)

---
## 5. PARTY MODE -- SIMULACAO MULTI-AGENTE

### 5.1 Dados Tecnicos

- **Total:** 4 arquivos, 687 linhas, 24.641 bytes
- **Arquivos:** workflow.md (194 linhas) + step-01-agent-loading.md (138 linhas) + step-02-discussion-orchestration.md (187 linhas) + step-03-graceful-exit.md (168 linhas)
- **Classificacao:** 100% PROMPT ENGINEERING (simulacao)

### 5.2 E Simulacao ou Execucao Real?

**100% SIMULACAO.** Um unico LLM faz roleplay de multiplos agentes. NAO existe:

- Multiplas instancias de LLM rodando em paralelo
- Inter-Process Communication (IPC) entre agentes
- Agentes autonomos com memoria ou estado independente
- Nenhum mecanismo de orquestracao computacional real

**Evidencias textuais diretas do codigo-fonte:**

| Trecho | Implicacao |
|--------|-----------|
| "**You** bring together diverse BMAD agents" | Singular -- um unico LLM e instruido a "reunir" agentes |
| "**Generate responses**" | O LLM gera as respostas de cada agente |
| "Select 2-3 most relevant agents" | Selecao por analise semantica, nao por process dispatch |
| "Maintain strict in-character responses" | Roleplay explicito -- manter personagem |
| "Allow natural disagreements" | O mesmo LLM simula discordancia consigo mesmo |

### 5.3 Mecanismo Interno

```
Usuario envia mensagem/topico
    |
    v
[Relevance Analysis]
    +---> Analisar dominio e expertise necessaria
    +---> Identificar agentes relevantes do agent-manifest.csv
    +---> Considerar contexto da conversa e contribuicoes anteriores
    +---> Selecionar 2-3 agentes mais relevantes
    |
    v
[Response Generation]
    +---> Para cada agente selecionado:
    |       +---> Aplicar persona (role, identity, communicationStyle)
    |       +---> Gerar resposta in-character
    |       +---> Incluir quirks e humor da personalidade
    |
    v
[Cross-Talk]
    +---> Agentes referenciam uns aos outros por nome
    +---> Constroem sobre pontos anteriores
    +---> Permitem discordancias naturais
    |
    v
[Question Protocol]
    +---> Se agente pergunta ao USUARIO: parar imediatamente, esperar resposta
    +---> Se agente pergunta a OUTRO agente: responder na mesma rodada
```

### 5.4 Return Protocol

Se o Party Mode foi invocado de um parent workflow (via `invoke-workflow`), ao sair:
- Re-le o parent workflow para restaurar contexto
- Retorna ao step que invocou o Party Mode
- Continua execucao do parent workflow

### 5.5 Exit Triggers

Palavras-chave que encerram o Party Mode: `*exit`, `goodbye`, `end party`, `quit`.

---
## 6. BRAINSTORMING -- WORKFLOW MAIS COMPLEXO

### 6.1 Dados Tecnicos

- **Total:** 11 arquivos, 2.090 linhas, ~90.595 bytes (~22.824 tokens estimados)
- **Maior step individual:** step-03-facilitation.md (399 linhas)
- **Classificacao:** PROMPT ENGINEERING (~83%) + DADOS/CSV (~17%)

### 6.2 Tecnicas no CSV

O arquivo `brain-methods.csv` contem **60 tecnicas** organizadas em **10 categorias:**

| Categoria | Quantidade | Exemplos |
|-----------|-----------|---------|
| collaborative | 5 | Discussao em grupo, brainwriting |
| creative | 10 | SCAMPER, analogias, mind mapping |
| deep | 8 | Analise de causa raiz, five whys |
| introspective_delight | 6 | Reflexao pessoal, joy mapping |
| structured | 7 | Matriz de decisao, SWOT |
| theatrical | 6 | Role reversal, debate simulado |
| wild | 8 | Provocacao aleatoria, bisociacao |
| biomimetic | 3 | Inspiracao na natureza |
| quantum | 3 | Superposicao de ideias, entanglement |
| cultural | 4 | Cross-cultural inspiration |
| **TOTAL** | **60** | -- |

### 6.3 Fluxo de Execucao

```
workflow.md (entrada)
    |
    v
step-01-setup.md ------> Setup do topico, contexto, e restricoes
    |
    +---> step-01b (alternativo, se necessario)
    |
    v
step-02[a|b|c|d] ------> Selecao de tecnicas (4 caminhos)
    |                      a: selecao guiada
    |                      b: selecao automatica
    |                      c: selecao por categoria
    |                      d: selecao aleatoria
    v
step-03-facilitation.md -> Facilitacao da sessao (399 linhas!)
    |                       Meta: 100+ ideias
    |                       Anti-bias mechanisms ativos
    v
step-04-organization.md -> Organizacao e priorizacao dos resultados
```

### 6.4 Mecanismos Anti-Bias (step-03)

O step-03 e o maior arquivo individual do core engine (399 linhas) e implementa 5 mecanismos anti-vies para garantir diversidade de ideias:

| Mecanismo | Funcao |
|-----------|--------|
| **Domain Pivot** | A cada 10 ideias, forcar mudanca de dominio/perspectiva |
| **Simulated Temperature 0.85** | Instrucao para o LLM manter alta criatividade/aleatoriedade |
| **Thought Before Ink (CoT)** | Chain of Thought obrigatorio antes de cada ideia |
| **Quantity Goal 100+** | Meta explicita de 100+ ideias para evitar parada prematura |
| **Energy Checkpoint** | A cada 4-5 trocas, verificar energia da sessao e recalibrar |

---

## 7. ADVANCED ELICITATION

### 7.1 Dados Tecnicos

- **Total:** 2 arquivos, 168 linhas, 16.800 bytes (~4.200 tokens)
- **Arquivos:** workflow.xml (117 linhas, 6.889 bytes) + methods.csv (51 linhas, 9.911 bytes)
- **Classificacao:** PROMPT ENGINEERING + DADOS

### 7.2 Metodos no CSV

O arquivo `methods.csv` contem **50 metodos** organizados em **11 categorias** de elicitacao/refinamento de requisitos e conteudo.

### 7.3 Mecanismo de Funcionamento

O Advanced Elicitation e ativado como **loop interativo pos template-output** -- ou seja, e chamado quando o usuario seleciona [a] no menu de checkpoint:

```
[template-output gerado]
    |
    +---> Usuario seleciona [a] Advanced Elicitation
    |
    v
[Smart Selection]
    +---> Analisar contexto do output atual
    +---> Selecionar 5 metodos mais relevantes do methods.csv
    +---> Apresentar menu:
    |       1. Metodo A
    |       2. Metodo B
    |       3. Metodo C
    |       4. Metodo D
    |       5. Metodo E
    |       [r] Refresh (novos 5 metodos)
    |       [a] Apply accumulated refinements
    |       [x] Exit elicitation
    |
    v
[Execucao do Metodo]
    +---> Usuario seleciona 1-5
    +---> LLM executa o metodo selecionado sobre o output
    +---> Pergunta: "Aplicar refinamento?"
    +---> Se sim: acumula refinamento
    +---> Re-apresenta menu com novos 5 metodos
    +---> Loop ate usuario selecionar [x]
    |
    v
[Retorno]
    +---> Aplica todos os refinamentos acumulados
    +---> Retorna ao workflow principal no ponto do checkpoint
```

---
## 8. DIAGRAMA DO FLUXO COMPLETO DO CORE ENGINE

```
                         +------------------+
                         |    USUARIO        |
                         +--------+---------+
                                  |
                                  v
                    +-------------+--------------+
                    |   bmad-master.md            |
                    |   (orquestrador)            |
                    |                             |
                    |   1. Carregar config.yaml   |
                    |   2. Saudar usuario         |
                    |   3. Mostrar menu           |
                    |   4. Esperar input          |
                    +--+------+------+------+----+
                       |      |      |      |
              MH/CH    |  LT  |  LW  |  PM  |  DA
              (inline) |      |      |      |  (exit)
                       v      v      v      |
                    +--+------+------+--+   |
                    |                    |   |
                    v                    v   |
            +-----------+        +-----------+
            |  Tasks    |        | Workflows |
            |  (direto) |        | (via      |
            +-----------+        | workflow  |
                                 |  .xml)    |
                                 +-----+-----+
                                       |
                          +------------+------------+
                          |            |            |
                          v            v            v
                   +-----------+ +-----------+ +-----------+
                   | Party     | | Brain-    | | Advanced  |
                   | Mode      | | storming  | | Elicit.   |
                   | (4 files) | | (11 files)| | (2 files) |
                   +-----------+ +-----------+ +-----------+
                   | SIMULACAO | | 60 tecn.  | | 50 metod. |
                   | multi-    | | 10 categ. | | 11 categ. |
                   | agente    | | 8 steps   | | loop      |
                   | roleplay  | | meta 100+ | | interativo|
                   +-----------+ +-----------+ +-----------+

                          MOTOR DE EXECUCAO:
                   +------------------------------+
                   |     workflow.xml (234 linhas) |
                   |                              |
                   |  Fase 1: Load/Initialize     |
                   |    - Frontmatter YAML        |
                   |    - config_source           |
                   |    - discover_inputs          |
                   |                              |
                   |  Fase 2: Process Steps       |
                   |    - Micro-file loading      |
                   |    - Progressive disclosure   |
                   |    - Checkpoints interativos  |
                   |    - Branching semantico      |
                   |                              |
                   |  Fase 3: Completion          |
                   |    - Resumo de outputs        |
                   |    - Return protocol          |
                   +------------------------------+
```

---
## 9. O QUE O MODELO REALMENTE VE (Prompt Reconstruido)

### 9.1 Exemplo: Geracao de PRD, Step 2 (Template Output)

Este e um exemplo reconstruido do prompt efetivo que o LLM processa em um unico turno durante a execucao de um workflow tipico:

```
+------------------------------------------------------------------+
|  CONTEXTO DO LLM EM UM TURNO TIPICO                              |
+------------------------------------------------------------------+
|                                                                    |
|  [1] workflow.xml (instrucoes do engine)           ~3.272 tokens  |
|      - Regras criticas, tags suportadas                           |
|      - Protocolo de execucao de steps                             |
|      - Modos normal/yolo                                          |
|                                                                    |
|  [2] Variaveis resolvidas do config.yaml              ~100 tokens |
|      - user_name: "Jmdri"                                         |
|      - communication_language: "Portuguese"                        |
|      - output_folder: "{project-root}/_bmad-output"               |
|                                                                    |
|  [3] Step atual (ex: step-02-define-sections.md)      ~300 tokens |
|      - Instrucoes especificas para este step                      |
|      - Template a ser preenchido                                  |
|      - Condicoes de completude                                    |
|                                                                    |
|  [4] Template de output (secao a gerar)               ~200 tokens |
|      - Estrutura esperada do output                               |
|      - Campos obrigatorios                                        |
|                                                                    |
|  [5] Historico da conversa                             ~500 tokens |
|      - Decisoes anteriores do usuario                             |
|      - Outputs ja gerados                                         |
|                                                                    |
+------------------------------------------------------------------+
|  SUBTOTAL (sem discover_inputs)              ~4.372 tokens        |
+------------------------------------------------------------------+
|                                                                    |
|  [6] discover_inputs (se ativo)           ~10.000-20.000 tokens   |
|      - Documentos do projeto carregados                           |
|      - Shards relevantes ao step                                  |
|      - index.md como guia                                         |
|                                                                    |
+------------------------------------------------------------------+
|  TOTAL COM discover_inputs              ~15.000-25.000 tokens     |
+------------------------------------------------------------------+
```

### 9.2 Comparacao por Cenario

| Cenario | Tokens de Instrucao | Tokens de Contexto | Total |
|---------|--------------------|--------------------|-------|
| Step simples (sem inputs) | ~3.872 | ~500 | ~4.372 |
| Step com discover_inputs | ~3.872 | ~15.000-20.000 | ~19.000-24.000 |
| Brainstorming step-03 | ~3.272 + ~10.000 | ~2.000 | ~15.272 |
| Party Mode (discussion) | ~3.272 + ~6.000 | ~3.000 | ~12.272 |
| Advanced Elicitation loop | ~3.272 + ~4.200 | ~2.000 | ~9.472 |

**Conclusao:** O design do BMAD mantem o consumo de contexto por turno entre **~4.000 e ~25.000 tokens**, muito abaixo do total teorico de ~46.143 tokens se tudo fosse carregado simultaneamente.

---
## 10. CLASSIFICACAO FINAL

### 10.1 Por Tipo

| Tipo | % do Total | Bytes | Descricao |
|------|-----------|-------|-----------|
| PROMPT ENGINEERING | ~86% | ~158.733 | Instrucoes em linguagem natural/XML para o LLM simular comportamentos |
| DADOS/CONFIGURACAO | ~14% | ~25.576 | CSVs (metodos, tecnicas, agentes), config.yaml, templates |
| CODIGO REAL | <1% | ~264 | Apenas `npx @kayvan/markdown-tree-parser` no shard-doc.xml |

### 10.2 Por Funcao

| Funcao | Componentes | % |
|--------|------------|---|
| Engine de execucao | workflow.xml | ~7% |
| Orquestracao | bmad-master.md | ~3% |
| Tasks utilitarias | help, shard, editorial x2, adversarial, index | ~19% |
| Workflows interativos | Party Mode, Brainstorming, Advanced Elicitation | ~71% |

### 10.3 Conclusao Tecnica

**O que parece codigo, e persuasao.** O BMAD Core Engine contem **zero linhas executaveis** (exceto uma unica invocacao de CLI externo). Todo o "comportamento" do sistema -- roteamento, branching, loops, checkpoints, simulacao multi-agente -- e alcancado instruindo o LLM a **simular** esses comportamentos via prompt engineering sofisticado.

O runtime nao e Node.js, Python, ou qualquer interpretador computacional. **O runtime e o proprio LLM.**

As tags XML (`<step>`, `<action>`, `<if>`, `<goto>`) nao sao parseadas por nenhum XML parser. Sao lidas como texto estruturado pelo LLM, que as interpreta semanticamente e simula a execucao correspondente.

---

## 11. TAGS SUPORTADAS -- ANATOMIA COMPLETA

### 11.1 Tags Estruturais

| Tag | Funcao | Exemplo |
|-----|--------|---------|
| `<step>` | Define unidade de execucao | `<step n="1">Load config</step>` |
| `<optional>` | Step que pode ser pulado | `<optional>Setup avancado</optional>` |
| `<if>` | Condicional (avaliacao semantica) | `<if="user selected option 2">` |
| `<for-each>` | Iteracao sobre colecao | `<for-each item in="agents">` |
| `<repeat>` | Repetir ate condicao | `<repeat until="user satisfied">` |

### 11.2 Tags de Execucao

| Tag | Funcao | Exemplo |
|-----|--------|---------|
| `<action>` | Executar instrucao | `<action>Write PRD header</action>` |
| `<action if="...">` | Executar condicionalmente | `<action if="file exists">Update</action>` |
| `<check if="...">` | Avaliar condicao sem acao | `<check if="all fields populated"/>` |
| `<ask>` | Solicitar input do usuario | `<ask>Select technique (1-5)</ask>` |
| `<goto step=x>` | Pular para step especifico | `<goto step=3>` |
| `<invoke-workflow>` | Iniciar sub-workflow | `<invoke-workflow path="..."/>` |
| `<invoke-task>` | Executar task auxiliar | `<invoke-task path="..."/>` |
| `<invoke-protocol>` | Executar protocolo reutilizavel | `<invoke-protocol name="discover_inputs"/>` |

### 11.3 Tags de Output

| Tag | Funcao | Exemplo |
|-----|--------|---------|
| `<template-output>` | Checkpoint + menu interativo | Gera secao, PARA, mostra [a/c/p/y] |
| `<critical>` | NAO pulavel (nem em YOLO) | Decisoes irreversiveis |
| `<example>` | Exemplo ilustrativo | Usado em documentacao inline |

### 11.4 Observacao Fundamental

**Nenhuma dessas tags e processada por um XML parser.** Elas sao lidas como texto estruturado pelo LLM, que interpreta seu significado semanticamente e simula o comportamento correspondente. A escolha de XML como formato e puramente para dar **estrutura visual** e **consistencia** as instrucoes -- nao para processamento programatico.
