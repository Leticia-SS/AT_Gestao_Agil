# Registro de Riscos e Plano de Resposta, Expansão da Sugestão de Prazos, TarefaZen

Registro de riscos da expansão da funcionalidade de sugestão de prazos para todos os usuários, construído com apoio de IA generativa e revisado manualmente. Riscos genéricos sugeridos pela IA foram substituídos por riscos específicos da TarefaZen. Este documento complementa o registro de riscos do Exercício 11 e serve de referência para as squads futuras da Constela Softwares.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen, expansão da sugestão de prazos |
| Versão do documento | v0.1 |
| Responsável pelo documento | Leticia, facilitadora ágil |
| Time / integrantes | PO da TarefaZen, facilitadora ágil, quatro developers, engenheiro de dados |
| Última revisão | 09/12/2026 |
| Próxima revisão prevista | 23/12/2026 |

## Escala de avaliação

Probabilidade: Baixa, Média, Alta. Impacto: Baixo, Médio, Alto, Crítico. Status: Aberto, Mitigado, Monitorado, Encerrado.

## Registro de riscos da expansão

| ID | Risco | Probabilidade | Impacto | Plano de resposta | Responsável | Status |
| --- | --- | --- | --- | --- | --- | --- |
| R-EXP-001 | Ampliação do impacto de sugestões enviesadas por perfil de usuário, com prazos sistematicamente mais curtos para determinados grupos | Média | Crítico | Auditoria por segmento antes da expansão, com critério de bloqueio se a diferença entre segmentos exceder o limite acordado, e revisão humana em casos sensíveis | Engenheiro de dados, com apoio do AI PM | Aberto |
| R-EXP-002 | Degradação do modelo com a base maior de dados, se os dados de tarefas forem heterogêneos entre usuários | Alta | Alto | Reavaliação programada por ciclo de treinamento, comparação com a versão em piloto e critério explícito de promoção ou descarte | Engenheiro de dados | Aberto |
| R-EXP-003 | Custo de inferência crescendo além do previsto com o volume de usuários, inviabilizando o modelo economicamente | Média | Alto | Estimativa de custo por usuário antes da expansão, monitoramento de custo mensal e limite de gasto que dispara revisão do AI PM com a diretoria | AI PM, com apoio da diretoria | Aberto |
| R-EXP-004 | Perda de confiança dos usuários na expansão se a taxa de aceitação cair em relação ao piloto | Média | Alto | Monitoramento da taxa de aceitação por coorte de usuários e feedback fácil de aceitar, ajustar ou rejeitar | Time de produto | Aberto |
| R-EXP-005 | Vazamento de dados de tarefas entre usuários ou entre squads no ambiente de treinamento expandido | Baixa | Crítico | Política de uso de dados revisada para a expansão, anonimização quando aplicável e revisão jurídica antes de liberar para todos | PO, com apoio da diretoria | Aberto |
| R-EXP-006 | Dependência excessiva do fornecedor de modelo de linguagem, com mudança de preço ou política afetando a expansão | Média | Alto | Avaliação de fornecedor alternativo e isolamento da integração para permitir troca sem reescrever a funcionalidade | AI PM, com apoio dos Developers | Aberto |
| R-EXP-007 | Opacidade da sugestão em escala, com usuários não entendendo por que o prazo foi sugerido e tratando a sugestão como decisão final | Média | Médio | Explicabilidade mínima da sugestão e comunicação explícita de que é apoio, não decisão | Time de produto | Aberto |

## Revisão da saída de IA

| Risco sugerido pela IA | Status | Correção aplicada |
| --- | --- | --- |
| "Falha de segurança" | **[CORRIGIDO]** | Substituído por R-EXP-005, com foco em vazamento de dados de tarefas no ambiente de treinamento expandido |
| "Má qualidade do modelo" | **[CORRIGIDO]** | Desdobrado em R-EXP-001 (viés por perfil) e R-EXP-002 (degradação com base maior de dados), ambos específicos da TarefaZen |
| "Custos inesperados" | **[CORRIGIDO]** | Substituído por R-EXP-003, com estimativa de custo por usuário e limite de gasto definido |
| "Problemas de adoção" | **[CORRIGIDO]** | Substituído por R-EXP-004, com foco na taxa de aceitação por coorte de usuários |
| "Dependência de fornecedor" | Mantido | Reescrito como R-EXP-006, com isolamento da integração para permitir troca |

> Correção: a IA sugeriu riscos genéricos de qualquer projeto de IA. A versão revisada transforma cada um em risco específico da expansão da sugestão de prazos da TarefaZen, com plano de resposta verificável e responsável definido.

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | 09/12/2026 | Leticia | Primeira versão do registro de riscos da expansão, já revisada |

## Pendências em aberto

- [ ] Definir o limite quantitativo de diferença entre segmentos que bloqueia a expansão
- [ ] Estimar custo por usuário antes de liberar para todos
- [ ] Acordar com a diretoria o apetite a risco da expansão
- [ ] Registrar a decisão de expansão no template do Exercício 4