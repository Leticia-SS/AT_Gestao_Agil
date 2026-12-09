# Exercício 5 Do Scrum ao fluxo contínuo

## 5.1 Origem do Scrumban e adequação à TarefaZen

O Scrumban nasce como síntese entre Scrum e Kanban: mantém do Scrum a estrutura de Sprints, papéis e cerimônias que dão ritmo e planejamento, e incorpora do Kanban o fluxo contínuo, os limites de WIP, o sistema pull e a visualização do trabalho no board. Ele é mais adequado à TarefaZen do que abandonar o Scrum totalmente porque a squad já construiu valor com planejamento por Sprint e não precisa jogar isso fora para tratar bugs e ajustes pontuais; e é mais adequado do que manter Scrum puro porque o ritmo fixo de duas semanas não acomoda itens urgentes que chegam no meio da Sprint. O Scrumban permite que a squad continue planejando por Sprint para o roadmap principal e, ao mesmo tempo, trate itens urgentes em fluxo contínuo com classes de serviço, sem violar o compromisso da meta da Sprint.

## 5.2 Planejamento por Sprint versus fluxo contínuo

No Scrum puro, o planejamento é por Sprint: a squad seleciona itens, define uma meta e só entrega no fim do ciclo, o que dá previsibilidade mas engessa a entrada de itens novos. No Kanban puro, o fluxo é contínuo: o trabalho é puxado conforme a capacidade e os limites de WIP, o que dá agilidade mas dificulta o planejamento de médio prazo e a comunicação de roadmap. Para a TarefaZen, a proposta é híbrida: manter a Sprint Planning para o roadmap principal, com meta de Sprint e itens planejados, e reservar uma faixa de capacidade do board para itens urgentes em fluxo contínuo, tratados como classe de serviço expedite com limite explícito. Assim, o roadmap principal continua previsível e os itens urgentes não esperam duas semanas nem competem indefinidamente com o planejado.

## 5.3 Limites de WIP para o board da TarefaZen

Para uma squad de quatro desenvolvedores, a configuração proposta é: A fazer sem limite fixo, porque é fila de entrada e o controle está no puxamento; Em desenvolvimento com WIP 4, um item por desenvolvedor, para evitar que cada pessoa abra mais de um item ao mesmo tempo; Em revisão com WIP 2, porque a revisão é feita por pares e o gargalo histórico da squad está aí, então limitar a 2 força a revisão a ser tratada antes de puxar mais desenvolvimento; Pronto sem limite, porque é saída e não deve segurar trabalho. A justificativa é que o WIP 4 em desenvolvimento casa com o tamanho do time e o WIP 2 em revisão protege o gargalo, seguindo a lógica de que o limite deve ser menor na etapa mais lenta para o trabalho não se acumular ali.

```mermaid
flowchart LR
    AF["A fazer\n(sem limite)"] --> DEV["Em desenvolvimento\nWIP 4"]
    DEV --> REV["Em revisão\nWIP 2"]
    REV --> PRONTO["Pronto\n(sem limite)"]
    AF -.->|"puxar quando DEV < 4"| DEV
    DEV -.->|"puxar quando REV < 2"| REV
```


