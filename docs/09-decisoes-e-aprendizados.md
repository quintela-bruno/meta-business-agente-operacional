# 09 — Decisões e aprendizados

## Decisões (ADRs resumidos)

| # | Decisão | Alternativas | Por quê | Consequência |
|---|---|---|---|---|
| 1 | Repositório Git lido por um agente, em camadas (fonte oficial, inventário, runbooks, log, memória) | Wiki; nada | Versionamento dá auditoria; o agente aplica as regras de risco a cada pedido; a memória cresce a cada mexida | Toda operação termina com atualização do repositório |
| 2 | Documentação oficial da Meta como única fonte | Blogs, fóruns, conteúdo de parceiros | A Meta muda limites e URLs com frequência; conteúdo de terceiro desatualiza em silêncio | Operar exige consultar antes; lacuna vira risco declarado |
| 3 | Escala de risco R0–R3 obrigatória, antes dos passos | Avaliação caso a caso | O requisito original foi sinalizar qualquer coisa que deixe um número inativo, mesmo por um minuto; exclusão não tem restauração | R2 e R3 nunca são executadas na mesma resposta em que são propostas |
| 4 | Versão da Graph API fixada | Usar a mais nova | Estabilidade, com prazo de vida longo; mais provável de coincidir com as integrações existentes | Trocar de versão é decisão registrada, com changelog lido e teste em conta de teste |
| 5 | Token de system user para automação | Token pessoal | Token pessoal expira e morre quando a pessoa sai ou troca a senha | Um system user por integração, com menor privilégio |
| 6 | Automação de DM do Instagram começa por uma conta de menor audiência | Começar pela conta principal | Erro em DM na conta grande é incidente de marca público; o aprendizado técnico é o mesmo, porque o acesso avançado é por app | O piloto não atrasa a conta principal |
| 7 | Na migração de moeda, o sistema consumidor troca o ID da conta "no lugar" | Cadastrar uma conta nova no sistema | Mantém canais, pagamentos, nomes e histórico local; evita duas contas ativas alternando | Uma transação SQL única no dia, com contagens conferidas |
| 8 | Linha de crédito já no pedido de clonagem | Clonar sem forma de pagamento e anexar pela interface depois | O ensaio mostrou que o fuso é copiado da origem; some um passo manual e a janela encolhe | Funcionou sem ação na interface |
| 9 | O agente conduz a operação de ponta a ponta, com ok humano a cada escrita | Execução manual guiada por documento | As regras de risco e de registro são aplicadas sem depender de memória humana no dia | Cada escrita em produção teve bloco de risco e aprovação na hora |

## Aprendizados sobre a plataforma

Comportamentos confirmados por operação real, muitos ausentes da documentação:

- **Trocar o nome de um número com selo oficial derruba o selo.** O selo não cai na submissão do nome novo; cai no
  re-registro que aplica o nome. Um número de controle, na mesma conta e no mesmo instante, manteve o selo. O runbook
  passou a tratar esse caso como R3: a perda é certa, não provável. Só então ficou claro por que a Meta manda usar o
  suporte direto para número com selo: a API executa sem perguntar.
- **Nome aprovado não entra em vigor sozinho.** Exige re-registro do número em até 14 dias; uma submissão nova
  descarta a aprovação anterior.
- **O nome exibido de um número novo vem do nome da conta.** Renomear a conta (R0) muda o padrão para os próximos
  números, mas não corrige um review pendente.
- **Nome de projeto interno não passa como display name:** display name é nome de empresa.
- **Uma conta não migra entre portfolios.** O caminho é compartilhar com até dois parceiros, não transferir.
- **Moeda e fuso travam quando uma linha de crédito é anexada,** e a moeda de contas criadas por parceiros vem da
  linha de crédito do parceiro.
- **Não há endpoint para excluir número nem para desativar two-step.** Os dois caminhos passam pela interface.
- **Faturamento pela API exige permissão financeira;** sem ela, um system user recebe lista vazia de faturas, com os
  mesmos escopos.
- **Grupos exigem selo oficial; Comunidades e Canais não têm API.**
- **Clonagem de conta pode trazer usuário que não existia na origem.** Visto duas vezes; virou item do gate.

## Aprendizados de método

- **O ensaio em conta descartável valeu cada minuto.** Ele mostrou que a conta antiga devolve a lista de números
  vazia depois do passo final. Sem um ajuste prévio no sistema consumidor, a sincronização teria desativado todas as
  linhas e o webhook descartaria as mensagens dos leads respondendo sucesso.
- **Revisão cética remove, não só acrescenta.** Uma salvaguarda planejada (responder erro no webhook para forçar
  reentrega) foi retirada na revisão: com as outras proteções ela não cobria nada e ainda reordenaria status.
- **Medir é obrigatório.** Sem prazos oficiais, a única forma de prometer janela a outro time é ter medido antes.
- **O caro é o que parece inócuo.** Nos dois casos de maior impacto potencial (selo e linhas da plataforma de
  atendimento), o passo sensível era o que parecia apenas "aplicar" ou "sincronizar".

## Próximos passos

- Migrar as demais contas em moeda estrangeira para BRL antes do prazo da Meta (meados de 2027), incluindo o
  alinhamento com os parceiros nas contas operadas por eles.
- Acompanhar a qualidade e o ritmo de entrega dos templates de marketing no primeiro mês após a migração, quando um
  reset de qualidade é provável.
- Monitorar os eventos de webhook de mudança de conta e de qualidade de número, hoje acompanhados por varredura.
- Com o App Review das permissões de mensagens do Instagram aprovado, levar a automação de DM do piloto para produção.
- Preparar a fase seguinte do modelo de contas da Meta, em que APIs indexadas por número passam a usar o ID da
  WhatsApp account.
