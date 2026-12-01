# 07 — Observabilidade e operação

## O log de operações

Em cerca de três meses o repositório acumulou quase duas dezenas de operações registradas: coletas de inventário,
registros de número, trocas de nome, diagnóstico de qualidade, reenvio de App Review e uma migração de moeda. Cada
registro serve a três usos:

1. **Auditoria:** quem mudou o quê, quando, com qual autorização.
2. **Diagnóstico:** quando algo quebra, a primeira pergunta é "o que mudou?".
3. **Medição:** a Meta não publica a maioria dos prazos operacionais. As medições do log são o único dado disponível.

As operações que falharam são registradas com o mesmo cuidado. A regra do repositório diz que elas são as mais úteis.

## Tempos medidos (o que a documentação não diz)

| O que | Medição própria |
|---|---|
| Registro de número na Cloud API | Instantâneo; quality rating e display name aparecem depois |
| Review de display name | Cerca de 8 dias num caso; outro ficou preso por semanas sem caminho self-serve |
| Prazo para aplicar um nome aprovado | 14 dias (regra oficial), com re-registro; sem isso o nome não entra em vigor |
| Clonagem de conta na migração de moeda | 31 segundos até ficar pronta, com mais de cem templates |
| Passo final da migração de moeda | 6 a 7 segundos, síncrono (medido no ensaio e na produção) |
| Atraso do analytics de preço | Cerca de 3 horas; conferência de cobrança fica para o dia seguinte |

## Sinais acompanhados

| Sinal | Como é lido | Ação |
|---|---|---|
| Status do número | Varredura de inventário | Diferente de conectado: verificar registro |
| Quality rating | Varredura e health status | Para diagnosticar, pedir o health status, que traz o motivo em texto; a cor sozinha não explica |
| Status do nome | Varredura | Pendente bloqueia migração; aprovado exige re-registro no prazo |
| Apps inscritos por conta | Chamada própria por conta | Conta sem app inscrito perde mensagens sem reenvio |
| Templates pausados | Varredura | Não podem ser enviados |
| Cobrança por conta | Analytics de preço | Confirma em qual conta e moeda a cobrança está caindo |

### Um diagnóstico real

Um número passou semanas sem volume e, num único dia, disparou uma campanha grande de marketing. A qualidade caiu de
verde para amarelo enquanto os outros números da mesma conta seguiram verdes. O health status deu a causa: usuários
bloqueando o número. Ficaram três regras: pedir o health status e não só a cor; não fazer campanha grande por número
sem histórico de envio, e sim repartir a lista entre números com volume recorrente; seguir a paginação do analytics de
template, porque a primeira página escondia o maior emissor.

## Lacunas da documentação tratadas como risco

O repositório mantém uma tabela do que **não** está documentado pela Meta. Quando uma operação depende de um desses
pontos, o bloco de risco declara a incerteza e o agente escolhe o caminho conservador. Exemplos:

| Lacuna | Como é tratada |
|---|---|
| Tempo de duplicação de templates numa migração de número | Não se promete janela ao time de campanha; mede-se e registra-se |
| Política de bloqueio por PIN errado | Não tentar PINs; ir direto ao reset |
| Se o histórico de conversas sobrevive à migração de número | A documentação não afirma que sobrevive: tratar como perdido |
| Se a troca de nome afeta o selo oficial | Era lacuna; virou fato medido (o selo cai) e o runbook mudou de nível |
| Significado de um campo de visibilidade que varia entre contas | Comprovado que não afeta mensageria; segue sem definição oficial |

## Rotina de operação

- **Antes de qualquer runbook:** IDs confirmados, ambiente confirmado no inventário, token validado, bloco de risco
  lido, documentação reconferida, ok explícito em R2 e R3, destino do registro definido.
- **Depois de qualquer runbook:** estado final validado por leitura ("deve ter funcionado" não vale), operação
  registrada, inventário atualizado, surpresa registrada como lição, runbook corrigido se divergiu da realidade.
- **Pós-mudança grande:** acompanhamento por janelas (primeiros 30 minutos, dia seguinte, primeiro mês), com a lista
  do que conferir em cada uma.
- **Pendências priorizadas:** a memória mantém uma lista de riscos abertos ordenada por severidade, com o motivo e a
  ação de cada item, revisada a cada operação.
