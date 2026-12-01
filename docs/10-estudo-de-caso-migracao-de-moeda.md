# 10 — Estudo de caso: migração R3 da moeda de cobrança, sem indisponibilidade

A operação mais arriscada conduzida pelo repositório até novembro de 2026: mudar a moeda de cobrança da conta de
WhatsApp usada pela plataforma de atendimento própria, de dólar para real. Planejada, ensaiada e executada em dois
dias, com o agente conduzindo e o Lead AI Engineer aprovando cada escrita.

## Contexto

- A Meta passou a faturar em reais clientes com endereço de cobrança no Brasil e anunciou que, a partir de julho de
  2027, deixa de entregar mensagens de contas de mensageria em outra moeda.
- No modelo de contas novo, a migração de moeda **clona** a Messaging account: nasce uma conta nova, com ID novo e IDs
  novos para todos os templates. Os números e seus IDs não mudam.
- Depois do passo final, a conta antiga para de enviar. Não há reversão documentada.

## O que estava em jogo

| Item | Situação |
|---|---|
| Números | Quase uma dezena, todos conectados, com selo oficial em parte deles |
| Templates | Mais de cem aprovados, em três categorias |
| Consumidores | Plataforma de atendimento (fala direto com a Meta), CRM (envia pelo gateway da plataforma), anúncios click-to-WhatsApp em andamento |
| Riscos da plataforma | Qualidade dos templates pode resetar (semanas de recuperação); templates criados depois da clonagem não vão; duas faturas no mês da virada |

## Auditoria do consumidor

Antes de propor a data, o agente leu o código da plataforma de atendimento e listou mais de dez riscos concretos de
uma troca de conta. Os principais:

- **Linhas da plataforma:** a sincronização de linhas espelha a lista de números da Meta. Se a conta antiga devolvesse
  lista vazia, sem adaptação todas as linhas seriam inativadas e o webhook não teria linha para rotear as mensagens
  recebidas.
- **Templates duplicados:** a sincronização casava templates só pelo ID da Meta; com IDs novos, cada template seria
  duplicado. Apagar o duplicado "antigo" apagaria o template vivo, porque a exclusão é por nome.
- **Sincronização completa de templates:** a listagem passou a percorrer todas as páginas da Graph API, como primeira
  fase do plano.
- **Envio para a conta errada:** com duas contas de mensageria visíveis ao mesmo token, a Meta exige o identificador
  da conta em cada envio; preenchê-lo cedo demais faria os envios mirarem a conta que ia parar.

## Estratégia

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    F0["F0<br/>Paginação completa<br/>de templates"] --> F1["F1<br/>Ajustes inertes no consumidor<br/>(flags desligadas)"]
    F1 --> F2["F2<br/>Ensaio em conta de teste"]
    F2 --> F3["F3<br/>Janela de migração"]
    F3 --> F4["F4<br/>Acompanhamento<br/>D+1 a D+30"]

    class F0,F1,F2 app
    class F3 destaque
    class F4 obs
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Trocar no lugar:** em vez de cadastrar uma conta nova no sistema, trocar o ID da conta existente e remapear o ID de
  cada template, preservando canais, pagamentos e histórico local.
- **Janela de migração no consumidor:** uma chave própria no Redis, desligada por padrão, que bloqueia a escrita de
  templates e contas e pula a sincronização de linhas, sem parar o atendimento. O modo de manutenção global já
  existente foi descartado: ele pararia os atendentes e colocaria em erro os webhooks de todas as contas.
- **Sincronização defensiva:** lista vazia de números não desativa linha nenhuma; só alerta.
- **Filas pausadas, não descartadas:** as onze filas de processamento são pausadas entre o passo final e o commit do
  SQL. Os webhooks continuam respondendo e enfileirando; nada é processado nem perdido nesses minutos.

## O ensaio

A mesma operação foi feita antes numa conta de teste, com risco zero para produção. Respostas medidas:

| Pergunta | Resposta |
|---|---|
| O fuso é copiado da origem? | Sim. Permitiu anexar a linha de crédito já no pedido |
| O que a conta antiga devolve depois do passo final? | Lista de números vazia. Confirmou o risco das linhas desativadas |
| Apps inscritos e usuários vêm no clone? | Sim, e veio um usuário a mais, que não estava na origem |
| Templates | Todos, com IDs novos, status e categoria mantidos |
| Tempo | Clonagem em menos de um minuto; passo final em 7 segundos, síncrono |

## O dia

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
    box rgb(245,245,244) Meta
        participant Meta as Graph API
    end
    box rgb(220,252,231) Consumidor
        participant AT as Plataforma de atendimento
    end
    Ag->>Meta: fotografia final (templates, números, usuários)
    Op->>Ag: ok
    Ag->>AT: liga a janela de migração
    Op->>Ag: ok
    Ag->>Meta: pedido de migração com linha de crédito
    Meta-->>Ag: clone pronto em 31 s
    Ag->>Meta: gate (moeda, fuso, templates, apps, usuários)
    Op->>Ag: ok para remover usuário excedente
    Ag->>AT: gera o SQL e simula (ROLLBACK)
    Op->>Ag: ok
    Ag->>AT: pausa as filas
    Op->>Ag: ok (ponto sem volta)
    Ag->>Meta: conclui a migração
    Meta-->>Ag: concluída em 6 s
    Op->>Ag: ok
    Ag->>AT: SQL real (COMMIT) e retoma as filas
    Ag->>Meta: valida números na conta nova
    Ag->>AT: monitora tráfego e desliga a janela
```

### O gate antes do ponto sem volta

Onze conferências, todas mostradas ao aprovador, incluindo: moeda e fuso da conta nova; mesmos templates por nome,
idioma, status e categoria (zero diferenças); nenhum template faltante em uso; apps inscritos; usuários idênticos aos
da origem (o excedente foi removido); atribuição dos system users à conta nova; forma de pagamento anexada; janela
ligada no consumidor; SQL pronto com um par de IDs para cada template.

### O SQL do dia

Uma única transação troca o ID da conta, o ID das linhas e o ID de cada template pelo par lido do clone antes do ponto
sem volta. As contagens esperadas ficam dentro do bloco: qualquer diferença aborta e desfaz tudo. A versão de ensaio,
com ID novo igual ao antigo, rodou em produção na véspera e terminou em ROLLBACK, provando conexão, permissão e
contagens.

## Resultado

| Medida | Valor |
|---|---|
| Janela inteira, da fotografia ao desligamento da janela | Cerca de 20 minutos |
| Filas pausadas | Cerca de 2 minutos |
| Indisponibilidade para o lead | Nenhuma |
| Diferenças de template entre origem e clone | Zero |
| Erros da Meta nos logs após a troca | Nenhum |

Na sequência, testes com um celular interno: templates utilitário e de marketing enviados por dois números diferentes,
resposta por botão, recebimento na plataforma, resposta do bot e recibos de status, tudo pela conta nova. No dia
seguinte, o analytics de preço confirmou a cobrança caindo na conta em reais.

## Comportamentos observados

- O clone trouxe de novo um usuário que não existia na origem.
- Uma mudança só de configuração no consumidor não reinicia os pods; a conferência passou a incluir o reinício do
  rollout.
- A Graph API aceita campo inventado no envio: a sonda de parâmetro novo provou só que não quebrava.
- O analytics de preço tem cerca de três horas de atraso; conferência de cobrança é coisa do dia seguinte.

## O que este caso demonstra

Uma operação classificada como irreversível, em sistema de produção, conduzida por um agente de IA com guarda-corpos:
auditoria do impacto no código consumidor, mudanças inertes primeiro, ensaio em ambiente descartável, gate com
aprovação humana, simulação em produção com ROLLBACK, asserções dentro da transação e registro minuto a minuto.
