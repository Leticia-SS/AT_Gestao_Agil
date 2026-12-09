# Políticas de Classes de Serviço, TarefaZen

Documento publicável para toda a squad TarefaZen, com as classes de serviço, a política de expedite, as políticas por perfil de demanda, o critério de priorização por CD3 e o esboço do dashboard de acompanhamento.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen |
| Versão do documento | v0.2 |
| Responsável pelo documento | Leticia, facilitadora ágil |
| Time / integrantes | PO da TarefaZen, facilitadora ágil, quatro developers |
| Última revisão | 09/12/2026 |
| Próxima revisão prevista | 23/12/2026 |

## Classes de serviço

| Classe | Definição | Exemplos na TarefaZen | Critério de entrada |
| --- | --- | --- | --- |
| Expedite | Item que trava o uso do produto ou impede usuários piloto de trabalhar | Bug que impede login, erro que apaga tarefas | Triagem rápida do PO e decisão conjunta com a squad, com limite de 1 item simultâneo |
| Fix date | Item com data comprometida com cliente-piloto estratégico ou com a diretoria | Correção de cálculo de prazo prometida para uma reunião, melhoria pedida para demonstração externa | Data acordada e registrada no item, com priorização por CD3 quando competir com outro fix date |
| Standard | Melhoria planejada, sem data crítica | Ajuste no texto de notificação, melhoria de usabilidade | Entra no backlog ordenado pelo PO e é puxada conforme WIP disponível |
| Intangible | Melhoria interna da squad ou débito técnico sem prazo definido | Refatoração do módulo de listagem, reorganização do board por etiquetas | Entra no backlog sem data e só é puxada quando não há item de classe superior aguardando e há folga de WIP |

## Política de expedite

O limite é de um item expedite simultâneo no board. O item expedite passa por triagem rápida do PO, que confirma se o item realmente trava o uso do produto e registra a justificativa no registro de decisões do Exercício 4. Confirmada a triagem, o item entra direto em desenvolvimento, fura a fila das demais classes e não espera planejamento. Se um segundo bug crítico aparecer com um expedite já em andamento, a squad decide em conjunto qual dos dois é mais crítico e o outro espera na fila de expedite, para não transformar o expedite em regra geral.

## Políticas por perfil de demanda

| Perfil do contexto | Classe padrão | Política |
| --- | --- | --- |
| Bugs críticos que travam o uso do produto | Expedite | Triagem rápida do PO, entrada direta em desenvolvimento, limite de 1 simultâneo e justificativa registrada |
| Pedidos de clientes-piloto estratégicos | Fix date | Entram com data acordada e priorização por CD3 quando competirem entre si |
| Ideias de melhoria da própria squad | Intangible | Entram no backlog sem data e só são puxadas com folga de WIP e sem item superior aguardando |

## Critério de priorização por CD3

Quando dois itens da mesma classe competirem, a prioridade é dada pelo custo de atraso dividido pela duração (CD3). O item com maior CD3 por semana é puxado primeiro.

```text
CD3(Ajuste IA) = 12.000 / 3 = 4.000 por semana
CD3(Melhoria visual) = 4.000 / 2 = 2.000 por semana
Ordem por CD3: Ajuste IA > Melhoria visual
```

## Esboço do dashboard de classes de serviço

O dashboard deve mostrar, por classe de serviço, quantos itens estão em cada coluna do board em tempo real, com destaque para o expedite em andamento e para o WIP de cada coluna. A ferramenta de rastreamento a avaliar é o Jira com filtros por classe de serviço, porque a Constela Softwares tende a padronizar ferramentas entre squads e o Jira expõe API para o dashboard. Uma alternativa é uma ferramenta Kanban dedicada com API aberta, se a squad precisar de mais flexibilidade de classes.

```mermaid
flowchart TD
    subgraph Dashboard["Dashboard de classes de serviço em tempo real"]
        E["Expedite\nem andamento: 1 de 1"]
        F["Fix date\nitens: 2"]
        S["Standard\nitens: 5"]
        I["Intangible\nitens: 3"]
    end
    Board["Board TarefaZen\nA fazer, Em desenvolvimento, Em revisão, Pronto"] --> Dashboard
    Jira["Ferramenta de rastreamento\nJira ou Kanban dedicado com API"] --> Board
```

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | 08/12/2026 | Leticia | Primeira versão das políticas de classes de serviço |
| v0.2 | 09/12/2026 | Leticia | Dashboard incorporado ao documento e triagem do PO na política de expedite |

## Pendências em aberto

- [ ] Validar com o PO o critério de criticidade para decidir entre dois expedites simultâneos
- [ ] Definir a cadência de revisão das políticas, sugerida a cada duas Sprints
- [ ] Registrar no Jira as classes de serviço como campo obrigatório