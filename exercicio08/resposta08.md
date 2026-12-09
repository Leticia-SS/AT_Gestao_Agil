# Exercício 8 Métricas de fluxo

## 8.1 Cycle time médio e throughput semanal

Dados hipotéticos plausíveis de entrada e saída do board nas últimas quatro semanas:

- **Semana 1:** 7 itens entraram, 6 itens saíram, com cycle time de 4, 5, 3, 6, 4 e 5 dias;
- **Semana 2:** 6 itens entraram, 5 itens saíram, com cycle time de 5, 4, 6, 3 e 4 dias;
- **Semana 3:** 7 itens entraram, 7 itens saíram, com cycle time de 3, 4, 4, 5, 3, 6 e 4 dias;
- **Semana 4:** 5 itens entraram, 4 itens saíram, com cycle time de 6, 5, 4 e 5 dias.

O cycle time médio é a média de todos os 22 itens concluídos, que soma 4+5+3+6+4+5+5+4+6+3+4+3+4+4+5+3+6+4+6+5+4+5 = 98 dias, dividido por 22, resultando em aproximadamente 4,5 dias. O throughput semanal é a média de itens concluídos por semana: (6+5+7+4) / 4 = 22 / 4 = 5,5 itens por semana. A taxa de entrada média é (7+6+7+5) / 4 = 6,25 itens por semana, maior que a taxa de saída, o que explica o acúmulo em revisão.

Memória de cálculo para o relatório técnico:

```text
Soma dos cycle times = 98 dias
Itens concluídos = 22
Cycle time médio = 98 / 22 ≈ 4,45 dias
Throughput semanal = (6+5+7+4) / 4 = 5,5 itens/semana
Taxa de entrada média = (7+6+7+5) / 4 = 6,25 itens/semana
Taxa de saída média = (6+5+7+4) / 4 = 5,5 itens/semana
```

## 8.2 Burndown da Sprint restante

Dados hipotéticos da Sprint restante, com 20 pontos planejados e duração de 10 dias úteis. A linha ideal cai 2 pontos por dia: 20, 18, 16, 14, 12, 10, 8, 6, 4, 2, 0. O realizado é 20, 18, 17, 15, 14, 13, 11, 9, 7, 5, 3. Há um ponto de desvio claro no dia 5, quando o realizado é 13 e o ideal é 10, indicando que a squad está 3 pontos atrás do plano, provavelmente por itens que entraram no meio da Sprint ou por impedimento não removido a tempo. O desvio se mantém nos dias seguintes, o que sinaliza que não foi um atraso pontual, e sim um problema recorrente que precisa ser tratado antes do fim da Sprint.

```mermaid
xychart-beta
    title "Burndown da Sprint restante (TarefaZen)"
    x-axis "Dia útil" [0,1,2,3,4,5,6,7,8,9,10]
    y-axis "Pontos restantes" 0 --> 20
    line "Ideal" [20,18,16,14,12,10,8,6,4,2,0]
    line "Realizado" [20,18,17,15,14,13,11,9,7,5,3]
```

O que o desvio indica: a squad não está no caminho do plano ideal, e o desvio de 3 pontos a partir do dia 5 sugere que o escopo real da Sprint ficou maior que o planejado ou que o gargalo de revisão já está segurando itens. A recomendação é revisar o Sprint Backlog e checar se algum item pode sair do escopo da Sprint para proteger a entrega prometida ao cliente-piloto.

## 8.3 Gargalos de fluxo com CFD acumulado e métricas de fila

CFD acumulado com dados por dia útil, em itens. Cada coluna mostra quantos itens já passaram por aquela etapa e ainda não saíram do fluxo, então A fazer cai à medida que itens começam, Em desenvolvimento inclui os que estão ali, Em revisão inclui os que estão ali e Pronto inclui os concluídos. A leitura correta é pela inclinação das faixas, não pelo valor isolado de cada coluna.

| Dia | A fazer | Em desenvolvimento | Em revisão | Pronto |
|----:|--------:|-------------------:|-----------:|-------:|
| 1   | 10 | 0 | 0 | 0 |
| 2   | 8  | 2 | 0 | 0 |
| 3   | 6  | 3 | 1 | 0 |
| 4   | 5  | 3 | 2 | 0 |
| 5   | 4  | 3 | 3 | 0 |
| 6   | 3  | 3 | 4 | 0 |
| 7   | 2  | 3 | 5 | 0 |
| 8   | 2  | 2 | 5 | 1 |
| 9   | 1  | 2 | 5 | 2 |
| 10  | 1  | 1 | 5 | 3 |

```mermaid
xychart-beta
    title "CFD acumulado, itens por dia útil (TarefaZen)"
    x-axis "Dia útil" [1,2,3,4,5,6,7,8,9,10]
    y-axis "Itens acumulados no fluxo" 0 --> 11
    line "A fazer" [10,8,6,5,4,3,2,2,1,1]
    line "Em desenvolvimento" [10,10,9,8,7,6,5,4,3,2]
    line "Em revisão" [10,10,10,10,10,10,10,9,8,7]
    line "Pronto" [0,0,0,0,0,0,0,1,2,3]
```

As métricas de fila confirmam o acúmulo: a taxa de entrada média é de 6,25 itens por semana e a taxa de saída média é de 5,5, então o fluxo recebe mais do que conclui. A fila em revisão cresce de 0 para 5 itens e permanece em 5 nos últimos dias, com tamanho médio de 3,0 itens e tempo de espera médio de 1,8 dia. O gargalo está em Em revisão, e a ação de melhoria deve atuar nessa etapa, o que conecta diretamente com o Exercício 9.

Memória de cálculo para o relatório técnico:

```text
CFD acumulado, A fazer = itens que ainda não começaram no dia
CFD acumulado, Em desenvolvimento = A fazer + Em desenvolvimento no dia
CFD acumulado, Em revisão = A fazer + Em desenvolvimento + Em revisão no dia
CFD acumulado, Pronto = total concluído até o dia

Tamanho médio da fila em revisão = (0+0+1+2+3+4+5+5+5+5) / 10 = 30 / 10 = 3,0 itens
Tempo de espera médio em revisão = 1,8 dia
Leitura: entrada 6,25 > saída 5,5, fila em revisão cresce, espera em revisão é o maior componente do cycle time
```

## 8.4 Tabela de entrada e saída por semana

O enunciado pede entrada e saída, então a tabela abaixo consolida o que entrou, o que saiu e o cycle time médio dos itens que saíram em cada semana.

| Semana | Itens que entraram | Itens que saíram | Cycle time médio dos que saíram |
|-------:|-------------------:|-----------------:|--------------------------------:|
| 1 | 7 | 6 | 4,5 dias |
| 2 | 6 | 5 | 4,4 dias |
| 3 | 7 | 7 | 4,2 dias |
| 4 | 5 | 4 | 4,8 dias |

A leitura da tabela é que a squad entrou 25 itens e saiu 22 no período, com saldo positivo de 3 itens em progresso, o que é coerente com o acúmulo em revisão mostrado no CFD e com a diferença entre taxa de entrada e taxa de saída.