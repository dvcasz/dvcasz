# Documentação como produto

[← Voltar ao início](../README.md)

Documentação, para mim, é o que permite um time pequeno operar vários produtos sem depender da memória de ninguém.

## Base de conhecimento versionada

- Toda a documentação de P&D vive em um cofre **Obsidian** versionado em **git**, com sincronização automática.
- Um **índice central** é o ponto de entrada: cada iniciativa, o que é, o estado e como os documentos se ligam (com mapa em Mermaid).
- Cada nota tem bloco de **Relacionados** e "Voltar para", e o índice guarda um **registro de atualizações** datado.
- A mesma base é exposta aos agentes de IA por um servidor MCP (ver [IA aplicada](ia-aplicada.md)).

## Tipos de documento que mantenho

| Documento | Para que serve |
|---|---|
| **PRD** (requisitos de produto) | Problema, metas, personas, escopo, requisitos, UX, métricas de sucesso e status por épico |
| **TRD** (requisitos técnicos) | Stack em uso, requisitos numerados que todo código novo segue, lacunas com recomendação |
| **Plano de sprints** | Contexto, decisões fechadas, achados da investigação, backlog com pontos, responsáveis, critérios de aceite e DoD |
| **Spike** | Pergunta delimitada, levantamento (código, nuvem, documentação oficial) e opções com recomendação; a decisão fica com o time |
| **Runbook** | Arquitetura, instalação, operação, problemas encontrados e pendências |
| **Roteiro de teste manual** | Passo a passo de QA por funcionalidade (portal, RBAC, PCI, SOC) |
| **Registro de branches** | O que cada branch e PR fez e a qual plano se liga |
| **Metodologia** | Como um número é calculado, linkada a partir da própria interface |
| **Levantamento de infra** | Recursos, rede, fluxos, achados com evidência e prioridade, e os comandos usados |
| **Resumo quinzenal** | O que foi feito, a partir de commits, PRs e chamados |
| **Painel executivo** | Status semanal gerado por script a partir de dados |

## Regras de escrita

- **Datar tudo.** Documento sem data não diz se ainda vale.
- **Separar fato de suposição.** "Deduzido pelo nome", "a confirmar" e "não levantado" aparecem escritos.
- **Decisão ≠ recomendação.** Lacunas trazem recomendação; decisões ficam numa seção própria.
- **Fonte única.** Quando a documentação saiu do repositório de código, uma única base passou a ser a fonte, para evitar cópias divergentes.
- **Nunca registrar segredos**, nem em runbook.
- **Mostrar como foi feito.** Levantamentos incluem os comandos (somente leitura) para que qualquer pessoa reproduza.
