# 04 — Dados e integrações

## Modelo do ecossistema

O inventário segue o modelo de objetos da própria Meta. Em 2026 a Meta separou a antiga WABA em dois ativos: a
**WhatsApp account** (números, display name) e a **Messaging account** (templates, cobrança, webhooks), compartilhados
separadamente. O ID legado da WABA passou a identificar a Messaging account.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
erDiagram
    PORTFOLIO ||--o{ WABA : "possui"
    PORTFOLIO ||--o{ SYSTEM_USER : "possui"
    PORTFOLIO ||--o{ APP : "possui"
    PORTFOLIO ||--o{ LINHA_DE_CREDITO : "possui"
    WABA ||--o{ NUMERO : "contém"
    WABA ||--o{ TEMPLATE : "contém"
    WABA }o--o{ APP : "inscrição de webhook"
    WABA }o--o{ SYSTEM_USER : "atribuição com tarefas"
    WABA }o--o| LINHA_DE_CREDITO : "forma de pagamento"
    WABA }o--o{ PARCEIRO : "compartilhada com (máx. 2)"
```

## O que o inventário guarda

| Entidade | Campos coletados | Observação |
|---|---|---|
| Portfolio | verificação da empresa, limites efetivos | A verificação libera de 2 para 20 números |
| Conta (WABA) | moeda, fuso, status de review, tipo de propriedade, namespace de templates, apps inscritos | O tipo de propriedade responde se a conta é própria ou criada por parceiro |
| Número | status, quality rating, status do nome, tier, throughput, selo oficial, modo da conta | Nenhum telefone de titular, só números de atendimento da empresa |
| App | apps próprios e de terceiros, onde cada um está inscrito | A inscrição revela quem de fato opera cada conta |
| System user | papel, ativos atribuídos, **onde** o token vive e quando foi criado | Nunca o valor do token |
| Template | nome, idioma, status, categoria, qualidade | Para conferência e para o de/para em migrações |

Toda linha tem "Atualizado em", porque status, tier e quality rating mudam sozinhos. Campo desconhecido é `?`: um
inventário com chute errado é pior do que um incompleto.

## Pipeline de dados

Não há banco: o destino de todo dado é o repositório versionado. A coleta na Meta é somente leitura, e cada entrada
tem um caminho próprio até a camada de conhecimento que a guarda.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph FON["Fontes   "]
        f1["Graph API<br/>(WhatsApp e Instagram,<br/>versão fixada)"]
        f2["Documentação oficial<br/>da Meta"]
        f3["Operações executadas<br/>(runbooks)"]
    end

    subgraph TRA["Coleta e transformação   "]
        t1["Validação do token<br/>(tipo, expiração, escopos)"]
        t2["Varredura somente leitura<br/>(campos escalares em lotes,<br/>edges em chamadas próprias,<br/>paginação completa)"]
        t3["Linha do inventário<br/>(data de atualização,<br/>campo desconhecido vira ?)"]
        t4["Resumo temático<br/>(URL oficial + data de consulta)"]
        t5["Registro da operação<br/>(autorização, tempos medidos)"]
    end

    subgraph DES["Destinos no repositório (Git)   "]
        d1["Inventário vivo<br/>(+ histórico de ativos removidos)"]
        d2["Pendências priorizadas"]
        d3["Doc oficial resumida"]
        d4["Log de operações<br/>(append-only)"]
        d5["Memória<br/>(decisões, lições)"]
    end

    f1 --> t1 --> t2 --> t3 --> d1
    t2 -->|"alertas"| d2
    f2 --> t4 --> d3
    f3 --> t5 --> d4
    d4 -->|"lições"| d5

    class f1,f2 ext
    class f3 canal
    class t1 seg
    class t2 destaque
    class t3,t4,t5 app
    class d1,d2,d3,d4,d5 dados
    style FON fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style TRA fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DES fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Primeiro mapeamento

Antes do repositório, ninguém tinha o mapa completo. A primeira coleta, feita em um dia, levantou mais de uma dúzia de
contas, dezenas de números, mais de uma dezena de apps (próprios e de terceiros) e os system users do portfolio. Ela
respondeu perguntas que estavam abertas há tempo:

- **Quem opera cada conta:** a lista de apps inscritos em cada WABA mostrou quais contas são da plataforma própria e
  quais passam por plataformas de parceiros. Esse virou o primeiro passo de qualquer análise: se há app de terceiro, a
  mudança não é decisão só da empresa.
- **De onde vinham moedas estrangeiras:** algumas contas em moeda estrangeira eram onboardings de parceiros que não
  avançaram, todas sem número conectado. O risco foi rebaixado com evidência.
- **Números que saíram:** o status `MIGRATED` marca o número que deixou a conta, e explicou uma migração de plataforma
  anterior.

## Padrões de uso da Graph API

Aprendidos na coleta, registrados como regra:

| Regra | Por quê |
|---|---|
| Versão fixada em todas as chamadas | Comportamento estável; migração de versão é decisão registrada |
| Consulta em lote só com campos escalares; toda edge em chamada própria | Uma edge que falha (erro 500 em algumas contas) derruba a consulta inteira, com um erro genérico que não diz qual campo |
| Lotes de poucas contas quando há expansão aninhada | Lote grande devolve o erro genérico "unknown error"; o mesmo pedido com quatro contas funciona |
| Isolar antes de reduzir | Diante do erro genérico, testar o campo novo num nó só e a edge em poucos nós, em duas chamadas baratas, para saber qual mudança resolveu |
| Seguir a paginação sempre | Analytics de template pagina; somar só a primeira página escondeu o maior emissor num diagnóstico |
| Tratar a lista de campos da documentação como aproximada | Campos listados que não retornam valor existem; o inventário marca `?` |

## Integrações

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    REPO["Repositório-agente"]
    GA["Graph API<br/>(WhatsApp e Instagram)"]
    DOC["Documentação oficial"]
    AT["Plataforma de atendimento própria<br/>(consome a Cloud API)"]
    CRM["CRM interno<br/>(envia pelo gateway da plataforma)"]
    DV["Plataforma de dados<br/>(custo de mensageria)"]

    REPO -- "inventário e operações" --> GA
    REPO -- "fonte de verdade" --> DOC
    REPO -.->|"plano de ajuste e janela"| AT
    AT --> GA
    CRM --> AT
    REPO -.->|"documentação de impacto"| DV

    class REPO destaque
    class GA,DOC,AT,CRM,DV ext
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Graph API (WhatsApp Business Management e Cloud API):** leitura livre; escrita por runbook. Endpoints usados
  incluem números, templates, apps inscritos, usuários atribuídos, analytics de preço e de template, health status e
  os endpoints de migração de moeda.
- **Instagram (Graph API e App Review):** a automação de DM começou por uma conta de menor audiência como piloto, pela
  mesma API e o mesmo app, para conter o risco de marca. O repositório guarda o estado vivo do projeto, as permissões
  pedidas, a regra da janela de resposta e o roteiro de gravação do App Review. O App Review das permissões de
  mensagens foi aprovado.
- **Sistemas consumidores:** a plataforma de atendimento própria (ver `descoflow-atendimento-omnichannel-ia` neste
  portfólio) e o CRM interno (ver `zespot-crm-e-analytics`). O agente não altera o código deles: audita o impacto de
  cada mudança na Meta, lista os ajustes necessários e coordena a janela.
- **Plataforma de dados:** quando a cobrança mudou de moeda, o agente documentou o impacto no cálculo de custo de
  mensageria da plataforma de dados (ver `dataverse-plataforma-de-dados`).

## Dados que nunca entram

- Tokens, App Secret, PIN de two-step, senhas.
- Telefone, nome ou CPF de aluno ou lead (LGPD). Testes de envio usam um celular interno, e nem esse número é escrito.
- Dumps brutos da API, que podem conter token em mensagens de erro ou dado pessoal em payloads (ignorados pelo Git).
