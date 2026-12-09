# Registro de Riscos de IA, TarefaZen

Documento de referência para a squad TarefaZen e para squads futuras da Constela Softwares que venham a construir funcionalidades de IA. Segue o formato do template do Exercício 4, com ID, risco, probabilidade, impacto, mitigação, responsável e status.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen, funcionalidade de sugestão de prazos |
| Versão do documento | v0.1 |
| Responsável pelo documento | [nome do facilitador ágil] |
| Time / integrantes | PO [nome], SM [nome], Developers [nomes], engenheiro de dados [nome] |
| Última revisão | [DD/MM/AAAA] |
| Próxima revisão prevista | [DD/MM/AAAA] |

## Escala de avaliação

Probabilidade: Baixa, Média, Alta. Impacto: Baixo, Médio, Alto, Crítico. Status: Aberto, Mitigado, Monitorado, Encerrado.

## Registro de riscos

| ID | Risco | Probabilidade | Impacto | Mitigação | Responsável | Status |
| --- | --- | --- | --- | --- | --- | --- |
| R-IA-001 | Viés nas sugestões de prazo, com prazos sistematicamente mais curtos para determinados perfis de usuário ou tipos de tarefa | Média | Alto | Auditoria periódica das sugestões por segmento de usuário e tipo de tarefa, com revisão humana em casos sensíveis e registro dos achados no template do Exercício 4 | Engenheiro de dados, com apoio do PO | Aberto |
| R-IA-002 | Degradação do modelo ao longo do tempo, quando o comportamento dos usuários muda e o modelo treinado com dados antigos perde qualidade | Alta | Alto | Monitoramento contínuo de erro médio e erro grave, reavaliação programada a cada ciclo de treinamento e critério explícito de promoção ou descarte da versão | Engenheiro de dados | Aberto |
| R-IA-003 | Dependência de dados de qualidade variável, com tarefas mal cadastradas gerando sugestões ruins | Alta | Médio | Validação de entrada, critérios mínimos de dados para treinamento e sinalização ao usuário quando a sugestão tem baixa confiança | Engenheiro de dados, com apoio dos Developers | Aberto |
| R-IA-004 | Opacidade da sugestão, quando o usuário não entende por que o prazo foi sugerido e perde confiança no assistente | Média | Médio | Explicabilidade mínima da sugestão e feedback fácil de aceitar, ajustar ou rejeitar | Time de produto, com apoio do engenheiro de dados | Aberto |
| R-IA-005 | Vazamento de dados de tarefas de usuários piloto para o ambiente de treinamento sem consentimento adequado | Baixa | Crítico | Política de uso de dados no piloto, anonimização quando aplicável e revisão jurídica antes da expansão | PO, com apoio da diretoria | Aberto |
| R-IA-006 | Dependência excessiva do fornecedor de modelo de linguagem, com mudança de preço ou de política do fornecedor afetando a funcionalidade | Média | Alto | Avaliação de alternativas de fornecedor e isolamento da integração para permitir troca sem reescrever a funcionalidade | AI PM, com apoio dos Developers | Aberto |
| R-IA-007 | Sugestões de prazo tratadas como decisão final pelo usuário, sem revisão humana, gerando prazos irreais aceitos automaticamente | Média | Alto | Deixar explícito na interface que a sugestão é apoio e não decisão, e incentivar ajuste humano antes de salvar | Time de produto | Aberto |

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | 08/12/2026 | [nome] | Primeira versão do registro de riscos de IA |

## Pendências em aberto

- [ ] Definir critério quantitativo de erro grave que dispara reavaliação do modelo
- [ ] Acordar com a diretoria o apetite a risco para expansão do piloto
- [ ] Registrar a decisão sobre anonimização de dados no template do Exercício 4