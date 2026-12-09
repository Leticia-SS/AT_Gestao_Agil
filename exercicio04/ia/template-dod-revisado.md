# TarefaZen – Definition of Done e Decisões de Processo (versão revisada)

> Este arquivo é a versão revisada pelo aluno do template gerado pela IA. A versão original está em `template-dod-gerado.md`. As correções estão marcadas com **[CORRIGIDO]**, **[REMOVIDO]** e explicadas em blocos `> Correção:`.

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

> Correção: o episódio do Exercício 4 foi exatamente um bug óbvio com fluxo principal sem teste automatizado. Os critérios de teste automatizado do fluxo principal, teste manual do PO em homologação e ausência de bug alto/crítico fecham essa lacuna.

> Correção: o item "critérios de aceite" gerado pela IA foi mantido, e não removido, porque é critério legítimo de DoD. A versão revisada só o tornou específico da TarefaZen, com validação pelo Product Owner em vez de "quem pediu".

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

## Critérios de aceite e qualidade

| Área | O que verificar | Padrão acordado |
| --- | --- | --- |
| Código | Convenções de estilo, nomes claros, sem código morto | Linter sem erros |
| Testes | Cobertura mínima e casos de borda | 70% de cobertura no fluxo principal |
| Revisão | Quem aprova e em quanto tempo | 1 aprovação em até 24 h |
| UX / acessibilidade | Contraste, foco por teclado, textos de erro | Checklist de acessibilidade aplicado |
| Desempenho | Tempo de carregamento, consultas pesadas | Página em até 3 s |
| Segurança | Dados sensíveis, validação de entrada, dependências | Sem segredos no repositório |
| Documentação | README, API, decisões técnicas | Atualizada no mesmo pull request |
| Deploy | Ambiente, variáveis, migrações | Homologação antes de produção |

> Correção: a tabela de critérios de qualidade gerada pela IA foi mantida, porque complementa a DoD e cobre dimensões que a checklist não cobre. Os padrões acordados foram preenchidos com valores plausíveis para a TarefaZen, em vez de ficarem como placeholder.

## Registro de decisões de processo

Uma linha por decisão, da mais recente para a mais antiga. Decisões substituídas continuam na tabela com o status atualizado, nunca são apagadas.

| ID | Data | Decisão | Contexto / motivo | Alternativas consideradas | Responsável | Status |
| --- | --- | --- | --- | --- | --- | --- |
| D-003 | [DD/MM/AAAA] | Adotar rodízio de revisores, com dois desenvolvedores treinados no checklist de revisão, além do sênior | Gargalo em revisão diagnosticado no Exercício 8 e tratado no Exercício 9 sem contratação | Manter só o sênior como revisor, descartado por concentrar o gargalo em uma pessoa | Scrum Master, com apoio do sênior | Aprovada |
| D-002 | [DD/MM/AAAA] | Limitar pull requests a 400 linhas a partir da próxima Sprint | Pull requests grandes aumentavam o tempo de revisão e agravavam o gargalo | Manter sem limite, descartado por perpetuar a fila em revisão | Developers | Aprovada |
| D-001 | [DD/MM/AAAA] | Adotar a Definition of Done revisada deste documento como critério de conclusão da squad | Episódio do bug do Exercício 4, com funcionalidade declarada pronta sem teste e sem critério comum de conclusão | Manter a DoD informal, descartado por gerar interpretações diferentes de "terminar" | Product Owner e Developers | Aprovada |

Status possíveis: Proposta, Aprovada, Substituída (indicar o ID da nova decisão) e Descartada.

> Correção: a seção de registro de decisões de processo, que existia na versão da IA e tinha sido removida na revisão anterior, foi restaurada porque o enunciado do Exercício 4 pede o registro padronizado. As três decisões de exemplo mostram o formato em uso e conectam o registro ao gargalo do Exercício 9 e ao episódio do bug do próprio Exercício 4.

### Modelo para decisões que precisam de mais detalhe

```markdown
**D-XXX: [título curto da decisão]**
- Data: [DD/MM/AAAA]
- Participantes: [nomes]
- Problema: [o que motivou a decisão]
- Opções: (A) [...] (B) [...] (C) [...]
- Decisão: [opção escolhida e o porquê]
- Impacto: [o que muda no fluxo, na DoD ou no quadro]
- Revisar em: [data ou condição]
```

## Acordos de time

### Rituais

| Ritual | Frequência | Duração | Objetivo |
| --- | --- | --- | --- |
| Sprint Planning | Início da Sprint, a cada duas semanas | Até 4 h na prática | Definir por que, o que e como da Sprint |
| **[CORRIGIDO]** Daily Scrum | Diária, em todos os dias de trabalho | Até 15 min | Inspecionar progresso rumo à meta e remover impedimentos |
| Sprint Review | Fim da Sprint | Até 2 h na prática | Inspecionar o Increment com usuários piloto e diretoria |
| Sprint Retrospective | Fim da Sprint | Até 1 h 30 na prática | Inspecionar o processo e definir melhorias |

> Correção: a versão da IA colocava a Daily como seg, qua, sex, o que contraria o Guia Scrum 2020 e o próprio Exercício 3, que pede a Daily como evento diário. Ajustado para diária em dias de trabalho.

### Fluxo do quadro de tarefas

**[REMOVIDO]** Esta seção foi removida da versão do Exercício 4. O board com limites de WIP e classes de serviço só é definido no Exercício 5 (Scrumban) e no Exercício 7 (governança do fluxo). Mantê-la aqui adiantaria escopo e misturaria exercícios.

> Correção: no Exercício 4 a squad ainda está em Scrum puro, sem board Scrumban. A seção de fluxo do quadro deve migrar para o Exercício 5.

### Comunicação

**[REMOVIDO]** Esta seção foi movida para anexo opcional, porque o Exercício 4 não pede política de comunicação. Ela pode voltar no Exercício 15 (plano integrado de gestão), quando fizer sentido consolidar canais e tempos de resposta.

> Correção: o Exercício 4 pede DoD e registro de decisões. Política de comunicação é escopo do plano integrado do Exercício 15.

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | [DD/MM/AAAA] | [nome] | Primeira versão do template revisado, com DoD, critérios de qualidade e registro de decisões |

> Correção: a seção de histórico de revisões, que existia na versão da IA e tinha sido removida na revisão anterior, foi restaurada porque o Formato de entrega pede versão revisada e histórico consistente entre squads. Mantê-la é necessário para o registro padronizado que a Constela quer.

## Pendências em aberto

- [ ] Definir os critérios próprios do time nos três níveis da DoD
- [ ] Preencher a data das decisões D-001 a D-003
- [ ] Registrar a primeira revisão da DoD

> Correção: a seção de pendências, que existia na versão da IA e tinha sido removida na revisão anterior, foi restaurada porque é o que garante que o template não fique parado no tempo. As pendências foram reescritas para refletir o estado real do documento revisado, em vez de placeholders genéricos.