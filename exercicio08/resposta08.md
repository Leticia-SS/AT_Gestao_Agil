# Exercício 8 Métricas de fluxo

## 8.1 Cycle time médio e throughput semanal

Dados hipotéticos plausíveis de entrada e saída do board nas últimas quatro semanas:

- **Semana 1:** 6 itens concluídos, com cycle time de 4, 5, 3, 6, 4 e 5 dias;
- **Semana 2:** 5 itens concluídos, com cycle time de 5, 4, 6, 3 e 4 dias;
- **Semana 3:** 7 itens concluídos, com cycle time de 3, 4, 4, 5, 3, 6 e 4 dias;
- **Semana 4:** 4 itens concluídos, com cycle time de 6, 5, 4 e 5 dias.

O cycle time médio é a média de todos os 22 itens concluídos, que soma 4+5+3+6+4+5+5+4+6+3+4+3+4+4+5+3+6+4+6+5+4+5 = 97 dias, dividido por 22, resultando em aproximadamente 4,4 dias. O throughput semanal é a média de itens concluídos por semana: (6+5+7+4) / 4 = 22 / 4 = 5,5 itens por semana.

Memória de cálculo para o relatório técnico:

```text
Soma dos cycle times = 97 dias
Itens concluídos = 22
Cycle time médio = 97 / 22 ≈ 4,41 dias
Throughput semanal = (6+5+7+4) / 4 = 5,5 itens/semana
```

## 8.2 Burndown da Sprint restante

Dados hipotéticos da Sprint restante, com 20 pontos planejados e duração de 10 dias úteis. A linha ideal cai 2 pontos por dia: 20, 18, 16, 14, 12, 10, 8, 6, 4, 2, 0. O realizado é 20, 18, 17, 15, 14, 13, 11, 9, 7, 5, 3. Há um ponto de desvio claro no dia 6, quando o realizado é 13 e o ideal é 10, indicando que a squad está 3 pontos atrás do plano, provavelmente por itens que entraram no meio da Sprint ou por impedimento não removido a tempo. O desvio se mantém nos dias seguintes, o que sinaliza que não foi um atraso pontual, e sim um problema recorrente que precisa ser tratado antes do fim da Sprint.

```mermaid
xychart-beta
    title "Burndown da Sprint restante (TarefaZen)"
    x-axis "Dia útil" [0,1,2,3,4,5,6,7,8,9,10]
    y-axis "Pontos restantes" 0 --> 20
    line "Ideal" [20,18,16,14,12,10,8,6,4,2,0]
    line "Realizado" [20,18,17,15,14,13,11,9,7,5,3]
```

O que o desvio indica: a squad não está no caminho do plano ideal, e o desvio de 3 pontos a partir do dia 6 sugere que o escopo real da Sprint ficou maior que o planejado ou que o gargalo de revisão já está segurando itens. A recomendação é revisar o Sprint Backlog e checar se algum item pode sair do escopo da Sprint para proteger a entrega prometida ao cliente-piloto.

## 8.3 Gargalos de fluxo com CFD hipotético e métricas de fila

CFD hipotético com dados por dia útil, em itens:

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

O que se observa é que a coluna Em revisão cresce de 0 até 5 itens e permanece em 5 nos últimos dias, enquanto Em desenvolvimento diminui. A fila em revisão é o gargalo, com um item entrando por dia e menos de um saindo por dia, o que confirma a suspeita do Exercício 9 sobre a revisão de código.

```mermaid
xychart-beta
    title "Cumulative Flow Diagram hipotético (TarefaZen)"
    x-axis "Dia útil" [1,2,3,4,5,6,7,8,9,10]
    y-axis "Itens acumulados" 0 --> 12
    line "A fazer" [10,8,6,5,4,3,2,2,1,1]
    line "Em desenvolvimento" [0,2,3,3,3,3,3,2,2,1]
    line "Em revisão" [0,0,1,2,3,4,5,5,5,5]
    line "Pronto" [0,0,0,0,0,0,0,1,2,3]
```

As métricas de fila confirmam: a fila em revisão cresce de 0 para 5 itens, e a taxa de saída de revisão é menor que a de entrada, o que caracteriza acúmulo na etapa. O gargalo está em Em revisão, e a ação de melhoria deve atuar nessa etapa, o que conecta diretamente com o Exercício 9.