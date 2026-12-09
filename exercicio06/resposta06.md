# Exercício 6 Priorização por evidência

## 6.1 Sistema pull e impacto de puxar sem respeitar WIP

O sistema pull orienta a seleção de trabalho pela capacidade disponível da etapa seguinte, e não pela vontade de começar algo novo: um item só entra em desenvolvimento quando a coluna Em desenvolvimento tem espaço abaixo do WIP 4, e só entra em revisão quando Em revisão tem espaço abaixo do WIP 2. Puxar itens sem respeitar os limites de WIP quebra essa lógica e gera três efeitos sobre eficiência e previsibilidade: aumenta o trabalho em progresso, o que eleva o tempo de espera e o cycle time médio; sobrecarrega a etapa de revisão, que já é gargalo, fazendo o trabalho se acumular ali; e reduz a previsibilidade, porque a squad passa a ter muitos itens abertos e poucos concluídos, e o throughput semanal cai mesmo com mais gente ocupada. Na prática, o board congestionado do contexto é o sintoma desse desrespeito ao pull.

## 6.2 Custo de atraso e priorização por CD3

Atribuindo valores hipotéticos plausíveis, o ajuste na IA de sugestão de prazos tem impacto estimado de R$12.000 por mês em reclamações recorrentes de usuários piloto que deixariam de existir, com duração estimada de 3 semanas para implementar. A melhoria visual no board tem impacto de R$ 4.000 em valor percebido pela diretoria na demonstração externa, com duração estimada de 2 semanas. O CD3 é custo de atraso dividido pela duração: para o ajuste na IA, 12.000 / 3 = 4.000 por semana; para a melhoria visual, 4.000 / 2 = 2.000 por semana. A priorização pelo CD3 coloca o ajuste na IA à frente, com 4.000 por semana contra 2.000 por semana da melhoria visual.

Memória de cálculo para o relatório técnico:

```text
CD3(Ajuste IA) = 12.000 / 3 = 4.000 por semana
CD3(Melhoria visual) = 4.000 / 2 = 2.000 por semana
Ordem por CD3: Ajuste IA > Melhoria visual
```

## 6.3 Trade-off entre valor de negócio e complexidade técnica

O ajuste na IA tem valor de negócio recorrente, porque reduz reclamações de usuários piloto que já usam o produto, e complexidade técnica média, porque mexe em modelo e em dados de prazo. A melhoria visual tem valor de negócio pontual, porque serve à demonstração externa, e complexidade técnica baixa, porque é front-end. O resultado do CD3 deveria prevalecer sobre a pressão da diretoria, mas com uma ressalva de comunicação: o ajuste na IA resolve dor real de quem já usa o produto e tem retorno recorrente, enquanto a melhoria visual é uma aposta em percepção de curto prazo. A recomendação ao Product Owner é priorizar o ajuste na IA e negociar com a diretoria uma versão mínima da melhoria visual, ou um prazo honesto para ela depois do ajuste, deixando explícito que inverter a ordem troca valor recorrente por impressão pontual e ainda atrasa a redução de reclamações dos pilotos.