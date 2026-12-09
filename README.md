# Relatório Técnico, TarefaZen (AT de Gestão Ágil de Projetos e Produtos de Software)

Relatório técnico que acompanha a entrega do AT da TarefaZen, com a explicação das decisões de cada exercício, a memória de cálculo dos exercícios quantitativos (6, 8 e 9) e a indicação das imagens dos gráficos e diagramas para a versão de leitura no Google Docs.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Aluno | Leticia Saraiva |
| Disciplina | Gestão Ágil de Projetos e Produtos de Software |
| Projeto | TarefaZen, Constela Softwares |
| Repositório | https://github.com/Leticia-SS/AT_Gestao_Agil.git |
| Vídeo | [link do YouTube não listado, registrado em video/link-youtube.md] |
| Versão do relatório | v1.0 |
| Data | 09/12/2026 |

## Como ler este relatório

Este arquivo é a fonte da verdade no repositório. A versão de leitura no Google Docs é uma versão enxuta, com um parágrafo por exercício e as imagens dos gráficos e diagramas, exportadas dos arquivos `.mmd` em `exercicio-XX/mermaid/` e salvas em `imagens/`. A memória de cálculo dos exercícios 6, 8 e 9 está na seção final deste arquivo e deve ser reproduzida no Docs abaixo das imagens correspondentes, conforme o Formato de entrega.

## Sumário das decisões por exercício

### Exercício 1 Fundação do processo

Decisão central: adotar Scrum em vez de plano fechado, justificando pela incerteza do MVP e pelos pilares do empirismo. A justificativa para a diretoria deixa explícito como transparência, inspeção e adaptação aparecem no dia a dia da squad. Arquivo: `exercicio-01/resposta.md`.

### Exercício 2 Formação da squad

Decisão central: fixar por escrito responsabilidades e fronteiras de autoridade entre PO, SM e Developers, prevenindo o desenvolvedor que trata o facilitador como distribuidor de tarefas e o PO que sugere decisão técnica. Ação de mitigação para a heterogeneidade do time: sessão de alinhamento técnico e de processo na primeira semana. Arquivo: `exercicio-02/resposta.md`.

### Exercício 3 Primeiro ciclo

Decisão central: conduzir a primeira Sprint Planning pela meta e não pela ordem da lista, com meta de fluxo mínimo de uso (cadastro, criação e visualização de tarefas) e Daily orientada a impedimentos e progresso rumo à meta. Arquivo: `exercicio-03/resposta.md`.

### Exercício 4 Artefatos e qualidade

Decisão central: distinguir Product Backlog, Sprint Backlog e Increment e construir uma DoD com cinco critérios objetivos que previnem o bug do contexto. O template gerado por IA foi revisado manualmente, com correções destacadas. Arquivos: `exercicio-04/resposta.md`, `exercicio-04/ia/template-dod-gerado.md`, `exercicio-04/ia/template-dod-revisado.md`.

### Exercício 5 Do Scrum ao fluxo contínuo

Decisão central: adotar Scrumban em vez de abandonar Scrum ou manter Scrum puro, com Sprint Planning para o roadmap principal e fluxo contínuo para urgentes. WIP definido em desenvolvimento 4 e revisão 2. Arquivo: `exercicio-05/resposta.md`, `exercicio-05/mermaid/board-wip.mmd`.

### Exercício 6 Priorização por evidência

Decisão central: priorizar pelo CD3, com o ajuste na IA à frente da melhoria visual, e negociar com a diretoria uma versão mínima da melhoria visual em vez de inverter a ordem. Memória de cálculo na seção final. Arquivo: `exercicio-06/resposta.md`, `exercicio-06/memoria-calculo.md`.

### Exercício 7 Governança do fluxo

Decisão central: classificar o backlog em classes de serviço e limitar o expedite a um item simultâneo, com políticas diferenciadas para bugs críticos, clientes-piloto estratégicos e ideias da squad. Arquivos: `exercicio-07/resposta.md`, `exercicio-07/politicas-servico.md`, `exercicio-07/mermaid/dashboard-servico.mmd`.

### Exercício 8 Métricas de fluxo

Decisão central: medir o desempenho com cycle time, throughput, Burndown e CFD, identificando desvio a partir do dia 5 e gargalo em revisão. Memória de cálculo na seção final. Arquivos: `exercicio-08/resposta.md`, `exercicio-08/memoria-calculo.md`, `exercicio-08/mermaid/burndown.mmd`, `exercicio-08/mermaid/cfd.mmd`.

### Exercício 9 Melhoria contínua

Decisão central: atacar o gargalo de revisão sem contratação, com rodízio de revisores e separação entre revisão crítica e simples, elevando a eficiência de fluxo de 33,3% para 62,5%. Insights e ata gerados por IA foram validados e corrigidos manualmente. Memória de cálculo na seção final. Arquivos: `exercicio-09/resposta.md`, `exercicio-09/memoria-calculo.md`, `exercicio-09/ia/insights-gerados.md`, `exercicio-09/ia/insights-validados.md`, `exercicio-09/ia/ata-gerada.md`, `exercicio-09/ia/ata-revisada.md`, `exercicio-09/mermaid/velocity.mmd`.

### Exercício 10 Cerimônias em uma iniciativa de IA

Decisão central: integrar engenheiro de dados e time de produto em todas as cerimônias, com AI PM coordenando, e decidir a expansão do piloto com base em métricas de erro e confiabilidade, não em impressão. Arquivos: `exercicio-10/resposta.md`, `exercicio-10/mermaid/cerimonia-integrada.mmd`.

### Exercício 11 Fundamentos de gestão de projetos com IA

Decisão central: separar decisões estratégicas (diretoria) de táticas (squad) e tratar o ciclo de vida de IA como contínuo, com reavaliação do modelo. Quatro riscos específicos mapeados com mitigação. Arquivos: `exercicio-11/resposta.md`, `exercicio-11/riscos-ia.md`, `exercicio-11/mermaid/riscos-ia.mmd`.

### Exercício 12 Documentação e comunicação assistidas por IA

Decisão central: delegar à IA a síntese de dados já registrados, com revisão humana obrigatória, e nunca delegar decisão de priorização ou de risco. Relatório de status e template gerados por IA foram revisados com correções destacadas. Arquivos: `exercicio-12/resposta.md`, `exercicio-12/ia/relatorio-status-gerado.md`, `exercicio-12/ia/relatorio-status-revisado.md`, `exercicio-12/ia/template-doc-ia.md`.

### Exercício 13 Rastreabilidade e escala

Decisão central: adotar MLflow, DVC e W&B para rastrear experimentos, dados e métricas, com adoção escalável em três ondas e dashboard integrando Jira e rastreabilidade. Arquivos: `exercicio-13/resposta.md`, `exercicio-13/registro-riscos-ia.md`, `exercicio-13/mermaid/dashboard-progresso.mmd`.

### Exercício 14 Governança ética da IA em gestão ágil

Decisão central: tratar o viés relatado como problema técnico e ético, com auditoria por segmento, revisão humana obrigatória, canal de contestação e revisão ética e jurídica antes de expandir. Arquivos: `exercicio-14/resposta.md`, `exercicio-14/politica-ia-responsavel.md`.

### Exercício 15 Plano integrado de gestão

Decisão central: consolidar Scrum, Scrumban, métricas, cerimônias e políticas de IA em um plano em que cada peça se conecta às demais, com adaptação e não cópia para squads futuras. Arquivos: `exercicio-15/plano-integrado.md`, `exercicio-15/mermaid/plano-integrado.mmd`.

## Memória de cálculo

### Exercício 6, custo de atraso e CD3

```text
CD3(Ajuste IA) = 12.000 / 3 = 4.000 por semana
CD3(Melhoria visual) = 4.000 / 2 = 2.000 por semana
Ordem por CD3: Ajuste IA > Melhoria visual
```

### Exercício 8, cycle time e throughput

```text
Soma dos cycle times = 98 dias
Itens concluídos = 22
Cycle time médio = 98 / 22 ≈ 4,45 dias
Throughput semanal = (6+5+7+4) / 4 = 5,5 itens/semana
```

### Exercício 8, Burndown da Sprint restante

```text
Ideal: 20,18,16,14,12,10,8,6,4,2,0
Realizado: 20,18,17,15,14,13,11,9,7,5,3
Desvio no dia 5: realizado 13, ideal 10, desvio de 3 pontos
```

### Exercício 8, CFD hipotético (itens por dia útil)

```text
Dia 1: 10/0/0/0
Dia 2: 8/2/0/0
Dia 3: 6/3/1/0
Dia 4: 5/3/2/0
Dia 5: 4/3/3/0
Dia 6: 3/3/4/0
Dia 7: 2/3/5/0
Dia 8: 2/2/5/1
Dia 9: 1/2/5/2
Dia 10: 1/1/5/3
Ordem das colunas: A fazer / Em desenvolvimento / Em revisão / Pronto
Gargalo: Em revisão, fila cresce de 0 para 5 itens
```

### Exercício 9, eficiência de fluxo

```text
Eficiência antes = 2 / (2+4) = 0,333 = 33,3%
Eficiência depois = 2,5 / (2,5+1,5) = 0,625 = 62,5%
Ganho = 62,5% - 33,3% = 29,2 pontos percentuais
Redução de espera em revisão = 4 - 1,5 = 2,5 dias por item
```

### Exercício 9, velocity em seis Sprints

```text
Média de velocity = (18+20+19+15+14+13) / 6 = 99 / 6 = 16,5 pontos
Variação S3→S6 = 13 - 19 = -6 pontos
Variação S4→S6 = 13 - 15 = -2 pontos
Projeção linear simples para S7 ≈ 12 pontos
```