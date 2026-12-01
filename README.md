<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%203-Automation%20and%20infrastructure-16A34A?style=flat-square" alt="Track 3: Automation and infrastructure">
<img src="https://img.shields.io/badge/project-13%20of%2018-64748B?style=flat-square" alt="Project 13 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 📱 Agente da Meta

### AI agent that operates the company's WhatsApp and Instagram on the official Meta APIs

🇧🇷 IA que opera o WhatsApp e o Instagram da empresa com regras de segurança

<p>
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Claude Code" title="Claude Code">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/meta" height="40" alt="Meta Graph API" title="Meta Graph API">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/whatsapp" height="40" alt="WhatsApp Business" title="WhatsApp Business">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/instagram" height="40" alt="Instagram" title="Instagram">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/powershell/powershell-original.svg" height="40" alt="PowerShell" title="PowerShell">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" height="40" alt="Node.js" title="Node.js">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/git/git-original.svg" height="40" alt="Git" title="Git">
</p>

<img src="https://img.shields.io/badge/status-in%20use-16A34A?style=for-the-badge" alt="status: in use">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

An AI agent (Claude Code) that operates and protects the company's official Meta ecosystem — WhatsApp Business
accounts, phone numbers, message templates and Instagram — under a written operating model: risk levels, versioned
runbooks, explicit human approval and an append-only audit log. It is the operations layer behind DescoFlow, the
company's customer-service hub, and runs only on Meta's official APIs. Built at Descomplica, the edtech where I work as
Lead AI Engineer.

🇧🇷 Um agente de IA (Claude Code) que opera e protege o ecossistema oficial da Meta da empresa (contas do WhatsApp
Business, números, templates de mensagem e Instagram) sob um modelo de operação escrito: níveis de risco, runbooks
versionados, aprovação humana explícita e log de auditoria append-only. É a camada de operação por trás do DescoFlow,
o hub de atendimento da empresa, e roda só sobre as APIs oficiais da Meta. Projeto construído na Descomplica, edtech
onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

The company talks to students and leads through more than a dozen WhatsApp Business accounts, dozens of phone numbers
and more than a hundred message templates. Several operations on Meta's platform are irreversible — a wrong call can
delete a number for good or take a live customer-service line down — and the know-how lived in people's heads, with no
record of what was changed, when, or why.

🇧🇷 A empresa fala com alunos e leads por mais de uma dúzia de contas do WhatsApp Business, dezenas de números e mais
de cem templates de mensagem. Várias operações na plataforma da Meta são irreversíveis (uma chamada errada pode apagar
um número para sempre ou derrubar uma linha de atendimento ativa), e o conhecimento estava na cabeça das pessoas, sem
registro do que mudou, quando e por quê.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["🙋 Team<br/>request"] --> n2["🤖 AI agent<br/>checks official<br/>Meta docs"]
    n2 --> n3["⚠️ Risk level<br/>R0–R3"]
    n3 --> n4["✅ Human<br/>approval"]
    n4 --> n5["🛠️ Graph API<br/>steps"]
    n5 --> n6["📝 Audit log<br/>and lessons"]
    n6 -.->|"reused"| n2

    class n1,n4 canal
    class n2 destaque
    class n3 seg
    class n5 app
    class n6 dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

The agent treats Meta's official documentation as its only source of truth. Every change is classified on a four-level
risk scale, from "instantly reversible" (R0) to "point of no return" (R3); risky writes only run after a literal human
approval given in a separate message, and write protection is enforced in code, not just in the prompt. Every operation
becomes a permanent, versioned record, and what is learned feeds the next runbook.

🇧🇷 O agente usa a documentação oficial da Meta como única fonte de verdade. Toda mudança é classificada numa escala
de risco de quatro níveis, do "desfaz na hora" (R0) ao "ponto sem volta" (R3); escritas arriscadas só rodam depois de
uma aprovação humana literal, dada numa mensagem separada, e a trava de escrita é imposta no código, não só no prompt.
Cada operação vira um registro permanente e versionado, e o que se aprende alimenta o próximo runbook.

### Results · Resultados

- First complete map of the company's Meta ecosystem, built in a single day: more than a dozen WhatsApp Business accounts, dozens of numbers and more than ten apps.<br>🇧🇷 Primeiro mapa completo do ecossistema da Meta da empresa, feito em um dia: mais de uma dúzia de contas do WhatsApp Business, dezenas de números e mais de dez apps.
- Close to twenty production operations logged in three months, each with approval, timestamps and outcome.<br>🇧🇷 Quase duas dezenas de operações em produção registradas em três meses, cada uma com aprovação, horários e resultado.
- Around 50 field lessons documented, many on platform behaviors Meta does not publish.<br>🇧🇷 Cerca de 50 lições de campo documentadas, muitas sobre comportamentos da plataforma que a Meta não publica.
- An irreversible (R3) billing-currency migration on a production account completed in about 20 minutes, with zero downtime for students and leads and zero template mismatches.<br>🇧🇷 Uma migração de moeda irreversível (R3) numa conta de produção, concluída em cerca de 20 minutos, sem indisponibilidade para alunos e leads e sem nenhuma divergência de template.
- Meta App Review approved for the company's Instagram, enabling automated direct-message handling.<br>🇧🇷 App Review da Meta aprovado para o Instagram da empresa, liberando a automação de mensagens diretas.
- 100% official Meta APIs (Graph API, WhatsApp Cloud API, Instagram API): no unofficial integration anywhere.<br>🇧🇷 100% APIs oficiais da Meta (Graph API, WhatsApp Cloud API, Instagram API): nenhuma integração não oficial.

### My role · Meu papel

Individual project. I designed the operating model (risk levels R0–R3, confirmation triggers, five knowledge layers,
append-only audit log), wrote the rules and guardrails the agent follows, built the PowerShell tooling with
write locks and the migration kit, and led every production operation with the agent — including the consumer-code
audit of DescoFlow and the zero-downtime R3 migration. The agent drafts records and runbooks under my review; every
risky approval is mine.

🇧🇷 Projeto individual. Desenhei o modelo de operação (níveis de risco R0–R3, gatilhos de confirmação, cinco camadas
de conhecimento, log de auditoria append-only), escrevi as regras e os guarda-corpos que o agente segue, construí as
ferramentas em PowerShell com trava de escrita e o kit de migração, e conduzi todas as operações em produção com o
agente, inclusive a auditoria do código consumidor no DescoFlow e a migração R3 sem indisponibilidade. O agente redige
registros e runbooks sob a minha revisão; toda aprovação de risco é minha.

> [!NOTE]
> In June 2026 I was an invited speaker at Meta Conversations 2026, Meta's official business event, in São Paulo,
> presenting a case on AI agents in customer service.
> 🇧🇷 Em junho de 2026 fui palestrante convidado na Meta Conversations 2026, evento oficial da Meta para empresas, em
> São Paulo, apresentando um case de agentes de IA no atendimento.

### Skills · Habilidades demonstradas

- Agentic AI for operations (guardrailed AI agents, human-in-the-loop)<br>🇧🇷 IA agêntica aplicada à operação (agentes de IA com guarda-corpos e humano no circuito)
- Meta Business Platform: Graph API, WhatsApp Cloud API, Instagram API, App Review<br>🇧🇷 Plataforma de negócios da Meta: Graph API, WhatsApp Cloud API, Instagram API, App Review
- Change management for critical systems (risk levels, rollback plans, go/no-go gates)<br>🇧🇷 Gestão de mudanças em sistemas críticos (níveis de risco, planos de reversão, gates de go/no-go)
- Zero-downtime production migrations (feature flags, dry runs, transactional SQL)<br>🇧🇷 Migrações em produção sem indisponibilidade (feature flags, simulação, SQL transacional)
- Security and least privilege (scoped system users, secret handling)<br>🇧🇷 Segurança e menor privilégio (system users com escopo mínimo, gestão de segredos)
- Data protection (LGPD) and auditability<br>🇧🇷 Proteção de dados (LGPD) e auditabilidade
- Runbooks, technical documentation and operational governance<br>🇧🇷 Runbooks, documentação técnica e governança operacional
- Process automation with PowerShell, Bash and Kubernetes tooling<br>🇧🇷 Automação de processos com PowerShell, Bash e ferramentas de Kubernetes

### Status · Status

**In use** for the company's WhatsApp and Instagram operations. Created in August 2026; snapshot from November 2026.

🇧🇷 **Em uso** na operação do WhatsApp e do Instagram da empresa. Criado em agosto de 2026; retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Agent repository operated by Claude Code on top of Meta's Graph API (WhatsApp Business Management, Cloud API and
Instagram), with no application of its own: the "runtime" is versioned rules, five knowledge layers (official docs
summarized with URL and date, live inventory, runbooks, append-only operations log, and a memory of decisions, lessons
and open items) and PowerShell helpers with a write lock in code. Every proposal carries an R0–R3 risk block before the
steps; explicit triggers (any `DELETE`, deregister, migration, PIN, display name, partner permission, or anything that
could take an active number down) require a human approval in a separate reply. For operations that affect consumer
systems, the agent audits the consumer's code, coordinates inert changes behind flags and runs transactional tools
inside the Kubernetes pod of the customer-service platform (DescoFlow), dry-run by default.

🇧🇷 Repositório-agente operado por Claude Code sobre a Graph API da Meta (WhatsApp Business Management, Cloud API e
Instagram), sem aplicação própria: o "runtime" são regras versionadas, cinco camadas de conhecimento (doc oficial
resumida com URL e data, inventário vivo, runbooks, log de operações append-only e memória de decisões, lições e
pendências) e helpers PowerShell com trava de escrita no código. Toda proposta traz bloco de risco R0–R3 antes dos
passos; gatilhos explícitos (qualquer `DELETE`, deregister, migração, PIN, display name, permissão de parceiro, ou
qualquer coisa que derrube um número ativo) exigem ok humano numa resposta separada. Nas operações que afetam sistemas
consumidores, o agente audita o código do consumidor, coordena mudanças inertes atrás de flags e roda ferramentas
transacionais dentro do pod Kubernetes da plataforma de atendimento (DescoFlow), com simulação por padrão.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["👤 Operators   "]
        COORD["Lead AI Engineer<br/>(request, approval)"]
        TEAMS["CS, CRM, marketing<br/>(window notice)"]
    end

    subgraph AGT["🤖 AI agent   "]
        CC["Claude Code"]
        RULES["Rules and triggers<br/>(R0–R3, explicit approval)"]
        CMDS["Commands<br/>(inventory, runbook, docs, log)"]
    end

    subgraph KB["📚 Versioned knowledge (Git)   "]
        DOC["Official docs digest<br/>(URL + date)"]
        INV["Live inventory"]
        RB["Runbooks"]
        LOG["Operations log<br/>(append-only)"]
        MEM["Memory<br/>(decisions, lessons)"]
    end

    subgraph TOOLS["🛠️ Tooling   "]
        HLP["Graph API helper<br/>(write lock, token mask)"]
        SCAN["Inventory scan<br/>(alerts)"]
        KIT["Migration kit<br/>(snapshot, SQL generator, executor)"]
    end

    subgraph SECU["🔐 Security   "]
        TOK["Employee system user<br/>(minimal assets and scopes)"]
        SEC["Local secrets<br/>outside Git"]
    end

    subgraph CONS["☸️ DescoFlow on Kubernetes   "]
        AT["Customer-service platform<br/>(API, Redis, PostgreSQL, queues)"]
    end

    subgraph META["🌐 Meta official platform   "]
        GAPI["Graph API<br/>(pinned version)"]
        WM["WhatsApp Manager,<br/>Business Suite"]
        ODOC["Official documentation"]
    end

    USR -->|"request · approval"| AGT
    AGT -->|"read · append"| KB
    AGT -->|"invokes"| TOOLS
    TOOLS -->|"scoped token"| SECU
    SECU -->|"official API calls"| META
    TOOLS -->|"kubectl exec, dry-run"| CONS
    CONS -->|"Cloud API"| META
    KB -.->|"sole source"| META

    class COORD,TEAMS canal
    class CC destaque
    class RULES,CMDS ia
    class DOC,INV,RB,LOG,MEM dados
    class HLP,SCAN,KIT app
    class TOK,SEC seg
    class AT app
    class GAPI,WM,ODOC ext
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style AGT fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style KB fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style TOOLS fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style SECU fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style CONS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style META fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

Every Meta operation follows the same path: risk is declared before the steps, a risky write only goes out after a
human approval in a separate reply, and each step is validated by a read and recorded in Git.

🇧🇷 Toda operação na Meta segue o mesmo caminho: o risco é declarado antes dos passos, a escrita arriscada só sai
depois de um ok humano numa resposta separada, e cada passo é validado por leitura e registrado no Git.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    p1["Natural-language<br/>request"] --> p2["Asset resolved<br/>by ID in inventory"]
    p2 --> p3["Official docs rechecked<br/>(URL + date)"]
    p3 --> p4["R0–R3 risk block<br/>(downtime, loss, rollback,<br/>point of no return)"]
    p4 --> p5{"Hits a confirmation<br/>trigger?"}
    p5 -->|"no (read, R0)"| p7
    p5 -->|"yes (R2, R3, DELETE, PIN...)"| p6["Literal human approval<br/>in a separate reply"]
    p6 --> p7["Step executed<br/>(POST with explicit flag)"]
    p7 --> p8["Validation by GET"]
    p8 -->|"next step"| p7
    p8 --> p9["Append-only record<br/>(approval, measured timings)"]
    p9 --> p10["Inventory, lessons<br/>and runbook updated"]

    class p1,p6 canal
    class p2,p9,p10 dados
    class p3 ext
    class p4 destaque
    class p5 seg
    class p7,p8 app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Agent<br>🇧🇷 Agente | Claude Code, custom commands, repository instructions | Apply the risk and logging rules to every request<br>🇧🇷 Aplicar as regras de risco e registro a cada pedido |
| Target platform<br>🇧🇷 Plataforma alvo | Meta Graph API: WhatsApp Business Management, Cloud API, Instagram; WhatsApp Manager and Business Suite | Inventory, operations and steps with no API<br>🇧🇷 Inventário, operações e passos sem API |
| Tooling<br>🇧🇷 Ferramentas | PowerShell 5.1 | Generic Graph API helper, inventory scan, state snapshot, SQL generator<br>🇧🇷 Helper genérico da Graph API, varredura de inventário, fotografia de estado, gerador de SQL |
| Consumer operations<br>🇧🇷 Operação em consumidor | Bash, `kubectl`, Node.js | Transactional SQL executor, window and queue control inside the pod<br>🇧🇷 Executor transacional de SQL e controle de janela e filas dentro do pod |
| Consumer (tool target)<br>🇧🇷 Consumidor (alvo das ferramentas) | PostgreSQL, Redis, BullMQ, Kubernetes | Account swap in a transaction, migration-window key, queue pause<br>🇧🇷 Troca de conta em transação, chave de janela de migração, pausa de filas |
| Knowledge<br>🇧🇷 Conhecimento | Markdown, Git | Versioned knowledge base; history as audit trail<br>🇧🇷 Base versionada; histórico como trilha de auditoria |
| Sources<br>🇧🇷 Fontes | Meta official domains | The only accepted source for claims about the platform<br>🇧🇷 Única fonte aceita para afirmações sobre a plataforma |

### Engineering highlights · Destaques de engenharia

- **Official docs as the single source, with URL and date** → Meta changes URLs and limits often and third-party content silently goes stale → about 80 official pages cited, and gaps declared as risk instead of assumption.<br>🇧🇷 **Doc oficial como única fonte, com URL e data** → a Meta muda URLs e limites com frequência e conteúdo de terceiro desatualiza em silêncio → cerca de 80 páginas oficiais citadas, e lacunas declaradas como risco em vez de suposição.
- **R0–R3 risk block before the steps, approval in a separate reply** → some operations cannot be restored → no R2/R3 write was ever chained into the same reply as its proposal.<br>🇧🇷 **Bloco de risco R0–R3 antes dos passos, ok numa resposta separada** → algumas operações não têm restauração → nenhuma escrita R2/R3 foi encadeada na mesma resposta da proposta.
- **Write lock in code, not only in the prompt** → Meta offers no read-only scope for WhatsApp management → `POST`/`DELETE` refused without an explicit parameter; token masked in every output.<br>🇧🇷 **Trava de escrita no código, não só no prompt** → a Meta não oferece escopo somente-leitura para gestão de WhatsApp → `POST`/`DELETE` recusados sem parâmetro explícito; token mascarado em qualquer saída.
- **Agent token as an Employee system user with minimal assets** → an Admin system user sees every account in the portfolio → blast radius limited to the assigned accounts.<br>🇧🇷 **Token do agente com papel Employee e ativos mínimos** → system user Admin enxerga todas as contas do portfolio → raio de erro limitado às contas atribuídas.
- **Assets always addressed by ID** → several accounts share names → no operation depends on a name.<br>🇧🇷 **Ativo sempre por ID** → há contas com nomes repetidos → nenhuma operação depende de nome.
- **Append-only log in Git, with measured timings** → Meta does not publish review, duplication or propagation times → our own measurements became the basis for committing windows to other teams.<br>🇧🇷 **Log append-only no Git, com tempos medidos** → a Meta não publica prazos de review, duplicação e propagação → as medições próprias viraram a base para prometer janelas a outros times.
- **Consumer audit before touching Meta** → an account swap changes the IDs the customer-service platform relies on → more than ten risks found in the code and addressed before the date.<br>🇧🇷 **Auditoria do consumidor antes de mexer na Meta** → uma troca de conta muda os IDs de que a plataforma de atendimento depende → mais de dez riscos levantados no código e endereçados antes da data.
- **Inert changes behind flags, rehearsal on a throwaway account, gate and dry-run with ROLLBACK** → the final step has no undo → R3 migration in production with no downtime for leads.<br>🇧🇷 **Mudanças inertes atrás de flags, ensaio em conta descartável, gate e simulação com ROLLBACK** → o passo final não tem reversão → migração R3 em produção sem indisponibilidade para o lead.
- **Count assertions inside the SQL transaction** → a partial remap would be worse than none → any mismatch aborts and Postgres rolls everything back.<br>🇧🇷 **Asserções de contagem dentro da transação SQL** → um remapeamento parcial seria pior que nenhum → qualquer divergência aborta e o Postgres desfaz tudo.
- **Graph API edges in their own calls** → one edge returning HTTP 500 brought the whole query down with a generic error → stable collection across all accounts.<br>🇧🇷 **Edges da Graph API em chamadas próprias** → uma edge com erro 500 derrubava a consulta inteira com erro genérico → coleta estável de todas as contas.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Mapped ecosystem<br>🇧🇷 Ecossistema mapeado | More than a dozen accounts, dozens of numbers, more than ten apps<br>🇧🇷 Mais de uma dúzia de contas, dezenas de números, mais de uma dezena de apps |
| Knowledge base<br>🇧🇷 Base de conhecimento | 9 thematic digests, about 80 official pages cited, about 50 lessons, 7 recorded decisions<br>🇧🇷 9 resumos temáticos, cerca de 80 páginas oficiais citadas, cerca de 50 lições, 7 decisões registradas |
| Procedures<br>🇧🇷 Procedimentos | A dozen runbooks, from R0 to R3<br>🇧🇷 Uma dúzia de runbooks, do R0 ao R3 |
| Logged operations<br>🇧🇷 Operações registradas | Close to twenty between August and November 2026<br>🇧🇷 Quase duas dezenas entre agosto e novembro de 2026 |
| Currency migration<br>🇧🇷 Migração de moeda | Account cloned in 31 s with more than a hundred templates; final step in 6 s; queues paused for about 2 min; total window of about 20 min<br>🇧🇷 Clonagem em 31 s com mais de cem templates; passo final em 6 s; filas pausadas por cerca de 2 min; janela total de cerca de 20 min |

### Challenges solved · Desafios resolvidos

- **Verified badge behavior on a number rename.** Problem: the docs did not say whether renaming a number with the verified badge removes the badge. Solution: follow the rename stage by stage with a control number on the same account. Result: proven that the badge drops at re-registration, not at submission; the runbook now treats the case as R3.<br>🇧🇷 **Comportamento do selo oficial na troca de nome.** Problema: a documentação não dizia se trocar o nome de um número com selo derruba o selo. Solução: acompanhar a troca etapa por etapa com um número de controle na mesma conta. Resultado: ficou provado que o selo cai no re-registro, não na submissão; o runbook passou a tratar o caso como R3.
- **Stable collection across every account.** Problem: batch queries returned "unknown error". Solution: isolate field and edge in cheap calls. Result: one specific edge returned HTTP 500 on some accounts; batches now carry scalar fields only.<br>🇧🇷 **Coleta estável em todas as contas.** Problema: consultas em lote devolviam "unknown error". Solução: isolar campo e edge em chamadas baratas. Resultado: uma edge específica dava erro 500 em algumas contas; virou regra montar lotes só com campos escalares.
- **Irreversible currency migration in production.** Problem: the new account is born with new IDs and the customer-service platform would deactivate every line. Solution: consumer audit, migration window in Redis, rehearsal, an eleven-check gate and transactional SQL with counts. Result: zero downtime and zero template mismatches (see the [case study](docs/10-estudo-de-caso-migracao-de-moeda.md)).<br>🇧🇷 **Migração de moeda irreversível em produção.** Problema: a conta nova nasce com IDs novos e a plataforma de atendimento desativaria todas as linhas. Solução: auditoria do consumidor, janela de migração no Redis, ensaio, gate de onze conferências e SQL transacional com contagens. Resultado: zero indisponibilidade e zero diferenças de template (ver o [estudo de caso](docs/10-estudo-de-caso-migracao-de-moeda.md)).
- **Diagnosing a number's quality rating.** Problem: a number fell from green to yellow after a campaign. Solution: read the health status, which carries the cause in text, and follow the template analytics pagination. Result: root cause identified (user blocks after a send from a number with no history) and a rule to split campaigns.<br>🇧🇷 **Diagnóstico da qualidade de um número.** Problema: um número caiu de verde para amarelo após uma campanha. Solução: ler o health status, que traz a causa em texto, e seguir a paginação do analytics de template. Resultado: causa identificada (bloqueios de usuários após disparo em número sem histórico) e regra de repartir campanhas.

## Full documentation · Documentação completa

| File · Arquivo | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, in/out of scope, functional and non-functional requirements<br>🇧🇷 Contexto, problema, objetivos, escopo dentro e fora, requisitos funcionais e não funcionais |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, components, standard flow, sequences (risky operation and inventory), R0–R3 scale, guardrails, deployment<br>🇧🇷 Contexto, componentes, fluxo padrão, sequências (operação de risco e inventário), escala R0–R3, guarda-corpos, implantação |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Agent commands, runbook catalog with risk levels, scripts, scan alerts, knowledge base<br>🇧🇷 Comandos do agente, catálogo de runbooks com risco, scripts, alertas da varredura, base de conhecimento |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Meta object model, inventory fields, Graph API usage patterns, consumer integrations<br>🇧🇷 Modelo de objetos da Meta, campos do inventário, padrões de uso da Graph API, integrações com consumidores |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Threats and controls, secret management, least-privilege token, LGPD, audit trail<br>🇧🇷 Ameaças e controles, gestão de segredos, menor privilégio do token, LGPD, trilha de auditoria |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Operations log, measured timings, tracked signals, doc gaps treated as risk, routine<br>🇧🇷 Log de operações, tempos medidos, sinais acompanhados, lacunas da doc tratadas como risco, rotina |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Evidence discipline, verification before the point of no return, safe-by-default tooling, engineering lessons<br>🇧🇷 Disciplina de evidência, verificação antes do ponto sem volta, ferramentas seguras por padrão, lições de engenharia |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Summarized ADRs, platform behaviors confirmed in production, next steps<br>🇧🇷 ADRs resumidos, comportamentos da plataforma confirmados em produção, próximos passos |
| [10 — Case study: currency migration · Estudo de caso: migração de moeda](docs/10-estudo-de-caso-migracao-de-moeda.md) | End-to-end R3 operation: consumer audit, strategy, rehearsal, gate, day-of sequence, outcome<br>🇧🇷 Operação R3 de ponta a ponta: auditoria do consumidor, estratégia, ensaio, gate, sequência do dia, resultado |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/n8n-blog-postagem-automatica">⬅️ ✍️ <b>Blog automático</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/agentes-marketing-social"><b>HQ Agents</b> 📣 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | 📍 **📱 Agente da Meta** | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
