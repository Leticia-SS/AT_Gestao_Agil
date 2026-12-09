# Exercício 11 Fundamentos de gestão de projetos com IA

## 11.1 Níveis estratégico e tático na iniciativa da TarefaZen

No nível estratégico, as decisões cabem à diretoria da Constela Softwares: se vale investir continuamente na funcionalidade de sugestão de prazos, qual o apetite a risco de erro do modelo, qual o público-alvo da expansão, quais políticas de uso responsável de IA valem para a empresa e como a iniciativa se conecta ao portfólio de outras squads que vão construir IA. No nível tático, as decisões cabem à squad da TarefaZen: como o modelo é treinado e avaliado, quais dados entram no treinamento, qual a métrica de erro e de confiabilidade aceitável para o piloto, como as cerimônias integram engenheiro de dados e time de produto e como o experimento de modelo entra no planejamento da Sprint. A distinção importa porque misturar os dois níveis é o que faz a squad prometer expansão sem ter apetite a risco definido, ou a diretoria decidir detalhe técnico de treinamento sem base.

## 11.2 Ciclo de vida de projeto com IA versus software tradicional

No software tradicional, o ciclo de vida é requisito, design, implementação, teste, entrega e manutenção, e o que foi entregue tende a se manter estável até uma mudança de requisito. Em um projeto com IA, o ciclo de vida inclui coleta e validação de dados, treinamento do modelo, avaliação, implantação, monitoramento e reavaliação contínua, e o comportamento do modelo pode mudar com o tempo mesmo sem mudança de código, porque depende dos dados. Aplicando à sugestão de prazos da TarefaZen: a coleta e validação de dados de tarefas e prazos reais precede o treinamento; o treinamento gera uma versão do modelo; a avaliação compara erro médio e erro grave com a versão anterior; a implantação no piloto é seguida de monitoramento; e a reavaliação contínua decide se o modelo é promovido, ajustado ou descartado. A diferença prática é que o projeto de IA nunca "termina" na entrega, ele entra em ciclo de reavaliação, e o planejamento da Sprint precisa acomodar esse ciclo.

## 11.3 Riscos específicos de IA e estratégias de mitigação

Quatro riscos específicos da iniciativa da TarefaZen, com mitigação cada: primeiro, viés nas sugestões de prazo, que pode propor prazos sistematicamente mais curtos para certos perfis de usuário ou tipo de tarefa, mitigado por auditoria periódica de sugestões por segmento e por revisão humana das sugestões em casos sensíveis; segundo, degradação do modelo ao longo do tempo, quando o comportamento dos usuários muda e o modelo treinado com dados antigos perde qualidade, mitigado por monitoramento contínuo de erro médio e erro grave e por reavaliação programada a cada ciclo; terceiro, dependência de dados de qualidade variável, porque tarefas mal cadastradas geram sugestões ruins, mitigado por validação de entrada, critérios mínimos de dados para treinamento e sinalização ao usuário quando a sugestão tem baixa confiança; quarto, opacidade da sugestão, quando o usuário não entende por que o prazo foi sugerido e perde confiança, mitigado por explicabilidade mínima da sugestão e por feedback fácil de aceitar, ajustar ou rejeitar.

O registro de riscos completo deve ser entregue em arquivo separado, `exercicio-11/riscos-ia.md`, com risco, probabilidade, impacto, mitigação, responsável e status, no mesmo formato do template do Exercício 4, para servir de referência às squads futuras que vão construir IA.

```mermaid
flowchart TD
    R1["Viés nas sugestões"] --> M1["Auditoria por segmento e revisão humana"]
    R2["Degradação do modelo"] --> M2["Monitoramento de erro e reavaliação programada"]
    R3["Dados de qualidade variável"] --> M3["Validação de entrada e critérios mínimos de dados"]
    R4["Opacidade da sugestão"] --> M4["Explicabilidade mínima e feedback fácil"]
```