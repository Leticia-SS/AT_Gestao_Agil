# Exercício 10 Cerimônias em uma iniciativa de IA

## 10.1 Coordenação do AI PM entre engenheiro de dados e time de produto

O AI PM coordenaria as cerimônias garantindo que as duas trilhas, a de produto e a de modelo, tenham espaço explícito em cada evento e que a conversa seja integrada, não paralela. Na Sprint Planning, ele reserva um bloco para o engenheiro de dados explicar o que o modelo precisa aprender nesta Sprint e como isso se conecta à meta de produto, e outro para o time de produto dizer o que precisa do modelo para entregar valor. Na Daily, a pergunta é única para os dois grupos, com foco em impedimentos do fluxo, e o AI PM evita que a Daily vire duas reuniões separadas. Na Sprint Review, a apresentação é conjunta, com o time de produto mostrando a experiência do usuário e o engenheiro de dados mostrando o comportamento do modelo por trás dela. Na Retrospectiva, o AI PM facilita a discussão sobre o que funcionou e o que não funcionou na colaboração entre os dois grupos, não só sobre o processo de cada um isoladamente. A estratégia de lançar primeiro para um grupo piloto pequeno deve influenciar a agenda das próximas cerimônias porque a Review passa a ter como foco o feedback dos pilotos sobre o modelo, e a Planning seguinte prioriza ajustes com base nesse feedback antes de expandir, em vez de avançar para novos recursos.

## 10.2 Interpretação das métricas do modelo e decisão de expansão

Conjunto hipotético de métricas do modelo de sugestão de prazos: erro absoluto médio (MAE) de 1,8 dia na sugestão de prazo, contra um aceitável de até 2 dias para o piloto; taxa de sugestões aceitas pelos usuários piloto de 72%; taxa de erro grave, ou seja, sugestão de prazo mais de 5 dias fora do real, de 4%; e confiabilidade medida por consistência entre execuções do mesmo modelo no mesmo item, de 97%. A interpretação é que o modelo está dentro do aceitável no erro médio, tem aceitação razoável e erro grave baixo, mas os 4% de erro grave e os 28% de sugestões não aceitas ainda indicam espaço de melhoria. Na Sprint Review, a decisão informada por esses dados seria expandir de forma controlada, por exemplo, para um segundo grupo piloto, mantendo monitoramento do erro grave e da taxa de aceitação, e não expandir para todos os usuários de uma vez, porque 4% de erro grave em uma base grande vira volume relevante de insatisfação.

## 10.3 Ciclo de treinamento de modelo e o Sprint Backlog

Um novo ciclo de treinamento não se encaixa como tarefa comum de Sprint Backlog porque ele não tem a mesma natureza de um item de software: depende de coleta e validação de dados, pode levar mais de uma Sprint, tem resultado incerto até a avaliação e exige comparação com a versão anterior antes de promover o modelo. No Sprint Backlog, o que cabe é o trabalho planejável em torno do ciclo, como preparar o conjunto de dados, definir critérios de avaliação, rodar o experimento e comparar resultados, enquanto o treinamento em si é tratado como um experimento com ciclo próprio, com critério de promoção ou descarte ao final. Na prática, a Sprint seguinte da iniciativa deve reservar capacidade para o experimento de treinamento e para a avaliação, sem prometer que o modelo novo estará em produção ao fim da Sprint, porque isso dependeria do resultado do experimento.

## 10.4 Papel do AI PM na retrospectiva e protocolo de Sprint Review

O papel do AI PM na retrospectiva é facilitar a conversa entre engenheiro de dados e time de produto para que os dois lados entendam as restrições um do outro, traduzindo termos técnicos do modelo para o time de produto e necessidades de produto para o engenheiro de dados, e garantir que as ações acordadas tenham dono dos dois lados. O protocolo de Sprint Review para experimentos com o modelo de sugestão de prazos deve seguir esta ordem: primeiro, o AI PM abre com o objetivo do experimento e as métricas definidas; segundo, o engenheiro de dados apresenta os resultados do modelo, incluindo erro médio, erro grave, confiabilidade e comparação com a versão anterior; terceiro, o time de produto mostra como os usuários piloto usaram as sugestões e o que feedbacks indicaram; quarto, o AI PM conduz a discussão de decisão, expandir, ajustar ou recuar, com base nas métricas e no feedback; quinto, os stakeholders registram a decisão e as próximas ações. O que deve ser mostrado é resultado de experimento e feedback de uso, não demo de funcionalidade acabada, porque a iniciativa ainda está em fase de piloto.

```mermaid
sequenceDiagram
    participant AI as AI PM
    participant DE as Engenheiro de Dados
    participant TP as Time de Produto
    participant ST as Stakeholders
    AI->>ST: Objetivo do experimento e métricas
    DE->>ST: Resultados do modelo (erro médio, erro grave, confiabilidade)
    TP->>ST: Uso pelos pilotos e feedback
    AI->>ST: Conduz decisão (expandir, ajustar, recuar)
    ST->>AI: Registro da decisão e próximas ações
```