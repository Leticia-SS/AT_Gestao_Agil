# Template de Documentação Assistida por IA, TarefaZen

Template reutilizável para registrar decisões técnicas, riscos e progresso das Sprints, com apoio de IA generativa e revisão humana obrigatória.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto / iniciativa | TarefaZen |
| Sprint ou ciclo | Sprint atual |
| Versão do documento | v0.1 |
| Responsável pelo documento | Leticia, facilitadora ágil |
| Revisado por | Product Owner da TarefaZen |
| Data | 09/12/2026 |
| Gerado com apoio de IA | Sim |

## Decisões técnicas

| ID | Decisão | Contexto | Alternativas consideradas | Responsável | Status | Vínculo com registro do Exercício 4 |
| --- | --- | --- | --- | --- | --- | --- |
| DT-001 | Adotar rodízio de revisores | Gargalo em revisão diagnosticado no Exercício 8 | Manter só o sênior, descartado por concentrar o gargalo | Scrum Master | Aprovada | D-003 |
| DT-002 | Limitar pull requests a 400 linhas | Pull requests grandes aumentavam o tempo de revisão | Manter sem limite, descartado por perpetuar a fila | Developers | Aprovada | D-002 |

## Riscos

| ID | Risco | Probabilidade | Impacto | Mitigação | Responsável | Status | Vínculo com registro de riscos do Exercício 11 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-001 | Viés nas sugestões de prazo por perfil de usuário | Média | Alto | Auditoria por segmento e revisão humana em casos sensíveis | Engenheiro de dados | Aberto | R-IA-001 |
| R-002 | Degradação do modelo com a base maior de dados | Alta | Alto | Reavaliação programada e critério de promoção ou descarte | Engenheiro de dados | Aberto | R-EXP-002 |

## Progresso

| Métrica | Valor da Sprint | Comparação com a Sprint anterior | Leitura |
| --- | --- | --- | --- |
| Cycle time médio | 4,45 dias | Estável | Fila em revisão ainda é o maior componente |
| Throughput semanal | 5,5 itens | Estável | Entrada de 6,25 ainda é maior que a saída |
| Velocity | 13 pontos | Queda de 6 pontos desde a S3 | Gargalo de revisão explica a queda |
| Eficiência de fluxo | 44,9% | Subiu de 33,3% na Sprint anterior | Ganho com o rodízio de revisores |

## Validação da saída de IA

| Trecho gerado pela IA | Status | Correção aplicada |
| --- | --- | --- |
| "Modelo em produção para todos os usuários" | Corrigido | Modelo está em avaliação no piloto |
| "Gargalo resolvido" | Corrigido | Gargalo reduzido, com fila de 2 itens em revisão |
| "Melhoria visual aprovada" | Removido | Melhoria visual não entrou nesta Sprint por priorização por CD3 |
| "Validado pelo PO em homologação" | Removido | Não estava nas atualizações da Sprint |
| "Segundo grupo piloto" | Removido | Nenhuma decisão de expansão foi tomada |

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v0.1 | 09/12/2026 | Leticia | Primeira versão do template, já revisada |

## Pendências em aberto

- [ ] Definir cadência de revisão do template, sugerida a cada duas Sprints
- [ ] Acordar com a diretoria quais seções podem ser geradas por IA sem revisão humana
- [ ] Registrar o template no repositório da Constela Softwares para uso das squads futuras