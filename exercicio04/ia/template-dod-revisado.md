# TarefaZen – Definition of Done e Decisões de Processo (versão revisada)

> Esse arquivo é a versão revisada do template gerado pela IA. A versão original está em `template-dod-gerado.md`. As correções estão marcadas com **[CORRIGIDO]** e explicadas nos blocos `> Correção:`.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen |
| Versão do documento | v0.1 |
| Responsável pelo documento | [nome do facilitador ágil] |
| Time / integrantes | PO [nome], SM [nome], Developers [nomes] |
| **[CORRIGIDO]** Cliente / stakeholder | Usuários piloto da TarefaZen e diretoria da Constela Softwares |
| Última revisão | [DD/MM/AAAA] |
| Próxima revisão prevista | [DD/MM/AAAA] |

> Correção: "Cliente / orientador" era contexto acadêmico. Na TarefaZen o stakeholder é o usuário piloto e a diretoria da Constela Softwares.

## Definition of Done

Uma tarefa só vai para "Concluído" quando todos os itens do nível correspondente estão marcados. Itens que não se aplicam são riscados com uma justificativa curta.

### Nível 1: tarefa / história de usuário

- [ ] Critérios de aceite da história atendidos e validados com o Product Owner
- [ ] Código revisado por pelo menos uma outra pessoa do time (pull request aprovado)
- [ ] **[CORRIGIDO]** Testes automatizados cobrindo o fluxo principal da funcionalidade e passando na pipeline
- [ ] **[CORRIGIDO]** Funcionalidade testada manualmente pelo Product Owner em ambiente de homologação
- [ ] Sem erros ou avisos novos no console e no build
- [ ] Funciona nos navegadores e dispositivos definidos pela squad
- [ ] Documentação atualizada (README, comentários, descrição da história)
- [ ] Branch integrada à principal sem conflitos
- [ ] **[CORRIGIDO]** Nenhum bug conhecido de severidade alta ou crítica em aberto na funcionalidade

> Correção: um bug óbvio com fluxo principal sem teste automatizado. Os critérios de teste automatizado do fluxo principal, teste manual do PO em homologação e ausência de bug alto/crítico fecham essa lacuna.

### Nível 2: sprint / entrega

- [ ] Todas as histórias da sprint no Nível 1 concluído ou replanejadas com justificativa
- [ ] Build publicado no ambiente de homologação [link]
- [ ] Teste de regressão básico executado
- [ ] Demonstração feita para usuários piloto e diretoria na Sprint Review
- [ ] Retrospectiva realizada e ações registradas na seção de decisões
- [ ] Pendências conhecidas (bugs, débitos técnicos) registradas no board

### Nível 3: release final

- [ ] Versão publicada no ambiente de produção [link]
- [ ] Plano de rollback definido
- [ ] Manual de uso ou guia rápido entregue aos usuários piloto
- [ ] **[CORRIGIDO]** Código-fonte e documentação entregues no repositório da Constela Softwares
- [ ] **[CORRIGIDO]** Comunicação de release feita à diretoria

> Correção: "Apresentação e material de entrega finalizados" era contexto acadêmico. Na TarefaZen o release final se prova pela publicação em produção, pelo plano de rollback e pela comunicação à diretoria.

## Rituais

| Ritual | Frequência | Duração | Objetivo |
| --- | --- | --- | --- |
| Sprint Planning | Início da Sprint, a cada duas semanas | Até 4 h na prática | Definir por que, o que e como da Sprint |
| **[CORRIGIDO]** Daily Scrum | Diária, em todos os dias de trabalho | Até 15 min | Inspecionar progresso rumo à meta e remover impedimentos |
| Sprint Review | Fim da Sprint | Até 2 h na prática | Inspecionar o Increment com usuários piloto e diretoria |
| Sprint Retrospective | Fim da Sprint | Até 1 h 30 na prática | Inspecionar o processo e definir melhorias |

> Correção: a versão da IA colocava a Daily como seg, qua, sex, o que contraria o próprio Exercício 3, que pede a Daily como evento diário. Ajustado para diária em dias de trabalho.

## Fluxo do quadro de tarefas

> **[CORRIGIDO]** Esta seção foi removida da versão do Exercício 4. O board com limites de WIP e classes de serviço só vão ser definidos mais adiante. Mantê-la aqui adiantaria escopo.

> Correção: no Exercício 4 a squad ainda está em Scrum puro, sem board Scrumban. 

## Comunicação

> **[CORRIGIDO]** Esta seção foi movida para anexo opcional, porque o Exercício 4 não pede política de comunicação. Ela pode voltar quando fizer sentido consolidar canais e tempos de resposta.

> Correção: o Exercício 4 pede DoD e registro de decisões. Política de comunicação está fora do escopo até o momento.