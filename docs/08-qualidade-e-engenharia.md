# 08 — Qualidade e engenharia

A qualidade de um repositório de operação não se mede por teste unitário: mede-se pela confiança de que cada passo
foi verificado antes de ser executado. As práticas abaixo são as que o repositório aplica de forma sistemática.

## Disciplina de evidência

- **Fonte com data.** Toda afirmação factual sobre a plataforma tem URL oficial e data de consulta. São cerca de 80
  páginas oficiais citadas ao longo dos documentos.
- **"Não documentado pela Meta" é uma resposta válida.** A lacuna é registrada e tratada como risco; nunca é preenchida
  com suposição.
- **Ler o estado, não a memória.** Exemplo registrado: o mesmo endpoint de registro faz duas coisas diferentes
  (ativar o número ou aplicar um nome aprovado) e devolve a mesma resposta nos dois casos. A regra passou a ser dizer
  sempre qual dos dois falta e mostrar o campo que sustenta a afirmação.
- **Autocorreção com rastro.** Quando uma conclusão se mostra errada, ela é corrigida com uma seção explícita. Dois
  exemplos: o diagnóstico "lote grande falha por complexidade" foi refinado para "uma edge específica dá erro 500";
  e, no App Review do Instagram, o feedback real da Meta contradisse a maioria das hipóteses levantadas antes dele, e
  a correção ficou registrada ao lado da análise original.

## Verificar antes do ponto sem volta

Na operação mais arriscada do repositório (ver [10](10-estudo-de-caso-migracao-de-moeda.md)) o método foi:

| Prática | Como foi aplicada |
|---|---|
| Revisão crítica independente | Uma rodada de "advogado do diabo" sobre o plano produziu mais de vinte achados classificados por severidade, cada um com o destino (corrigido no plano, no runbook ou no sistema consumidor) |
| Ensaio em ambiente descartável | A mesma operação foi feita antes numa conta de teste, e respondeu perguntas que a documentação não respondia |
| Gate explícito | Onze conferências antes do ponto sem volta, todas mostradas ao aprovador; uma falha impede seguir |
| Simulação em produção | O SQL do dia rodou em produção dentro de uma transação terminada em ROLLBACK, provando conexão, permissão e contagens sem mudar nada |
| Asserções dentro da transação | As contagens esperadas ficam dentro do próprio bloco SQL; qualquer diferença aborta e o Postgres desfaz tudo |
| Mudança inerte primeiro | As alterações no sistema consumidor subiram desligadas por padrão, atrás de flags; ligar foi uma mudança de configuração separada, com ok e envio de teste |

A simulação cumpriu o papel: um ponto e vírgula dentro de um comentário, que o gerador de SQL trataria como fim de
comando, foi ajustado antes do dia.

## Ferramentas seguras por padrão

- Toda ferramenta que escreve tem um modo de simulação, que é o padrão. A escrita exige um parâmetro explícito.
- O executor de SQL confere que o banco alvo é o esperado comparando o host com a configuração do pod, sem imprimir a
  URL nem a senha.
- O SQL vai para o pod codificado em uma variável de ambiente, sem gravar arquivo no contêiner.
- O gerador de SQL para sem gerar nada se algum template antigo não tiver par na conta nova, se houver nome e idioma
  repetidos de qualquer lado, ou se o número de pares diferir do esperado.

## Lições de engenharia registradas

- **Script que grava segredo em arquivo para no primeiro erro** e confere o valor antes de gravar; "ok" só depois da
  validação.
- **Codificação no Windows:** o PowerShell 5.1 grava BOM em UTF-8 por padrão; a escrita passou a usar codificação sem
  BOM de forma explícita.
- **Git Bash e `kubectl exec`:** argumentos que começam com barra viram caminhos do Windows; o wrapper desliga essa
  conversão.
- **Mudança só de configuração não reinicia pod:** um deploy verde sem imagem nova não garante que os pods leram a
  variável. A conferência inclui ler a variável dentro dos pods e reiniciar o rollout quando preciso.
- **A Graph API aceita campo desconhecido no envio de mensagens:** uma sonda de parâmetro novo prova só que não
  quebra, não que o campo é usado.

## Convenções

- Português do Brasil; termos da Meta no original (WABA, display name, quality rating).
- Datas sempre absolutas, com fuso nas operações.
- Runbook novo parte do template e não é escrito sem consultar a documentação oficial antes.
- Operação passada não é editada; correções entram como "Descoberto depois".
- Commits descrevem a operação ou o achado; o histórico é parte da trilha de auditoria.
