# TarefaZen – Definition of Done e Decisões de Processo

Este documento define quando uma entrega da TarefaZen está pronta e registra as decisões de processo do time, para que todos trabalhem com os mesmos critérios.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen |
| Versão do documento | v0.1 |
| Responsável pelo documento | [nome] |
| Time / integrantes | [nomes e papéis] |
| Cliente / orientador | [nome] |
| Última revisão | [DD/MM/AAAA] |
| Próxima revisão prevista | [DD/MM/AAAA] |

## Definition of Done

Uma tarefa só vai para "Concluído" quando todos os itens do nível correspondente estão marcados. Itens que não se aplicam são riscados com uma justificativa curta.

### Nível 1: tarefa / história de usuário

- [ ] Critérios de aceite da história atendidos e validados com quem pediu
- [ ] Código revisado por pelo menos uma outra pessoa do time (pull request aprovado)
- [ ] Testes escritos e passando (unitários e, quando couber, de integração)
- [ ] Sem erros ou avisos novos no console e no build
- [ ] Funciona nos navegadores / dispositivos definidos [listar]
- [ ] Documentação atualizada (README, comentários, descrição da história)
- [ ] Branch integrada à principal sem conflitos
- [ ] [critério próprio do time]

### Nível 2: sprint / entrega

- [ ] Todas as histórias da sprint no Nível 1 concluído ou replanejadas com justificativa
- [ ] Build publicado no ambiente de homologação [link]
- [ ] Teste de regressão básico executado
- [ ] Demonstração feita para o cliente / orientador
- [ ] Retrospectiva realizada e ações registradas na seção de decisões
- [ ] Pendências conhecidas (bugs, débitos técnicos) registradas no quadro
- [ ] [critério próprio do time]

### Nível 3: release final

- [ ] Versão publicada no ambiente de produção [link]
- [ ] Plano de rollback definido
- [ ] Manual de uso ou guia rápido entregue
- [ ] Apresentação e material de entrega finalizados
- [ ] Código-fonte e documentação entregues no repositório definido

## Critérios de aceite e qualidade

Cada área abaixo detalha o que significa "bem feito" para o time. Preencha os padrões acordados.

| Área | O que verificar | Padrão acordado |
| --- | --- | --- |
| Código | Convenções de estilo, nomes claros, sem código morto | [ex.: linter sem erros] |
| Testes | Cobertura mínima e casos de borda | [ex.: 70% de cobertura] |
| Revisão | Quem aprova e em quanto tempo | [ex.: 1 aprovação em até 24 h] |
| UX / acessibilidade | Contraste, foco por teclado, textos de erro | [ex.: checklist de acessibilidade] |
| Desempenho | Tempo de carregamento, consultas pesadas | [ex.: página em até 3 s] |
| Segurança | Dados sensíveis, validação de entrada, dependências | [ex.: sem segredos no repositório] |
| Documentação | README, API, decisões técnicas | [ex.: atualizada no mesmo PR] |
| Deploy | Ambiente, variáveis, migrações | [ex.: homologação antes de produção] |

## Registro de decisões de processo

Uma linha por decisão, da mais recente para a mais antiga. Decisões substituídas continuam na tabela com o status atualizado, nunca são apagadas.

| ID | Data | Decisão | Contexto / motivo | Alternativas consideradas | Responsável | Status |
| --- | --- | --- | --- | --- | --- | --- |
| D-003 | [DD/MM/AAAA] | [o que foi decidido] | [por que foi necessário decidir] | [outras opções e por que foram descartadas] | [nome] | Proposta |
| D-002 | [DD/MM/AAAA] | [o que foi decidido] | [contexto] | [alternativas] | [nome] | Aprovada |
| D-001 | [DD/MM/AAAA] | [o que foi decidido] | [contexto] | [alternativas] | [nome] | Aprovada |

Status possíveis: Proposta, Aprovada, Substituída (indicar o ID da nova decisão) e Descartada.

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
| Planejamento | [ex.: início da sprint] | [ex.: 1 h] | Escolher e estimar as histórias da sprint |
| Reunião diária | [ex.: seg, qua, sex] | [ex.: 15 min] | Alinhar andamento e bloqueios |
| Revisão / demonstração | [ex.: fim da sprint] | [ex.: 30 min] | Mostrar o entregue e coletar feedback |
| Retrospectiva | [ex.: fim da sprint] | [ex.: 30 min] | Definir melhorias de processo |

### Fluxo do quadro de tarefas

1. A Fazer: história escrita com critérios de aceite
2. Em andamento: uma pessoa responsável e limite de [N] itens por pessoa
3. Em revisão: pull request aberto e revisor indicado
4. Concluído: todos os itens da DoD do Nível 1 marcados

### Comunicação

- Canal principal: [WhatsApp / Discord / Slack / e-mail]
- Tempo esperado de resposta: [ex.: até 24 h em dias úteis]
- Bloqueios são avisados no mesmo dia, no canal principal
- Repositório e quadro: [links]

## Histórico de revisões e pendências

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | 08/12/2026 | [nome] | Primeira versão do template |

### Pendências em aberto

- [ ] Definir os critérios próprios do time nos três níveis da DoD
- [ ] Preencher os padrões acordados na tabela de qualidade
- [ ] Registrar as decisões já tomadas (D-001 em diante)
- [ ] Combinar a data da primeira revisão da DoD