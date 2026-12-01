# 06 — Segurança e privacidade

O agente opera um sistema de produção com poder de destruir ativos. A segurança aqui tem duas frentes: proteger
segredos e conter o raio de qualquer erro, humano ou do agente.

## Ameaças tratadas

| Ameaça | Controle |
|---|---|
| Agente executa uma escrita por iniciativa própria | Helper recusa `POST`/`DELETE` sem flag; gatilhos de confirmação; a execução nunca vem na mesma resposta do pedido de ok |
| Operação na conta errada | Ativo sempre identificado por ID; conferência contra o inventário; contas com nome repetido sinalizadas para renomear |
| Exposição de token pelo repositório | Segredos só em arquivo local ignorado pelo Git; padrões de arquivo de credencial bloqueados; token mascarado em qualquer saída salva |
| Token de automação com poder demais | Papel Employee em vez de Admin; ativos atribuídos um a um; escopo de mensageria omitido quando só há consulta |
| Dado pessoal em log ou snapshot | Regra explícita de LGPD em inventário, operações e memória; dumps brutos ignorados pelo Git |
| Decisão tomada sobre fonte errada | Documentação oficial como única fonte; lacuna vira risco declarado, não suposição |
| Perda do histórico de auditoria | Proibido reescrever histórico ou forçar push; o log de operações é append-only |
| Evento falso injetado no webhook | Requisito documentado para o consumidor: validar a assinatura HMAC-SHA256 de cada payload com o App Secret |

## Gestão de segredos

- **Onde vivem:** arquivo local na raiz do repositório, fora do versionamento. O modelo versionado tem só os nomes das
  variáveis.
- **O que o repositório guarda:** o local e a data de criação de cada token, nunca o valor.
- **Mascaramento:** se um token aparece numa mensagem de erro da Meta, o helper o mascara antes de imprimir; o
  registrador de operações confere token, PIN e App Secret antes de cada commit.
- **Suspeita de vazamento:** tratada como incidente; rotacionar o token é o primeiro passo, não o último.
- **Credenciais temporárias de maior poder:** quando uma operação exige token de usuário com papel financeiro (o
  system user do agente, por menor privilégio, não tem permissão de faturamento), ele entra com prazo de validade e com
  revogação ou redução programada para o fim da operação.

## Menor privilégio para o agente

O token do agente foi especificado como um runbook próprio:

| Item | Escolha | Por quê |
|---|---|---|
| Identidade | System user dedicado ao agente, separado do da integração de produção | O system user de integração tem poderes que o agente não precisa |
| Papel | Employee | Um system user Admin enxerga automaticamente todas as contas do portfolio |
| Ativos | Só as contas que o agente precisa alcançar | Limita o raio de qualquer erro |
| Validade | Expiração curta | É token de console, não de integração: expirar é uma vantagem |
| Escopos | Gestão de WhatsApp e de negócio; mensageria só quando a operação exige | Não existe escopo somente-leitura; omitir o de mensageria tira o poder de enviar e de registrar ou desregistrar número |

Depois do modelo de contas novo da Meta, o acesso passou a ser dado separadamente à WhatsApp account e à Messaging
account. O runbook da migração inclui conferir as duas atribuições na interface, porque atribuir só uma não libera a
API.

## Controle de acesso nas contas

- A varredura lista quem tem acesso a cada conta e com quais tarefas.
- Em clonagens de conta, a Meta trouxe um usuário que não existia na origem. O runbook passou a comparar a lista de
  usuários da conta nova com a antiga e remover o excedente antes do ponto sem volta, com a regra "só quem tem acesso
  hoje".
- Contas compartilhadas com parceiros têm o parceiro como parte interessada: nenhuma alteração unilateral.

## Privacidade (LGPD)

- Números de atendimento da empresa podem entrar no inventário interno; dados de titular, nunca.
- Testes de envio usam um celular interno, e o log registra que o número não foi anotado.
- Na automação de DM do Instagram, piloto numa conta de menor audiência, a decisão de onde guardar o histórico de
  conversa (LGPD) é condição para escrever o código, não detalhe de depois.

## Trilha de auditoria

Cada operação registra quem executou, o runbook seguido, o risco, o ativo por ID, o motivo, a autorização literal
(obrigatória em R2 e R3, com quem, quando e o texto), o estado antes e depois e o resultado. Como o registro é um
commit, a trilha herda a imutabilidade do histórico do Git.
