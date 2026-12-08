# Liderança de P&D

[← Voltar ao início](../README.md)

Como eu conduzo uma área de Pesquisa & Desenvolvimento que precisa entregar inovação **e** sustentar o que já está em produção, com time enxuto e dedicação parcial.

## Princípios

1. **Nada começa sem backlog estimado.** Toda iniciativa vira Product Goal, épicos, histórias com critério de aceite e cronograma em sprints antes da primeira linha de código.
2. **Capacidade real, não desejada.** O plano é dimensionado pelas horas que as pessoas de fato têm. Se o time cai pela metade, o cronograma mostra isso na hora.
3. **"Pronto" inclui hardening.** Funcionar não é estar concluído. Um projeto só vai para produção com checklist de segurança, documentação, responsável pela sustentação e validação da área cliente.
4. **Transparência para cima.** A diretoria recebe status semanal com riscos e decisões pendentes, não só conquistas.
5. **Investigar antes de planejar.** Planos partem de uma leitura do estado real do código e da infraestrutura, não de suposições.

## Método: Scrum adaptado

Uso Scrum como base, com ajustes para o contexto de P&D:

| Elemento | Como aplico |
|---|---|
| Sprints | 2 a 3 semanas, com Sprint Goal explícito |
| Estimativa | Story points em Fibonacci (1, 2, 3, 5, 8, 13) via planning poker, para evitar o efeito manada |
| Horas de referência | Quando a restrição é dedicação parcial, uso pontos **com** horas de referência, recalibradas pela velocidade medida |
| Spikes | Itens de investigação com escopo fechado e entregável em documento (ex.: spike de migração para jobs em nuvem) |
| Definition of Done | Comum a todos os projetos, inclui hardening, documentação e validação do cliente |
| Cerimônias | Contabilizadas na capacidade (~25% da sprint em dedicação parcial) |

### Dimensionamento por capacidade

Exemplo real de cálculo de capacidade de um projeto de IA com dedicação parcial:

| Cenário | Capacidade bruta (2 semanas) | Cerimônias | Capacidade útil |
|---|---|---|---|
| 2 pessoas × 4 h/semana | 16 h-pessoa | ~4 h | **~12 pts** |
| Sprint com feriado | ~14 h-pessoa | ~4 h | **~10 pts** |
| 1 pessoa × 4 h/semana | 8 h-pessoa | ~2 h | **~6 pts** |

> Hora extra não entra na capacidade. Ela é exceção, planejada com cota por projeto e controle semanal, nunca a premissa do cronograma.

## Gestão de portfólio

Mantenho três camadas de visibilidade:

```mermaid
flowchart TD
  BL["Backlog de projetos<br/>(fila em segundo plano)"] --> TR["Triagem<br/>valor × risco × esforço"]
  TR --> PL["Planejamento<br/>épicos, sprints, DoD"]
  PL --> EX["Execução<br/>sprints e PRs"]
  EX --> PE["Painel executivo semanal"]
  PE --> CEO["Resumo para a diretoria<br/>(4 slides)"]
  EX --> RA["Resumo quinzenal de atividades"]
```

- **Backlog de projetos:** visão de todas as iniciativas em segundo plano, com status (levantamento → planejamento → execução → em uso pendente de conclusão → concluído) e prioridade.
- **Triagem:** método e agenda para decidir o que entra, o que espera e o que é descartado.
- **Projetos ativos:** cada um com cronograma, backlog e notas de sprint.

## Comunicação executiva

Toda quarta-feira gero um **painel executivo** com:

- manchete da semana em uma frase;
- semáforo por projeto (no prazo, em atenção, crítico) e percentual de avanço;
- entregas, próximos marcos e riscos com ação proposta;
- **decisões pendentes** que dependem da diretoria;
- **custo de nuvem por projeto** frente ao orçamento aprovado.

O painel é gerado a partir de um arquivo de dados (JSON) por script, nunca editado à mão, o que garante histórico consistente semana a semana. A partir dele sai um resumo de 4 slides para o CEO.

> Separo o que é **acompanhamento interno** (riscos, detalhe técnico) do que é **vitrine** (conquistas). Os dois são verdadeiros; só mudam de público.

## FinOps e governança de custo

- Todo projeto que vai para a nuvem passa por **go/no-go com custo anual estimado** aprovado pela diretoria.
- Quando a estimativa muda (região, SKU, quota), o custo revisado volta para reaprovação **antes** do provisionamento.
- Custo real é acompanhado mensalmente por projeto e por serviço, com budgets e alertas na assinatura.

## Gestão de riscos e decisões

- Riscos são registrados com **ação de mitigação**, não só descrição.
- Decisões fechadas com o time ficam escritas no topo de cada plano ("Decisões já fechadas"), para não serem rediscutidas a cada sprint.
- Lacunas técnicas são marcadas como **lacuna + recomendação**, sem fingir que já são decisão tomada.

## Gestão de pessoas e jornada

- Planejamento de horas extras anual com cota por projeto, base legal documentada (CLT) e controle diário com semáforo.
- Divisão clara de papéis por plano (ex.: design e front-end com uma pessoa, back-end e QA com outra), homologada com a liderança.
- Acumulo papéis de Product Owner e Scrum Master quando o time é pequeno, deixando isso explícito no plano.
