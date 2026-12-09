# Exercício 4 Artefatos e qualidade

## 4.1 Product Backlog, Sprint Backlog e Increment

O Product Backlog é a lista ordenada e emergente de tudo que pode gerar valor na TarefaZen, e seu responsável é o Product Owner, que decide ordem e conteúdo. O Sprint Backlog é o subconjunto selecionado para a Sprint mais o plano de como entregá-lo, e seu responsável é a squad de Developers, que o atualiza diariamente. O Increment é a soma do que foi concluído e atende à Definition of Done ao fim da Sprint, e seu responsável é coletivamente a squad, com prestação de contas sobre a qualidade do que entrega. A distinção é de finalidade: o Product Backlog diz o que pode ser feito, o Sprint Backlog diz o que será feito agora e como, e o Increment diz o que já está pronto e utilizável.

## 4.2 Definition of Done e meta da Sprint

Definition of Done com cinco critérios objetivos: código revisado por pelo menos um outro desenvolvedor e aprovado no pull request; testes automatizados cobrindo o fluxo principal da funcionalidade e passando na pipeline; funcionalidade testada manualmente pelo Product Owner em ambiente de homologação com o fluxo principal descrito no item; documentação mínima da funcionalidade atualizada no repositório; e nenhum bug conhecido de severidade alta ou crítica em aberto na funcionalidade. Esses critérios previnem o episódio do contexto porque o bug óbvio teria sido pego na revisão ou no teste manual do PO, e a ausência de teste automatizado barraria a conclusão pelo segundo critério. A meta da Sprint atual deve ser um compromisso do time, não um resumo dos itens: por exemplo, "entregar o fluxo de criação de tarefas confiável o suficiente para um usuário piloto usar sem acompanhamento", o que orienta o time a perseguir qualidade e não apenas marcar itens como concluídos.

## 4.3 Template de documento com apoio de IA generativa

O template completo, com a versão gerada pela IA e a versão revisada pelo aluno com as correções destacadas, está em arquivo separado para manter este documento enxuto e evidenciar a validação manual. Os arquivos são `exercicio-04/ia/template-dod-gerado.md` (versão original da IA) e `exercicio-04/ia/template-dod-revisado.md` (versão revisada, com as correções marcadas com `**[CORRIGIDO]**` e um bloco `> Correção:` explicando o ajuste)