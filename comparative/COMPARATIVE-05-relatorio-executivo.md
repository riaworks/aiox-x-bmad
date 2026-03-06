# COMPARATIVE-05: Relatório Executivo Final — BMAD v6 vs AIOS v4

> **Analista:** Claude Sonnet 4.6 (benchmark-test)
> **Data:** 2026-03-05
> **Base:** Engenharia reversa completa — COMPARATIVE-01 a COMPARATIVE-04 + código-fonte

---

## Score Card Final

| Critério (peso) | BMAD (score + evidência) | AIOS (score + evidência) |
|-----------------|--------------------------|--------------------------|
| **Qualidade de agentes (20%)** | **5/10** — 224/490 pts nos 7 pares equivalentes (46%); ganha apenas SM por 1 ponto (COMPARATIVE-01) | **7/10** — 308/490 pts (63%); vence 6 de 7 pares, com vantagens de 15-21 pts em Dev, QA e UX (COMPARATIVE-01) |
| **Autonomia e resiliência (20%)** | **2/10** — Recovery score total: 14/70 nos 7 agentes; sem hook JS, sem state manager, sem retry loop — "se falha, workflow para" (COMPARATIVE-03, sec. 3.3) | **6/10** — Recovery score total: 39/70; RecoveryHandler com 5 estratégias, stuck-detector, max 3 retries, rollback; ExecuteSubtask() é stub mas estrutura de orquestração é funcional (COMPARATIVE-03, sec. 3.1) |
| **Token efficiency (15%)** | **8/10** — Overhead fixo: zero tokens sem agente ativo; progressive disclosure economiza 57-74% por turno; overhead típico ~4.000-7.000 tokens (COMPARATIVE-02, sec. 1.4) | **4/10** — ~6.715 tokens fixos em todo prompt mesmo sem agente ativo; agentes ~3.770 tokens cada (4,7x mais que BMAD); overhead típico ~12.990 tokens (COMPARATIVE-02, sec. 1.1-1.2) |
| **Escopo e cobertura (15%)** | **5/10** — Command Coverage 33/70 (7 pares); 9 agentes BMM + Tech Writer + Quick Flow; sem DevOps, sem Data Engineer dedicado, sem PO formal (COMPARATIVE-01, sec. Agentes Exclusivos) | **8/10** — Command Coverage 53/70; 12 agentes + 4 exclusivos (DevOps, Data Engineer, PO, Squad Creator); 145 tasks especializadas incluindo 19 de banco de dados e CI/CD completo (COMPARATIVE-01, sec. Agentes Exclusivos AIOS) |
| **Context engineering (15%)** | **6/10** — Progressive disclosure estrutural (step seguinte fisicamente não existe no contexto); TEA com tea-index.csv seleciona 2-5 de 41 fragments (economia de 75-90%); sem context tracking dinâmico (COMPARATIVE-03, sec. 3.2) | **6/10** — Synapse Engine com brackets FRESH/MODERATE/DEPLETED/CRITICAL; L6 keyword matching; mas conteúdo injetado é grande e estático — ~965 tokens duplicados rules+synapse por prompt (COMPARATIVE-03, sec. 3.4) |
| **Customização e manutenção (10%)** | **7/10** — Pipeline YAML→MD não-destrutivo; customize.yaml sobrevive a atualizações; multi-IDE (4 IDEs); menor superfície de manutenção (~656 arquivos .md/yaml/csv) (COMPARATIVE-02, sec. 6.3) | **5/10** — Edição direta (sem recompilação); config-resolver.js com layers; mas 470+ arquivos JS com deprecated acumulados (agent-context.md, workflow-state-manager.js) e lock-in em Claude Code (COMPARATIVE-02, sec. 6.2-6.3) |
| **Integração IDE (5%)** | **9/10** — 76 slash commands funcionam em Claude Code, Cursor, Windsurf e Roo; zero hooks, zero rules, zero MCP — overhead de integração nulo (COMPARATIVE-02, sec. 2.3 e COMPARATIVE-03, Trade-off 3) | **5/10** — Exclusivo ao Claude Code; hook `UserPromptSubmit` não existe no Cursor ou Windsurf; qualquer upgrade do Claude Code pode quebrar o synapse-engine.cjs (COMPARATIVE-03, Trade-off 3) |
| **TOTAL PONDERADO** | **5.4/10** | **6.1/10** |

> Cálculo BMAD: (5×0.20)+(2×0.20)+(8×0.15)+(5×0.15)+(6×0.15)+(7×0.10)+(9×0.05) = 5.4
> Cálculo AIOS: (7×0.20)+(6×0.20)+(4×0.15)+(8×0.15)+(6×0.15)+(5×0.10)+(5×0.05) = 6.1

---

## Cenário de Uso → Recomendação

| Cenário | Recomendação | Razão técnica |
|---------|-------------|---------------|
| Projeto enterprise com governança | **AIOS** | Agente DevOps exclusivo com 8 quality gates obrigatórios pré-push e separação de autoridade via authority files — BMAD não tem agente de deploy com governance |
| Fluxo autônomo de implementação | **AIOS** | BuildOrchestrator com pipeline de 8 fases, retry automático (max 3x), stuck-detection e worktree isolation — BMAD requer intervenção humana em cada falha |
| Solo dev que quer velocidade | **BMAD** | Agente Quick Flow Solo Dev (Barry) com spec+dev integrado em ~1.510 tokens; zero setup de hooks; funciona em qualquer IDE — AIOS pressupõe ciclo PM→SM→PO→Dev→QA→DevOps |
| Time que precisa de QA profundo | **AIOS** | Quinn AIOS: 25 commands, CodeRabbit self-healing (max 3 iterações), gate decisions em 4 níveis, QA loop max 5 iterações com escalação formal — BMAD QA tem 3 commands e nenhum recovery |
| Projeto com DevOps complexo | **AIOS** | Único framework com agente DevOps dedicado: git push exclusivo, templates CI/CD, worktree management, MCP via Docker — BMAD não tem conceito de agente de deploy |
| Quem quer criar agentes custom | **BMAD** | BMB module com agent-builder, module-builder e workflow-builder via pipeline YAML→MD; customize.yaml não-destrutivo sobrevive a updates; qualquer pessoa pode criar sem Node.js (COMPARATIVE-02, sec. 6.1) |

---

## Veredicto em 3 Frases

O AIOS vence no score ponderado (6.1 vs 5.4) porque suas vantagens em qualidade de agentes, autonomia e escopo de cobertura — sustentadas por ~7.000 linhas de JavaScript funcional — superam o custo de token 4,7x maior por agente e o lock-in em Claude Code. O BMAD é tecnicamente superior em token efficiency, portabilidade multi-IDE e manutenibilidade, tornando-o a escolha objetivamente melhor para desenvolvedor solo, orçamento de tokens restrito, ou equipes que não podem depender de um único IDE. Para a maioria dos times com projetos de complexidade real, o AIOS entrega mais capacidade funcional por sessão; para uso extensivo em sessões longas ou multi-IDE, o BMAD é estruturalmente mais eficiente e resiliente a mudanças de plataforma.

---

*Scores baseados exclusivamente em engenharia reversa do código-fonte. Fontes primárias: COMPARATIVE-01 (agentes), COMPARATIVE-02 (arquitetura), COMPARATIVE-03 (autonomia), COMPARATIVE-04 (proposta híbrida). Todos os valores de tokens são estimativas com heurística padrão de 1 token ≈ 4 caracteres.*
