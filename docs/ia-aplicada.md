# IA aplicada

[← Voltar ao início](../README.md)

Duas frentes: **IA dentro dos produtos** (apoio à decisão em segurança) e **IA no processo de desenvolvimento** (agentes que trabalham com o time).

## IA para resposta a incidentes de DLP

**Problema:** o time de sustentação de DLP recebe um volume alto de incidentes e decide manualmente o destino de cada um.

**Solução em construção:** uma ponte entre a console de DLP e o service desk, com pré-análise por IA local.

```mermaid
flowchart LR
  DLP["Console DLP<br/>incidentes 'Novo'"] --> G["Agrupamento em casos<br/>+ sinais calculados"]
  G --> LLM["LLM local<br/>(Ollama)"]
  LLM --> SD["Um chamado por caso<br/>no service desk"]
  SD --> AN["Decisão do analista<br/>(decisão + motivo)"]
  AN -->|rótulos| GS[(Golden set)]
  GS --> EV["Avaliação offline<br/>e modo sombra"]
  SD -.->|"atualização em lote<br/>(ativada em etapas)"| DLP
```

Decisões de arquitetura:

- **Modelo local**, não API pública: dados de incidentes de vazamento não saem do ambiente.
- **Idempotência** por token do caso no chamado, para nunca duplicar.
- **Escrita de volta na console desligada por padrão**, ativada em etapas e com gates.
- **RAG antes de fine-tuning**: contexto da política no prompt e curadoria da base de conhecimento.

### Como avalio a IA antes de confiar nela

| Etapa | O que é |
|---|---|
| Golden set | Conjunto rotulado pelo time de sustentação, com decisão e motivo |
| Avaliação offline | Métricas do modelo contra a decisão humana |
| Modo sombra | A IA opina em produção, mas o analista decide; comparamos |
| Comparação de modelos | Mesmo golden set, modelos diferentes |
| LLMOps | Rastreio de versão de prompt e modelo por caso, monitoramento e reavaliação periódica |

Um cuidado que identifiquei na análise do protótipo: o histórico estava sendo realimentado pelos **vereditos da própria IA**, o que contamina a base. Os rótulos precisam vir da decisão humana.

O plano tem **35 itens em 6 épicos** (fundamentos, avaliação, ponte em produção controlada, dados, LLMOps, integração) e sprints de 2 semanas.

## Desenvolvimento assistido por agentes

Uso **Claude Code** como parte do processo de engenharia, com governança:

- **Servidor MCP próprio** (Python) que expõe a base de conhecimento do time aos agentes nos servidores de desenvolvimento: busca, leitura, tags, backlinks e escrita opcional restrita a pastas liberadas, com token Bearer, firewall e sincronização via git.
- **Coletivo de agentes especializados** (plugin para Claude Code): um roteador que classifica a demanda e delega a especialistas de backend, infraestrutura, front-end, planejamento Scrum, revisão de código/QA, FinOps, apresentações executivas e privacidade. Toda entrega não trivial passa por revisão antes do merge.
- **Investigação assistida do código** como entrada de planejamento: os planos de sprint partem de uma leitura do estado real do repositório.
- **Auditoria de excesso de código** assistida, que gerou a remoção de ~4.900 linhas.

```mermaid
flowchart LR
  PC["Base de conhecimento<br/>(Obsidian + git)"] -->|push| GH[(Repositório)]
  GH -->|"pull periódico"| MCP["Servidor MCP<br/>(somente leitura por padrão)"]
  DEV["Agentes nos<br/>servidores de dev"] -->|"HTTP + token"| MCP
  MCP -.->|"escrita opcional:<br/>commit + push"| GH
```

**Princípio:** o agente acelera, mas não decide sozinho. Mudanças de infraestrutura, envios externos e merges ficam com aprovação humana; análises de custo de nuvem são somente leitura.
