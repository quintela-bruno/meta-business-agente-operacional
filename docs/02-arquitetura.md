# 02 — Arquitetura

O "sistema" é um repositório Git lido por um agente de IA (Claude Code). Não há servidor nem banco próprio: a
arquitetura é a organização do conhecimento, as regras que o agente segue, as ferramentas que ele pode chamar e os
pontos em que um humano precisa aprovar.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    H["Lead AI Engineer<br/>(aprova R2 e R3)"]
    A["Agente<br/>(Claude Code)"]
    R["Repositório-agente<br/>(Git privado)"]
    D["Documentação oficial da Meta"]
    G["Meta Graph API"]
    UI["WhatsApp Manager e<br/>Business Suite (interface web)"]
    S["Sistemas consumidores<br/>(atendimento, CRM)"]
    T["Times de negócio<br/>(atendimento, CRM, marketing)"]

    H -- "pedido em linguagem natural" --> A
    A -- "lê regras, inventário, runbooks" --> R
    A -- "registra operação e memória" --> R
    A -- "consulta e cita URL + data" --> D
    A -- "GET livre / POST e DELETE com flag" --> G
    A -- "bloco de risco + pedido de ok" --> H
    H -- "passos que não têm API" --> UI
    A -.->|"auditoria de impacto e janela"| S
    H -.->|"aviso de janela"| T

    class H,T canal
    class A destaque
    class R dados
    class D,G,UI,S ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph REGRAS["Regras do agente   "]
        CM["Instruções do repositório<br/>(regras de ouro, gatilhos, convenções)"]
        CMD["Comandos<br/>(inventário, runbook, doc oficial, registrar operação)"]
    end

    subgraph CONHEC["Conhecimento versionado   "]
        DOC["Resumos da doc oficial<br/>(9 temas + índice de URLs com data)"]
        GLO["Glossário e consultas prontas"]
        INV["Inventário<br/>(portfolio, contas, números, apps, system users, templates, Instagram)"]
        RB["Runbooks<br/>(bloco de risco + passos + rollback)"]
        OP["Log de operações<br/>(append-only, um arquivo por operação)"]
        MEM["Memória<br/>(decisões, lições, pendências, planos)"]
    end

    subgraph FERR["Ferramentas   "]
        GH["Helper da Graph API<br/>(versão fixada, paginação, máscara de token, trava de escrita)"]
        VI["Varredura de inventário<br/>(somente leitura, alertas)"]
        KIT["Kit de migração<br/>(fotografia, gerador de SQL, executor transacional, wrapper no pod)"]
    end

    CMD --> CM
    CM --> RB
    CM --> INV
    RB --> GH
    VI --> GH
    KIT --> GH
    DOC --> RB
    OP --> MEM
    MEM --> RB
    VI --> INV

    class CM,CMD ia
    class DOC,GLO,INV,RB,OP,MEM dados
    class GH,VI,KIT app
    style REGRAS fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style CONHEC fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style FERR fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
```

### As camadas do conhecimento

Cada camada responde a uma pergunta diferente, e o agente sabe onde cada tipo de informação mora:

| Camada | Pergunta que responde | Regra de escrita |
|---|---|---|
| Documentação oficial resumida | "O que a Meta afirma?" | Toda afirmação com URL oficial e data de consulta. Índice com cerca de 50 páginas |
| Inventário | "Qual é o estado agora?" | Toda linha com "Atualizado em". Campo desconhecido fica `?`. Ativo removido vai para histórico, nunca é apagado |
| Runbooks | "Como se faz, com segurança?" | Bloco de risco antes dos passos; validação por leitura entre passos; tabela de rollback |
| Operações | "O que foi feito, quando e por quem?" | Append-only; correção posterior entra como seção "Descoberto depois" |
| Memória | "Por que é assim?" | Decisões (contexto, alternativas, escolha, consequência), lições aprendidas, pendências priorizadas |
| Ferramentas | "Como coletar sem risco?" | Leitura por padrão; escrita só com parâmetro explícito |

A separação é deliberada: estado muda sozinho (status, tier, quality rating), histórico não muda nunca, e
conhecimento só é corrigido com rastro. Uma lição que a documentação oficial depois contradiz não é apagada: é riscada
com a data e o link, porque saber que se acreditou em algo errado também é informação.

## Fluxo padrão de um pedido

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
    P["Pedido"] --> L["① Localizar o ativo no inventário<br/>(pelo ID, nunca pelo nome)"]
    L --> F["② Reconferir a documentação oficial"]
    F --> RB{"③ Existe runbook?"}
    RB -- "sim" --> RK["④ Montar bloco de risco R0–R3"]
    RB -- "não" --> NR["Criar runbook a partir do template"] --> RK
    RK --> G{"⑤ Cai nos gatilhos<br/>de confirmação?"}
    G -- "não (leitura, R0)" --> E["⑥ Executar"]
    G -- "sim" --> OK["Pedir ok explícito<br/>e encerrar a resposta"]
    OK -- "ok recebido" --> E
    E --> V["Validar por GET entre passos"]
    V --> REG["⑦ Registrar em operações"]
    REG --> MEM["⑧ Atualizar inventário e memória"]

    class P,OK canal
    class L,REG,MEM dados
    class F ext
    class RB,NR,E,V app
    class RK destaque
    class G seg
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Os passos 7 e 8 fazem parte da tarefa: o valor do repositório está no acúmulo. Para operações R2 e R3 o agente nunca
encadeia a execução na mesma resposta em que pediu a confirmação.

## Sequência: operação de risco conduzida pelo agente

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant Op as Lead AI Engineer
    end
    box rgb(243,232,255) Agente
        participant Ag as Agente
    end
    box rgb(254,243,199) Conhecimento versionado
        participant Repo as Repositório
    end
    box rgb(245,245,244) Meta
        participant Doc as Doc oficial
        participant API as Graph API
    end
    Op->>Ag: pede a operação
    Ag->>Repo: lê inventário e runbook
    Ag->>Doc: reconfere a página oficial
    Ag->>API: GET do estado atual (fotografia)
    Ag->>Op: bloco de risco, janela e rollback
    Note over Ag,Op: a resposta termina aqui
    Op->>Ag: ok literal
    Ag->>API: passo 1 (POST com flag)
    Ag->>API: GET de validação
    Ag->>API: passo seguinte, um por vez
    Ag->>Repo: registro com autorização e tempos medidos
    Ag->>Repo: inventário, lições e runbook corrigido
```

## Sequência: coleta de inventário

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(243,232,255) Agente e ferramentas
        participant Ag as Agente
        participant VI as Varredura
    end
    box rgb(245,245,244) Meta
        participant API as Graph API
    end
    box rgb(254,243,199) Conhecimento versionado
        participant Repo as Repositório
    end
    Ag->>API: valida o token (tipo, expiração, escopos)
    Ag->>VI: varre o portfolio
    VI->>API: contas (campos escalares, em lotes pequenos)
    VI->>API: números por conta
    VI->>API: apps inscritos (uma chamada por conta)
    VI->>API: templates por conta
    VI-->>Ag: tabela + alertas
    Ag->>Repo: atualiza inventário com a data
    Ag->>Repo: alertas viram pendências priorizadas
```

## A escala de risco

| Nível | Rótulo | Exemplos |
|---|---|---|
| R0 | Reversível | Ler dados, renomear a conta, adicionar usuário |
| R1 | Reversível com esforço | Trocar display name (novo review), registrar número, criar system user |
| R2 | Downtime ou degradação temporária | Migrar número entre contas, alterar PIN de two-step, desinscrever webhook |
| R3 | Irreversível | Excluir número, mudar a moeda de cobrança da conta, trocar o nome de número com selo oficial |

O bloco de risco tem sempre os mesmos campos: nível, downtime, o que se perde, reversão (ou "não há reversão"), ponto
sem volta, se precisa de confirmação, e a fonte oficial com data.

## Guarda-corpos do agente

A Meta não oferece escopo somente-leitura para gestão de WhatsApp: qualquer token de gestão também escreve. A contenção
é feita em camadas:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    T["Token de system user<br/>(papel Employee, só os ativos necessários,<br/>sem escopo de envio quando só consulta)"]
    S["Helper da Graph API<br/>(POST e DELETE recusados sem flag)"]
    R["Regras do repositório<br/>(gatilhos que exigem ok explícito)"]
    H["Aprovação humana<br/>(na hora, por operação)"]
    T --> S --> R --> H

    class T seg
    class S app
    class R ia
    class H canal
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

1. **Raio de alcance do token:** system user com papel Employee, atribuído só às contas que o agente precisa ver.
   Tirar o escopo de mensageria é a única redução real de poder disponível.
2. **Ferramenta:** o helper recusa `POST` e `DELETE` sem um parâmetro de confirmação e imprime um aviso de risco antes
   de enviar.
3. **Processo:** a lista de gatilhos (qualquer `DELETE`, exclusão, deregister, migração, PIN, display name, permissão
   de parceiro, ou qualquer coisa que derrube um número ativo, mesmo por um minuto) obriga a parar e pedir o ok.
4. **Pessoa:** a aprovação vem do Lead AI Engineer, por operação, e fica registrada literalmente no log.

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph EST["Estação do operador   "]
        CC["Claude Code"]
        PS["PowerShell<br/>(helpers da Graph API)"]
        BA["Bash + kubectl<br/>(wrapper das operações coordenadas)"]
        ENV["Arquivo local de segredos<br/>(fora do Git)"]
        GIT["Clone do repositório"]
    end

    subgraph REM["Remoto   "]
        GHR["Repositório privado da empresa<br/>(histórico = trilha de auditoria)"]
    end

    subgraph META["Nuvem da Meta   "]
        GAPI["Graph API<br/>(versão fixada)"]
        WM["WhatsApp Manager / Business Suite"]
    end

    subgraph CONS["Plataforma de atendimento (Kubernetes)   "]
        POD["Pod da API<br/>(Node.js)"]
        RED["Redis<br/>(chave da janela de migração, filas)"]
        PG["PostgreSQL<br/>(contas, linhas, templates)"]
    end

    CC --> PS --> GAPI
    PS --> ENV
    CC --> GIT --> GHR
    CC --> BA
    BA -- "exec via VPN, simulação por padrão" --> POD
    POD --> RED
    POD --> PG

    class CC destaque
    class PS,BA app
    class ENV seg
    class GIT,RED,PG dados
    class GHR,GAPI,WM ext
    class POD infra
    style EST fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style REM fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style META fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style CONS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- O agente roda na estação do operador. Os helpers leem o token do ambiente ou do arquivo local ignorado pelo Git.
- A versão da Graph API é fixada em todas as chamadas; trocar de versão é decisão registrada, com changelog lido.
- Nas operações coordenadas com a plataforma de atendimento, as ferramentas rodam dentro do pod da API, acessado por
  VPN e `kubectl exec`. O SQL vai codificado em variável de ambiente (nada é gravado no contêiner) e o executor confere
  que o banco alvo é o esperado sem imprimir a URL. Sem o parâmetro de confirmação, tudo termina em simulação.
- Acesso à web: para efeito de fonte, só domínios oficiais da Meta. Blog, fórum e conteúdo de parceiro servem só como
  pista para achar a página oficial.

## Decisões estruturais

| Decisão | Alternativa descartada | Motivo |
|---|---|---|
| Repositório Git lido por agente | Wiki ou documento compartilhado | Versionamento dá auditoria; o agente aplica as regras de risco sozinho a cada pedido |
| Documentação oficial como única fonte | Conteúdo de terceiros | Conteúdo de terceiro desatualiza em silêncio, e agir com base nele em produção custa número |
| Log append-only no próprio Git | Planilha de mudanças | O histórico do Git é imutável e liga o registro ao texto exato do runbook usado |
| Ativo identificado por ID | Pelo nome | Há contas com nomes repetidos no portfolio; em R3, errar a conta é perder o número errado |
| Ferramentas com simulação como padrão | Confirmação só por prompt | A trava fica no código: um esquecimento do agente não vira escrita |
