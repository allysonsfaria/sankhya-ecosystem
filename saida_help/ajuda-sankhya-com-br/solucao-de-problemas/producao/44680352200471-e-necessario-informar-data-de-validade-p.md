---
id: "44680352200471"
titulo: "É necessário informar Data de Validade (PROD_E00189)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44680352200471-%C3%89-necess%C3%A1rio-informar-Data-de-Validade-PROD-E00189"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T15:32:36Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Documentos Eletrônicos", "editar lote", "lote curinga", "PROD_E00189"]
---

# É necessário informar Data de Validade (PROD_E00189)

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44680362095383) **MENSAGEM:**

[PROD\_E00189] É necessário informar Data de Validade.

**SITUAÇÃO:** Ao confirmar o pop-up **Editar Lote** na tela **Ordens de Produção - Nova** (Produção » Rotinas » Ordens de Produção - Nova), botão outras opções, para substituir o lote curinga por um lote real, o sistema exibe a mensagem acima.

**![Imagem 2: SOLUÇÃO: Informe a data de validade do lote real no momento da edição do lote:](https://ajuda.sankhya.com.br/hc/article_attachments/44680362096023)SOLUÇÃO:**
Informe a data de validade do lote real no momento da edição do lote:

**(1)** Acesse **Produção » Rotinas » Ordens de Produção - Nova** e localize a OP.

**(2)** Botão outras opções, acione o botão **Editar Lote**.

**(3)**Preencha o **Nro. Lote** real e a **Quantidade** e informe a **Data de Validade** do lote, conforme informado pelo terceiro responsável pela fabricação.

**(4)** Clique em **Confirmar**.

**Observação:** caso o produto não precise controlar data de validade, revise o cadastro em **Configurações » Cadastros » Produtos** (aba **Medidas e Estoque**, sub-aba **Estoque**), opção **Utiliza data de Validade**. Essa alteração impacta o controle de estoque e a rastreabilidade do produto, devendo ser avaliada com a área responsável antes de ser feita.

![Imagem 3: Observação: caso o produto não precise controlar data de validade, revise o cadastro em Configurações » Cadastros »…](https://ajuda.sankhya.com.br/hc/article_attachments/44680556304407)

**![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44680362098199)CAUSA:**

O produto acabado da OP está configurado para controlar **Data de Validade** no lote (opção **Utiliza data de Validade** no cadastro do produto, em conjunto com os parâmetros de lote). Nessa condição, o campo **Data de Validade** é habilitado e se torna obrigatório na edição do lote, e o erro ocorre quando a confirmação é feita sem preenchê-lo.
