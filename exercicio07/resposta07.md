# Exercício 7 Governança do fluxo

## 7.1 Classificação de seis itens em classes de serviço

Seis itens hipotéticos do backlog da TarefaZen classificados em classes de serviço distintas:

1. **Bug que impede o login de usuário piloto:** classe **expedite**, porque trava o uso do produto.
2. **Erro no cálculo de prazo que mostra data errada em tarefas já criadas:** classe **fix date**, porque tem prazo comprometido com cliente-piloto estratégico.
3. **Melhoria no dashboard de tarefas atrasadas pedida por cliente-piloto estratégico para uma reunião marcada:** classe **fix date**.
4. **Ajuste no texto de notificação por e-mail:** classe **standard**, porque é melhoria planejada sem data crítica.
5. **Ideia da squad de reorganizar o board por etiquetas:** classe **intangible**, porque é melhoria interna sem prazo definido.
6. **Refatoração do módulo de listagem de tarefas para reduzir débito técnico:** classe **intangible**, porque não tem prazo e o valor é indireto.

A classificação evita tratar tudo como urgente e dá à squad uma linguagem comum para decidir o que puxa primeiro.

## 7.2 Política de expedite e políticas por perfil

A política de expedite define que itens dessa classe furam a fila e entram direto em desenvolvimento, mas com limite explícito de um item expedite simultâneo no board; se outro bug crítico aparecer com um expedite já em andamento, a squad decide em conjunto qual dos dois é mais crítico e o outro espera, para não transformar o expedite em regra geral. Para os três perfis do contexto, as políticas são: bugs críticos seguem expedite com limite de um simultâneo e revisão obrigatória do PO antes de entrar; pedidos de clientes-piloto estratégicos seguem fix date, com data comprometida e priorização por CD3 quando competirem entre si; ideias de melhoria da squad seguem intangible, entram no backlog sem data e só são puxadas quando o board tem folga de WIP e não há item de classe superior aguardando. Isso garante que urgência real não se confunda com urgência percebida.

## 7.3 Documento publicável e dashboard futuro

O documento publicável deve ser entregue em arquivo separado, `exercicio-07/politicas-servico.md`, com as classes de serviço, o limite de expedite, as políticas por perfil e o critério de priorização por CD3, no mesmo formato do template do Exercício 4, para toda a squad consultar. O esboço de dashboard futuro deve mostrar, por classe de serviço, quantos itens estão em cada coluna do board em tempo real, com destaque para itens expedite em andamento e para o WIP de cada coluna, e indicar a ferramenta de rastreamento que a TarefaZen deveria avaliar: um board digital com suporte a classes de serviço e WIP, como Jira com filtros por classe, ou uma ferramenta Kanban dedicada que exponha os mesmos dados via API para o dashboard.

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

A ferramenta a avaliar é o Jira com filtros por classe de serviço, porque a Constela Softwares já tende a padronizar ferramentas entre squads e o Jira expõe API para o dashboard; uma alternativa é uma ferramenta Kanban dedicada com API aberta, se a squad precisar de mais flexibilidade de classes de serviço.