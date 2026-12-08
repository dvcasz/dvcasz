# Arquitetura de software

[← Voltar ao início](../README.md)

Os princípios e padrões que aplico nos sistemas que desenho. Todos saíram de produtos em produção, não de teoria.

## Princípios

| Princípio | Na prática |
|---|---|
| **O orquestrador orquestra, não integra** | O ponto de entrada (ex.: um bot) só chama microsserviços internos. Quem fala com APIs externas é o serviço da automação. |
| **Um container por automação** | Cada automação tem Dockerfile, variáveis e credenciais próprios. Falha ou vazamento em uma não contamina as outras. |
| **Tudo assíncrono** | Nenhuma operação de I/O bloqueia o event loop. Clientes HTTP assíncronos com retry, backoff exponencial e jitter. |
| **Autenticação entre serviços sempre** | Toda rota interna exige token de serviço, exceto o health check. |
| **Isolamento por cliente (tenant)** | Credenciais, dados e travas de execução separados por tenant. Validadores precisam isolar por tenant. |
| **Reuso antes de criação** | Uma integração nova reaproveita a tabela genérica de integrações, o CRUD e o utilitário de criptografia existentes. |
| **Menos código é melhor** | Auditorias periódicas de excesso de código. Uma delas removeu ~4.900 linhas sem perder funcionalidade. |

## Padrão: plataforma de automações com bot corporativo

```mermaid
flowchart TD
  T["Microsoft Teams<br/>(desktop, web, mobile)"] -->|Adaptive Cards| BS[Azure Bot Service]
  BS --> BOT["Bot (orquestrador)<br/>Python + aiohttp"]
  BOT -->|"HTTP interno + token"| S1[Serviço de avaliações]
  BOT --> S2[Serviço de relatórios]
  BOT --> S3[Serviço de inventário]
  BOT --> S4[Serviço de relatório SOC]
  BOT --> S5[Serviço de chamados]
  S1 & S2 --> P1[(Plataforma de privacidade)]
  S3 --> P2[(Gestão de endpoints)]
  S4 --> P3[(EDR)]
  S5 --> P4[(Service desk)]
  ZT["Proxy ZTNA"] --> AP["Admin Portal<br/>React + aiohttp"]
  AP --> RB[(RBAC)]
```

Decisões relevantes:

- **Sem app mobile nativo.** O canal mobile é o próprio Teams, que renderiza os mesmos cards. Evita uma segunda base de código, outra autenticação e publicação em lojas.
- **Card não é prova de autorização.** Cada ação revalida a permissão RBAC no dispatcher do bot.
- **Rastreabilidade embutida.** Toda automação concluída abre um chamado no service desk automaticamente.
- **Front-end servido pelo próprio backend** (build multi-stage, estático dentro da imagem), com CSP restritiva e sessão em cookie `HttpOnly`/`Secure`/`SameSite`. Nenhum token no browser.

## Padrão: coleta de dados fora do processo web

Problema clássico: um agendador rodando dentro do processo web (APScheduler) quebra quando a aplicação escala para várias réplicas ou é reimplantada.

Solução que conduzi: migrar a coleta para **Azure Container Apps Jobs**, em rollout paralelo (o caminho antigo só é desligado depois de validar o novo).

```mermaid
flowchart LR
  UI["Front-end<br/>'rodar agora' / agendamento"] --> API[Backend web]
  API -->|dispara com parâmetros| JOB["Container Apps Job<br/>coletor"]
  SCH["Agendamento do Job"] --> JOB
  JOB --> DB[(PostgreSQL privado)]
  JOB --> EXT[(APIs de fornecedores)]
  JOB --> LA["Log Analytics<br/>+ alerta de falha"]
```

Antes da implementação, um **spike** respondeu: como o job é disparado, como recebe parâmetros, como se autentica no banco e nos serviços, o que a infra já oferece e o inventário completo de segredos a migrar para o cofre.

## Padrão: motor de score versionado

Para uma plataforma de KPIs de segurança, desenhei o cálculo de scores com três garantias:

1. **Um único caminho de escrita.** Coleta manual, "executar agora", agendamento e upload de planilha chamam o mesmo método. Nenhuma lógica de cálculo duplicada.
2. **Persistência append-only.** Cada coleta insere linhas novas e nunca sobrescreve. É o que sustenta histórico e tendência.
3. **Versionamento do algoritmo.** Toda linha carrega `algorithm_version`; as leituras filtram pela versão corrente. Uma fórmula nova nunca se mistura com a antiga na mesma série histórica. A versão anterior fica preservada só em testes de caracterização.

A metodologia (pesos por criticidade, agregação ponderada por sistema operacional, curvas de saúde) é documentada para o usuário final e linkada nos tooltips da própria tela.

## Infraestrutura em nuvem (Azure)

Arquitetura de referência que opero para uma aplicação web em produção:

- **Entrada:** Azure Front Door com rotas separadas para front-end estático e API.
- **Backend:** Azure Container Apps em VNet, com escala por HTTP.
- **Dados:** PostgreSQL Flexible Server só com acesso privado (Private DNS).
- **Saída:** NAT Gateway com IP fixo, usado para allowlist nos fornecedores.
- **IaC:** Terraform.
- **Observabilidade:** Log Analytics com alertas de falha dos jobs.

Faço **levantamentos de infraestrutura somente leitura** (Azure CLI) e registro achados com evidência, prioridade e ação sugerida, sem alterar nada no ato do levantamento.

## Como registro decisões

- **TRD (requisitos técnicos)** com a stack em uso e requisitos numerados (`RT-WEB-01`, `RT-BE-10`...) que todo código novo deve seguir.
- **Lacunas** marcadas explicitamente com recomendação ao lado, sem tratar como decisão.
- **Decisões fechadas** no topo de cada plano.
- **Revisões datadas** no próprio documento (v1.1, v1.2...) com o que mudou e por qual PR.

Detalhes em [Documentação como produto](documentacao.md).
