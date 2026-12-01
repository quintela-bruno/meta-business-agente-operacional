# 03 — Funcionalidades

## Comandos do agente

O operador fala em linguagem natural ("esse número pode ser movido sem derrubar o atendimento?"), e o agente aplica o
fluxo padrão. Quatro comandos encapsulam as tarefas recorrentes:

| Comando | O que faz | Escreve na Meta? |
|---|---|---|
| Inventário | Valida o token (tipo, expiração, escopos), varre o portfolio, atualiza os arquivos de inventário com a data e lista os alertas por prioridade | Não |
| Runbook | Conduz uma operação: acha ou cria o runbook, reconfere a documentação, confirma o ativo pelo ID, apresenta o bloco de risco, para nos gatilhos, executa um passo por vez e registra | Só com ok explícito |
| Doc Meta | Responde uma dúvida usando só os domínios oficiais da Meta, cita URL e data, e persiste o aprendizado (índice, arquivo temático, glossário, runbook afetado). Se a documentação não responde, escreve "não documentado pela Meta" e registra a lacuna | Não |
| Registrar operação | Registra uma operação já feita, inclusive na interface da Meta. Exige ativo por ID, risco, motivo, autorização literal em R2/R3, resultado e tempos medidos. Se falta informação essencial, pergunta em vez de chutar | Não |

## Catálogo de runbooks

Uma dúzia de procedimentos, todos com o mesmo esqueleto: risco, quando usar, quando **não** usar (alternativas mais
seguras), pré-requisitos, passos com validação, validação final, rollback por passo, erros conhecidos e o que registrar
depois.

| Runbook | Risco | O que o torna delicado |
|---|---|---|
| Adicionar número a uma conta | R1 | Consome slot de número; o chip não pode estar ativo no app do WhatsApp |
| Registrar número na Cloud API | R1 | Define o PIN; o mesmo endpoint também serve para aplicar um nome aprovado, sem distinguir na resposta |
| Alterar display name | R1, R3 com selo oficial | Novo review sem prazo publicado; nome aprovado precisa ser aplicado em até 14 dias; em número com selo, o selo cai na aplicação |
| Migrar número entre contas | R2 | Exige two-step desligado; templates indisponíveis durante a duplicação; só o fluxo de Embedded Signup migra |
| Two-step verification | R2 | Não há endpoint para desativar; perder o PIN trava registro e exclusão |
| Criar system user e token | R1 | Revogar um token em uso derruba integrações; não existe escopo somente-leitura |
| Configurar webhooks | R1 | A inscrição é por conta; desinscrever perde mensagens sem reenvio |
| Compartilhar conta com parceiro | R1 | No máximo dois parceiros por conta; o parceiro ganha poder sobre ela |
| Migrar a moeda de cobrança para BRL | R3 no passo final | Gera conta nova com IDs novos; sem reversão documentada |
| Excluir número | R3 | Irreversível; começa com uma tabela "você quer outra coisa?" que desvia quase todos os casos para operações reversíveis |
| Gravar screencasts do App Review | R0 | Roteiro cena a cena para demonstrar cada permissão pedida |
| Roteiro de gravação do App Review do Instagram | R0 | Alinhado à tela real do sistema que usa as permissões |

O runbook de exclusão é o exemplo extremo do método: uma checklist de bloqueio em que uma caixa em branco impede
seguir, com confirmação escrita nomeando o número, levantamento de todas as integrações que referenciam o ID, aviso ao
atendimento e snapshot completo antes do ponto sem volta.

## Scripts

| Script | Função |
|---|---|
| Helper da Graph API | Chamada genérica com versão fixada, paginação opcional e saída como objeto ou JSON. Lê o token do ambiente ou de arquivo local, nunca o imprime e mascara tokens que apareçam em mensagens de erro da Meta. Recusa `POST` e `DELETE` sem o parâmetro de confirmação. Para de paginar num teto de segurança e avisa que o resultado pode estar incompleto |
| Varredura de inventário | Leitura pura de um portfolio: contas, números, apps inscritos, templates e contas de clientes. Gera resumo no terminal ou tabela Markdown para colar no inventário, e levanta alertas automáticos |
| Kit da migração de moeda | Quatro ferramentas para a operação R3 (ver [10](10-estudo-de-caso-migracao-de-moeda.md)): fotografia do estado em JSON, gerador do SQL de remapeamento, executor transacional dentro do pod e um wrapper que roda tudo em simulação por padrão |

### Alertas da varredura

| Alerta | Por que importa |
|---|---|
| Conta sem app inscrito para webhooks | As mensagens dessa conta não chegam a nenhum consumidor, e a Meta não reenvia |
| Número com status diferente de conectado | Não envia nem recebe; provavelmente falta o registro |
| Quality rating baixa | Risco de restrição; trava a subida de limite |
| Nome em review pendente | Bloqueia a migração do número entre contas |
| Nome recusado ou expirado | Precisa de atenção antes de entrar em uso |
| Templates pausados ou desabilitados | Não podem ser enviados |
| Templates perto do limite por conta | A Meta limita a 250 por conta |

Rodar a varredura com frequência é a forma mais barata de achar um problema antes que um aluno o encontre.

## Base de conhecimento oficial

Nove resumos temáticos da documentação da Meta, cada afirmação com fonte e data, mais um índice de URLs que registra a
última consulta de cada página:

1. Contas e portfolios (limites, restrições estruturais sem volta, compartilhamento com parceiros, bans)
2. Números de telefone (ciclo de vida, verificação, registro, PIN, exclusão, display name)
3. Migração de números e transferência de contas
4. Limites de envio, quality rating e throughput
5. Templates (limites, status, categorias, pausa, comportamento em migração)
6. Graph API, tokens e permissões (versões, tipos de token, rate limits, verificação de token)
7. Webhooks (modelo por app e por conta, segurança, idempotência, checklist de conta nova)
8. Faturamento e linha de crédito (o que trava moeda e fuso, cobrança em reais)
9. Grupos, Comunidades e Canais (o que tem API e o que não tem)

Complementam a base um glossário do ecossistema e um catálogo de consultas prontas: para cada dado do inventário, o
endpoint, onde rodar e o que ele retorna.

## Templates de registro

- **Runbook:** o esqueleto descrito acima, com campos em branco para os IDs confirmados.
- **Operação:** data e hora com fuso, quem executou, runbook seguido, risco, ativo por ID, motivo, autorização,
  janela, resultado, estado antes e depois, desvios do runbook, **tempos medidos**, impacto observado, pendências
  geradas e a seção "Descoberto depois".
