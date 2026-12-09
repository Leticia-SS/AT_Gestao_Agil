# Insights validados para a retrospectiva da TarefaZen

| # | Insight da IA | Status | Justificativa |
| --- | --- | --- | --- |
| 1 | Gargalo na revisão de código | Mantido | Sustentado pelo CFD acumulado do Exercício 8: fila em revisão cresce de 0 para 5 itens e a taxa de saída é menor que a de entrada. |
| 2 | Eficiência de fluxo baixa e melhora com queda da espera | Mantido | Confirmado pela memória de cálculo do 9.1: 44,9% antes e 62,5% depois, ganho de 17,6 pontos percentuais. |
| 3 | Contratar mais revisores | **[DESCARTADO]** | A diretoria não autoriza contratação neste trimestre, e os dados não sustentam essa conclusão como única saída. |
| 4 | Queda de velocity indica perda de motivação | **[DESCARTADO]** | Os dados não medem motivação. A hipótese do gargalo de revisão é verificável e suficiente para explicar a queda. |
| 5 | Melhorar a comunicação | **[CORRIGIDO]** | Genérico demais, sem dono nem prazo. Substituído por ações específicas no 9.4. |
| 6 | Cycle time alto deve ser reduzido | **[CORRIGIDO]** | Vago. Reescrito como meta concreta: reduzir a espera em revisão de 2,45 para 1,5 dia por item. |
| 7 | Throughput insuficiente para o roadmap | **[CORRIGIDO]** | O dado de 5,5 itens por semana é real do Exercício 8, mas a conclusão sobre o roadmap depende de comparação com o planejado, que a IA não tem. Reescrito como "monitorar throughput após a mudança do 9.1". |
| 8 | Adotar IA para revisar código automaticamente | **[DESCARTADO]** | Fora do escopo do trimestre, sem avaliação de custo, risco e maturidade. A IA inventou uma solução sem base nos dados. |
| 9 | Causa raiz é falta de testes automatizados | **[DESCARTADO]** | Contradiz os dados: o gargalo é de revisão, não de teste, e o Exercício 4 já trata da DoD. A IA confundiu etapas do fluxo. |
| 10 | PO deve participar das revisões de código | **[DESCARTADO]** | O PO não revisa código, é papel dos Developers. A IA atribuiu tarefa fora do papel. |

> Correção: dos 10 insights, 2 foram mantidos (1 e 2), 3 foram corrigidos (5, 6 e 7) e 5 foram descartados (3, 4, 8, 9 e 10). Os descartes evidenciam que a IA generalizou, inventou soluções fora do escopo e confundiu papéis e etapas do fluxo.