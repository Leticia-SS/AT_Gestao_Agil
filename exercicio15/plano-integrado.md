# Plano Integrado de Gestão, TarefaZen

Plano consolidado que serve de referência para a TarefaZen e para as squads futuras da Constela Softwares. Integra os frameworks ágeis, as métricas de fluxo, o modelo de cerimônias e as ferramentas e políticas de IA estabelecidas ao longo do AT, mostrando como cada peça se conecta às demais.

## Informações gerais

| Campo | Preenchimento |
| --- | --- |
| Projeto | TarefaZen |
| Versão do documento | v1.0 |
| Responsável pelo documento | [nome do facilitador ágil] |
| Time / integrantes | PO [nome], SM [nome], Developers [nomes], engenheiro de dados [nome] |
| Última revisão | [DD/MM/AAAA] |
| Próxima revisão prevista | [DD/MM/AAAA] |

## Estrutura do plano

### 1. Fundação: Scrum como contêiner e Scrumban como operação

O Scrum define o contêiner de Sprint de duas semanas, os papéis de PO, SM e Developers, e os artefatos de Product Backlog, Sprint Backlog e Increment. O Scrumban opera dentro desse contêiner, com board de quatro colunas, limites de WIP e classes de serviço. A Sprint Planning define a meta e o board governa o fluxo diário, de modo que o planejamento por Sprint dá previsibilidade e o fluxo contínuo absorve itens urgentes sem quebrar a meta.

### 2. Métricas de fluxo e decisão

As métricas monitoradas são cycle time, throughput, CFD, efficiency de fluxo e velocity. Elas alimentam a Sprint Review, a Retrospectiva e o dashboard de progresso, e são a base das decisões de priorização por CD3 e de diagnóstico de gargalo. O gargalo de revisão diagnosticado no Exercício 8 foi tratado com rodízio de revisores e limite de tamanho de pull request, e a eficiência de fluxo subiu de 33,3% para 62,5%.

### 3. Cerimônias integrando time técnico e de negócio

A Sprint Planning, a Daily, a Sprint Review e a Retrospectiva têm espaço explícito para o engenheiro de dados e para o time de produto, com o AI PM garantindo que a conversa seja integrada. O protocolo de Sprint Review para experimentos de modelo mostra objetivo, resultados de modelo, uso pelos pilotos e decisão de expandir, ajustar ou recuar.

### 4. Ferramentas e políticas de IA

As ferramentas de rastreabilidade são MLflow, DVC e W&B, integradas ao Jira no dashboard de progresso. As políticas são a DoD revisada do Exercício 4, o registro de riscos do Exercício 11, o registro de riscos da expansão do Exercício 13, a política de uso responsável do Exercício 14 e as classes de serviço do Exercício 7. Cada política entra como critério de qualidade e de governança em cada cerimônia e em cada item puxado.

### 5. Conexões entre as peças

A meta da Sprint define o que o board puxa, o board respeita WIP e classes de serviço, as métricas medem o fluxo, as cerimônias usam as métricas para decidir, as políticas de IA definem critérios de qualidade e governança, e as ferramentas de rastreabilidade alimentam o dashboard que comunica progresso sem reuniões manuais. A peça central é a Sprint Review, porque nela convergem fluxo, modelo, risco, decisão e comunicação.

```mermaid
flowchart TD
    subgraph Fundacao["Fundação"]
        SC["Scrum\nSprint, papéis, artefatos"]
        SB["Scrumban\nboard, WIP, classes de serviço"]
    end
    subgraph Fluxo["Fluxo e métricas"]
        M["Métricas\ncycle time, throughput, CFD, efficiency, velocity"]
        CD3["Priorização por CD3"]
    end
    subgraph Cerimonias["Cerimônias integradas"]
        PL["Sprint Planning"]
        DA["Daily"]
        RV["Sprint Review"]
        RT["Retrospectiva"]
    end
    subgraph IA["Ferramentas e políticas de IA"]
        F["MLflow, DVC, W&B"]
        P["DoD, riscos, política de uso responsável"]
    end
    DASH["Dashboard de progresso\nJira + rastreabilidade"]
    SC --> SB
    SB --> M
    M --> CD3
    M --> RV
    M --> RT
    PL --> RV
    DA --> RV
    RV --> RT
    RV --> P
    P --> F
    F --> DASH
    M --> DASH
    CD3 --> PL
```

## Adaptação para uma nova squad

O plano não deve ser copiado literalmente. Dois pontos de calibração: primeiro, o tamanho e a composição do time mudam os limites de WIP e a capacidade de revisão, então uma squad menor ou sem sênior precisa de WIP menor e de um plano de formação de revisores antes de adotar o mesmo fluxo; segundo, o tipo de iniciativa de IA muda o ciclo de treinamento e as métricas de modelo, então uma squad que constrói um modelo diferente precisa definir as próprias métricas de erro e confiabilidade, e não herdar as da sugestão de prazos.

## Histórico de revisões

| Versão | Data | Autor | O que mudou |
| --- | --- | --- | --- |
| v1.0 | 08/12/2026 | [nome] | Versão consolidada do plano integrado |

## Pendências em aberto

- [ ] Acordar com a diretoria a cadência de revisão do plano integrado
- [ ] Registrar o plano no repositório da Constela Softwares para uso das squads futuras
- [ ] Publicar o vídeo no YouTube como não listado e registrar o link em video/link-youtube.md