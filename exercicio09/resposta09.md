# Exercício 9 Melhoria contínua

## 9.1 Melhorias de fluxo e eficiência antes e depois

Duas melhorias que reduzem o gargalo de revisão sem depender de contratação: primeiro, adotar revisão em par com rodízio de revisores, treinando dois desenvolvedores além do sênior para aprovar mudanças críticas com base em um checklist acordado, o que amplia a capacidade de revisão sem contratar; segundo, quebrar pull requests grandes e separar a revisão de mudanças críticas da revisão de mudanças simples, para que o sênior revise só o que exige julgamento sênior e o restante flua pelos pares. A eficiência de fluxo é o tempo ativo dividido pelo tempo total, ou seja, ativo mais espera, e precisa fechar com o cycle time médio de 4,45 dias calculado no Exercício 8. Dados hipotéticos antes da mudança: tempo ativo médio de 2 dias e tempo de espera médio de 2,45 dias em revisão, eficiência = 2 / (2+2,45) = 2 / 4,45 = 44,9%. Depois da mudança: tempo ativo médio de 2,5 dias e tempo de espera médio de 1,5 dia, eficiência = 2,5 / (2,5+1,5) = 2,5 / 4,0 = 62,5%. A eficiência sobe de 44,9% para 62,5%, e o ganho vem da redução da espera, não do aumento do esforço. Isso dialoga com o CFD do Exercício 8, que mostrava a fila em revisão crescendo de 0 para 5 itens, e com a velocity em queda do 9.2, que é sintoma do mesmo gargalo.

Memória de cálculo para o relatório técnico:

```text
Eficiência antes = 2 / (2+2,45) = 2 / 4,45 ≈ 0,449 = 44,9%
Eficiência depois = 2,5 / (2,5+1,5) = 2,5 / 4,0 = 0,625 = 62,5%
Ganho = 62,5% - 44,9% = 17,6 pontos percentuais
Redução de espera em revisão = 2,45 - 1,5 = 0,95 dia por item
Coerência com o Exercício 8: cycle time médio de 4,45 dias fecha com o tempo ativo + espera antes da mudança
```

## 9.2 Tendência de velocity em seis Sprints

Histórico hipotético de velocity, em pontos: S1 = 18, S2 = 20, S3 = 19, S4 = 15, S5 = 14, S6 = 13. A média é 16,5 pontos, e há queda de 6 pontos entre a S3 e a S6, com a inflexão começando na S4. A leitura é que a squad não está perdendo capacidade de trabalhar, está perdendo capacidade de concluir: o gargalo de revisão diagnosticado no Exercício 8 segura itens na coluna Em revisão, eles não chegam a Pronto e não contam como velocity, mesmo com a squad ocupada. A tendência de queda, se mantida sem ação, projeta S7 em torno de 12 pontos, o que coloca em risco a entrega prometida ao cliente-piloto mencionada no Exercício 8. A ação do 9.1 ataca exatamente a causa, porque reduz a espera em revisão e devolve itens à coluna Pronto.

```mermaid
xychart-beta
    title "Velocity por Sprint (TarefaZen)"
    x-axis "Sprint" [S1,S2,S3,S4,S5,S6]
    y-axis "Pontos concluídos" 0 --> 20
    line "Velocity" [18,20,19,15,14,13]
```

Memória de cálculo para o relatório técnico:

```text
Média de velocity = (18+20+19+15+14+13) / 6 = 99 / 6 = 16,5 pontos
Variação S3→S6 = 13 - 19 = -6 pontos
Variação S4→S6 = 13 - 15 = -2 pontos
Projeção linear simples para S7 ≈ 12 pontos
```

## 9.3 Insights preliminares com IA generativa e validação manual

A análise com IA generativa foi feita sobre os dados já levantados no AT: CFD acumulado e fila em revisão do Exercício 8, cycle time médio de 4,45 dias, throughput de 5,5 itens por semana e taxa de entrada de 6,25, velocity de seis Sprints e as melhorias propostas no 9.1. A versão original da IA e a versão revisada estão em `exercicio-09/ia/insights-gerados.md` e `exercicio-09/ia/insights-validados.md`. A tabela de validação tem 10 insights, com 2 mantidos, 3 corrigidos e 5 descartados, e os insights validados entram como pauta da retrospectiva em 9.4.

## 9.4 Retrospectiva em texto e ata sintetizada com IA

A retrospectiva simulada abre com o facilitador apresentando os dados do 9.1, do 9.2 e do Exercício 8: fila em revisão crescendo, eficiência de fluxo de 44,9%, velocity caindo de 19 para 13 pontos e risco para a entrega prometida ao cliente-piloto. O time discute as causas e chega a três causas raiz: concentração de aprovação no sênior, pull requests grandes demais e revisão competindo com desenvolvimento sem prioridade explícita. As ações acordadas são específicas, com dono e prazo: treinar dois desenvolvedores no checklist de revisão até o fim da próxima Sprint, limitar pull requests a 400 linhas a partir da próxima Sprint e separar revisão crítica de revisão simples no board. A ata gerada pela IA e a ata revisada estão em `exercicio-09/ia/ata-gerada.md` e `exercicio-09/ia/ata-revisada.md`. Na revisão, corrigi ações genéricas como "melhorar a comunicação" e "reduzir o cycle time", removi a ação que a IA atribuiu ao PO sem base na discussão, e troquei por ações com dono, prazo e vínculo com os dados apresentados.