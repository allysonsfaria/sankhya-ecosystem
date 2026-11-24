---
id: "44679869947159"
titulo: "É necessário informar Data de Fabricação (PROD_E00188)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44679869947159-%C3%89-necess%C3%A1rio-informar-Data-de-Fabrica%C3%A7%C3%A3o-PROD-E00188"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T15:33:16Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Documentos Eletrônicos", "editar lote", "lote curinga", "PROD_E00188"]
---

# É necessário informar Data de Fabricação (PROD_E00188)

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44679865265431) **MENSAGEM:**

[PROD\_E00188] É necessário informar Data de Fabricação.

**SITUAÇÃO:** Ao confirmar o pop-up **Editar Lote** na tela **Ordens de Produção - Nova** (Produção » Rotinas » Ordens de Produção - Nova), botão outras opções, para substituir o lote curinga por um lote real, o sistema exibe a mensagem acima.

**![Imagem 2: SOLUÇÃO: Informe a data de fabricação do lote real no momento da edição do lote:](https://ajuda.sankhya.com.br/hc/article_attachments/44679865265815)SOLUÇÃO:**
Informe a data de fabricação do lote real no momento da edição do lote:

**(1)** Acesse **Produção » Rotinas » Ordens de Produção - Nova** e localize a OP.

**(2)** Botão outras opções, acione o botão **Editar Lote**.

**(3)**Preencha o **Nro. Lote** real e a **Quantidade** e informe a **Data de Fabricação** do lote, conforme recebido do terceiro responsável pela fabricação.

**(4)** Clique em **Confirmar**.

**Observação:** caso o produto não precise controlar data de fabricação, revise o cadastro em **Configurações » Cadastros » Produtos** (aba **Medidas e Estoque**, sub-aba **Estoque**), opção **Utiliza data de Fabricação**. Essa alteração impacta o controle de estoque e a rastreabilidade do produto, devendo ser avaliada com a área responsável antes de ser feita.

![Imagem 3: Observação: caso o produto não precise controlar data de fabricação, revise o cadastro em Configurações » Cadastros »…](https://ajuda.sankhya.com.br/hc/article_attachments/44679998151063)

**![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44679869940631)CAUSA:**

O produto acabado da OP está configurado para controlar **Data de Fabricação** no lote (opção **Utiliza data de Fabricação** no cadastro do produto, em conjunto com os parâmetros de lote). Nessa condição, o campo **Data de Fabricação** é habilitado e se torna obrigatório na edição do lote, e o erro ocorre quando a confirmação é feita sem preenchê-lo.
