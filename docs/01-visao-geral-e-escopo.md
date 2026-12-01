# 01 — Visão geral e escopo

## Contexto

A edtech opera WhatsApp e Instagram em escala pela plataforma Meta Business: um Business Portfolio com mais de uma
dúzia de contas do WhatsApp Business (WABAs), dezenas de números de telefone, mais de uma dezena de apps, alguns
system users com tokens permanentes, webhooks e mais de cem templates de mensagem só na conta usada pela plataforma de
atendimento própria. Parte das contas é operada pela própria empresa e parte por parceiros BSP de mercado.

Números em produção atendem alunos e leads. Um erro aqui não é um bug que se corrige no próximo deploy: algumas
operações da plataforma não têm volta.

## O problema

- **Conhecimento na cabeça das pessoas.** Como configurar a API, adicionar um número, trocar o nome exibido ou migrar
  uma conta não estava escrito em lugar nenhum.
- **Operações irreversíveis sem checklist.** Excluir um número, por exemplo, é permanente e não tem endpoint de API: só
  a interface do WhatsApp Manager, com o PIN de two-step. Perde-se o número, o selo, o tier e o histórico.
- **A documentação da Meta muda e tem lacunas.** URLs migram de lugar, campos listados não retornam, e prazos
  operacionais (review de nome, duplicação de templates) simplesmente não são publicados.
- **Ninguém sabia o mapa real.** Quais contas existem, quem opera cada uma, para onde vão os webhooks, quais números
  estão de fato conectados.

## A solução

Um **repositório-agente**: não é uma aplicação, é uma base de conhecimento versionada que o Claude Code lê para operar o
ecossistema com regras explícitas. O agente responde dúvidas, coleta o estado por API, propõe mudanças com o risco
declarado antes dos passos, executa com aprovação humana e, ao final de cada operação, registra o que fez e atualiza a
memória do repositório.

## Objetivos

1. Tornar toda operação no ecossistema Meta **rastreável** (quem, quando, com que autorização, com que resultado).
2. Impedir que uma operação destrutiva rode sem o risco declarado e sem confirmação explícita.
3. Basear toda afirmação sobre a plataforma na **documentação oficial**, com URL e data de consulta.
4. Acumular o que a documentação não diz: prazos medidos, comportamentos observados, armadilhas.
5. Manter um inventário vivo do ecossistema, com alertas automáticos de problemas comuns.

## Público

- **Lead AI Engineer**, que conduz as operações e aprova as de risco.
- **Times que dependem do WhatsApp** (atendimento, CRM, marketing), que recebem avisos de janela e de impacto.
- **O próprio agente**, que é o leitor principal das regras e o redator dos registros.

## Escopo

**Dentro:**

- Business Portfolio, WABAs, números de telefone, display name, selo de conta oficial (OBA), two-step verification.
- Apps, system users, tokens e permissões; webhooks e inscrição de apps por WABA.
- Templates de mensagem, limites de envio, quality rating e throughput.
- Faturamento: forma de pagamento, linha de crédito, moeda da conta.
- Instagram: App Review de permissões de mensagens para a automação de DM.
- Coordenação das mudanças necessárias nos sistemas internos que consomem a API (a plataforma de atendimento e o CRM).

**Fora:**

- Código das aplicações consumidoras: o agente aponta o risco e o ajuste necessário; o código vive nos repositórios de
  cada sistema.
- Contas operadas por parceiros: nenhuma alteração ali é decisão unilateral. O runbook manda alinhar com o parceiro.
- Dados de titulares (alunos e leads): nunca entram no repositório.

## Requisitos

| Tipo | Requisito |
|---|---|
| Funcional | Coletar o inventário completo de um portfolio por API, só com leitura |
| Funcional | Conduzir qualquer operação por runbook, com bloco de risco antes dos passos |
| Funcional | Registrar cada operação executada, inclusive as feitas direto na interface da Meta |
| Funcional | Consultar a documentação oficial e persistir o que aprendeu (fonte, glossário, runbook) |
| Não funcional | Escrita na Graph API bloqueada por padrão; liberada só com flag explícita por chamada |
| Não funcional | Nenhum segredo versionado; tokens mascarados em qualquer saída salva |
| Não funcional | Histórico do repositório imutável: ele é a trilha de auditoria |
| Não funcional | Português do Brasil, datas absolutas, termos da Meta no original |
