# Projetos (cases)

[← Voltar ao início](../README.md)

Os principais produtos e iniciativas que lidero. Nomes de clientes e detalhes de infraestrutura foram omitidos.

---

## 1. Plataforma de assessments e KPIs de segurança

**O quê:** plataforma web multi-tenant que coleta dados de ferramentas de segurança (EDR, DLP, DSPM), calcula KPIs e scores e acompanha chamados do service desk.

**Meu papel:** liderança técnica e de produto: planejamento das entregas, arquitetura, priorização de segurança e acompanhamento das releases.

**Stack:** Flask + SQLAlchemy, React + Vite + MUI + Recharts, PostgreSQL, Azure Container Apps, Container Apps Jobs, Front Door, Terraform.

**Destaques:**

- Sprint de **hardening** antes de nova feature: testes na camada de execução real (orquestrador de coleta e coletores), logs fora do filesystem do container, remoção de código morto.
- Nova integração com service desk (OAuth2) seguindo o padrão existente: tabela genérica de integrações, CRUD reaproveitado, validador de conectividade por tenant.
- **Pipeline assíncrono de coleta** com trava por tenant e progresso visível na tela.
- Migração da coleta para **Container Apps Jobs** com spike prévio e rollout paralelo; coletor em produção com log centralizado e alerta de falha.
- **Motor de score v2** versionado e append-only (ver [Arquitetura](arquitetura.md#padrão-motor-de-score-versionado)).
- Redesenho completo de UI/UX: protótipo no Penpot → vídeo navegável como especificação → implementação, com backend ajustado (paginação server-side, endpoints agregados, séries históricas).
- Trilha de vulnerabilidades: **182 → 0 alertas**.
- Release validada com **988 testes automatizados**.

---

## 2. Bot de automações e serviços (Microsoft Teams)

**O quê:** ponto único de operação dentro do Teams para rotinas de compliance e segurança de vários clientes, com Admin Portal web para gestão de acesso.

**Problema que resolve:** rotinas manuais e cliente a cliente (disparos em massa, exportações, planilhas, relatórios), sem rastreabilidade, com controle de acesso frágil e risco de misturar dados entre clientes.

**Meu papel:** dono do produto (PRD e TRD), arquiteto e desenvolvedor principal, responsável pelo go-live na nuvem.

**Stack:** Python (Bot Framework, aiohttp, httpx), React + TypeScript + TanStack Query + Tailwind, SQLite, Docker, Azure Bot Service, Microsoft Graph.

**Destaques:**

- **Microsserviços isolados por automação**, cada um com credenciais próprias; o bot só orquestra.
- Atende **7 clientes e uso interno**: disparo de avaliações de privacidade, relatórios de fornecedores e PCI DSS, inventário de software, relatórios mensais de DLP e de SOC.
- **RBAC** por automação (usuário ou grupo do Entra ID), aprovadores e agendamentos geridos sem deploy.
- **Todo resultado vira chamado** no service desk: rastreabilidade por padrão.
- Inventário de **5.500+ máquinas** coletado respeitando o limite de taxa da API e publicado no SharePoint para alimentar Power BI.
- Simplificação do repositório: **~4.900 linhas a menos**.
- Plano de deploy em nuvem com custo anual aprovado em go/no-go pela diretoria.

---

## 3. IA de apoio à resposta a incidentes de DLP

**O quê:** ponte entre a console de DLP e o service desk, com pré-análise por LLM local.

**Meu papel:** Product Owner e Scrum Master; planejamento completo (cronograma, backlog de 35 itens, gates de ativação, riscos).

Detalhes em [IA aplicada](ia-aplicada.md).

---

## 4. Servidor MCP para a base de conhecimento

**O quê:** servidor MCP em Python que expõe a documentação de P&D aos agentes de IA dos servidores de desenvolvimento.

**Destaques:** streamable HTTP, token Bearer, firewall por origem, sincronização por git a cada 2 minutos, somente leitura por padrão e escrita opcional restrita (criar, acrescentar, trocar trecho único, substituir), serviço systemd e runbook completo de operação.

---

## 5. Revisão do RoPA (privacidade)

**O quê:** revisão anual do registro de operações de tratamento de dados, conduzida como projeto Scrum de 5 sprints em 10 semanas.

**Destaques:** template e estrutura organizacional configurados na plataforma de privacidade, comunicação às áreas, disparo em ondas e conferência das avaliações. Gestão ativa de escopo quando o volume cresceu de 18 para 149 processos.

---

## 6. Portfólio de automações em segundo plano

Iniciativas menores que gerencio em um backlog próprio, com triagem, prioridade e checklist de hardening comum:

| Iniciativa | O que faz |
|---|---|
| Automação de relatórios de DLP | Relatórios de políticas em monitoramento e top ofensores, entregues pelo bot |
| Portal de saúde do ambiente DLP | Visão consolidada da saúde das consoles |
| Alternador de agents DLP | Interface gráfica para mover agents entre consoles |
| Loja de aplicativos corporativos | Catálogo de aplicativos homologados no portal de autoatendimento |
| Hub de relatórios mensais | Geração automática de relatórios mensais em Word por cliente |
| Dashboard de inventário de software | Power BI com medidas, análise por sistema operacional e hosts × software |
