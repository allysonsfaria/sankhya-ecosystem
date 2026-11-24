---
id: "44678868741143"
titulo: "A atividade 'XXXX' já possui qtd. apontada maior que o novo tamanho do lote: XX > YY (PROD_E00311)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44678868741143-A-atividade-XXXX-j%C3%A1-possui-qtd-apontada-maior-que-o-novo-tamanho-do-lote-XX-YY-PROD-E00311"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-10-31T18:56:39Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Documentos Eletrônicos", "PROD_E00311", "redimensionar lote"]
---

# A atividade 'XXXX' já possui qtd. apontada maior que o novo tamanho do lote: XX > YY (PROD_E00311)

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44678838807575) **MENSAGEM:**

[PROD\_E00311] A atividade 'XXXX' já possui qtd. apontada maior que o novo tamanho do lote: XX > YY.

**SITUAÇÃO:** Ao tentar redimensionar o lote de uma Ordem de Produção (Produção » Rotinas » Ordens de Produção - Nova » botão **Redimensionar Lote**), informando um **Novo tamanho do Lote** menor que o atual apontado, o sistema exibe a mensagem acima.

Exemplo: A atividade 'PRODUÇÃO' já possui qtd. apontada maior que o novo tamanho do lote: 20.0 > 19.

**![Imagem 2: SOLUÇÃO:](https://ajuda.sankhya.com.br/hc/article_attachments/44678838808087)SOLUÇÃO:**

O redimensionamento para um tamanho de lote menor só é permitido quando nenhuma atividade da OP possui quantidade apontada de Produto Acabado (PA) superior ao novo tamanho. Para prosseguir, escolha uma das alternativas abaixo:

(1)** Informar um tamanho compatível:** no pop-up **Redimensionar Lote**, informe um valor igual ou maior que a quantidade já apontada na atividade indicada na mensagem (no exemplo, 20 ou mais).

(2)** Corrigir apontamentos lançados indevidamente:** caso a quantidade apontada esteja incorreta, ajuste ou exclua o apontamento enquanto a atividade ainda estiver em andamento (apontamentos de atividades já finalizadas não podem ser excluídos). Em seguida, repita o redimensionamento com o novo tamanho desejado.

**(3)** Se a quantidade apontada estiver correta, mantenha o tamanho do lote atual, pois ele já reflete a produção realizada.

Para mais detalhes sobre as regras dessa rotina, consulte o artigo [Redimensionamento de Lote](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045110453-Redimensionamento-de-Lote).

**![Imagem 3: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44678838809111)CAUSA:**

O erro ocorre por uma regra de validação do redimensionamento de lote: quando o novo tamanho de lote é **menor** que o tamanho apontado, o sistema não permite a alteração se existir apontamento com quantidade apontada (PA) maior que o novo tamanho. No exemplo, a atividade **PRODUÇÃO** já possui **20** unidades apontadas e foi solicitado o redimensionamento para **19**, o que deixaria o lote menor do que a quantidade já produzida.
