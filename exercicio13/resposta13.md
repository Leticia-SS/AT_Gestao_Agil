# Exercício 13 Rastreabilidade e escala

## 13.1 Registro de riscos e plano de resposta para a expansão

O registro de riscos da expansão foi construído com apoio de IA generativa e revisado manualmente, com os riscos genéricos substituídos por riscos específicos da TarefaZen. A IA sugeriu riscos vagos como "falha de segurança" e "má qualidade do modelo"; a versão revisada especifica o risco de a expansão para todos os usuários ampliar o impacto de sugestões enviesadas por perfil, o risco de a base maior de dados degradar o modelo se os dados de tarefas forem heterogêneos, e o risco de o custo de inferência crescer além do previsto com o volume de usuários. O registro completo está em `exercicio-13/registro-riscos-ia.md`, com risco, probabilidade, impacto, resposta, responsável e status, no mesmo formato do Exercício 11.

## 13.2 Ferramentas de rastreabilidade

As ferramentas escolhidas são MLflow para rastrear experimentos e versões do modelo, DVC para versionar os conjuntos de dados de treinamento e W&B para acompanhar as métricas de avaliação ao longo do tempo. A justificativa é que o MLflow é aberto, integra-se bem com o ambiente de desenvolvimento e registra parâmetros, métricas e artefatos de cada experimento, o que atende à necessidade de rastrear qual versão do modelo gerou qual sugestão. O DVC resolve o versionamento dos dados, que é o ponto mais frágil da iniciativa, porque o modelo depende de dados de tarefas e prazos reais que mudam com o tempo. O W&B complementa com visualização de métricas e comparação entre execuções, útil para a Sprint Review que discute expansão do piloto. A escolha prioriza ferramentas abertas e integráveis, porque a Constela Softwares terá várias squads construindo IA e precisa de padrão comum.

## 13.3 Adoção escalável e dashboard de progresso

A adoção escalável deve ser feita em três ondas: primeiro, a TarefaZen consolida o uso das três ferramentas e documenta o padrão no repositório da Constela Softwares; segundo, as squads que já vão construir IA adotam o mesmo padrão com um guia de onboarding e um template de projeto no MLflow; terceiro, a empresa define um repositório central de modelos e um conjunto mínimo de métricas obrigatórias por tipo de modelo. O dashboard de progresso deve integrar o Jira à ferramenta de rastreabilidade escolhida, mostrando em tempo real o status das Sprints, as métricas de fluxo do Exercício 8, as versões do modelo em avaliação e os riscos abertos do Exercício 11, para que a comunicação de progresso não dependa de reuniões manuais.

```mermaid
flowchart LR
    Jira["Jira\nSprints, board, itens"] --> Dash["Dashboard de progresso"]
    MLflow["MLflow\nexperimentos e versões do modelo"] --> Dash
    DVC["DVC\nversões dos dados"] --> Dash
    W["W&B\nmétricas de avaliação"] --> Dash
    Dash --> ST["Stakeholders\ndiretoria e squads futuras"]
```

O esboço de dashboard deve ter quatro blocos: fluxo, com cycle time, throughput e eficiência; modelo, com versão em avaliação e métricas de erro e confiabilidade; riscos, com riscos abertos e status de mitigação; e decisões, com as últimas decisões registradas no template do Exercício 4. A ferramenta de rastreamento principal é o MLflow, com o Jira como fonte de dados de fluxo e o dashboard consumindo os dois via API.