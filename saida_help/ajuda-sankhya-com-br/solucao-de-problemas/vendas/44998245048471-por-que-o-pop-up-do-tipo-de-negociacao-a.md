---
id: "44998245048471"
titulo: "Por que o pop-up do tipo de negociação aparece ao confirmar a nota de um pedido com parcela única?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44998245048471-Por-que-o-pop-up-do-tipo-de-negocia%C3%A7%C3%A3o-aparece-ao-confirmar-a-nota-de-um-pedido-com-parcela-%C3%BAnica"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-19T18:09:04Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o pop-up do tipo de negociação aparece ao confirmar a nota de um pedido com parcela única?

Ao faturar um pedido, o pop-up do tipo de negociação é apresentado na confirmação da nota, mesmo quando o tipo de negociação é de **parcela única** (por exemplo, "35 dias - sem boleto").

### Por que acontece

O pop-up é apresentado sempre que o campo **"Número de parcelas"**, na aba **"Características"** do tipo de negociação, está preenchido. Isso acontece mesmo que a aba **"Parcelas"** tenha só uma parcela.

No exemplo abaixo, o tipo de negociação tinha parcela única para 35 dias, mas o campo "Número de parcelas" estava preenchido com 2.

O pop-up é a janela **"Tipos de Negociação"**, apresentada ao clicar em **"Confirmar"** na nota. Ela traz os campos **"Valor da Entrada"** e **"Vencimento 1ª Parcela"**, a grade de negociações e as informações de limite de crédito do parceiro.

![Imagem 1: O pop-up é a janela "Tipos de Negociação" , apresentada ao clicar em "Confirmar" na nota. Ela traz os campos "Valor da…](https://ajuda.sankhya.com.br/hc/article_attachments/45020327797015)

Ao clicar em **"Apresentar Negociações"**, a grade mostra o tipo de negociação com a quantidade informada no campo "Número de parcelas". No teste, uma nota de R$ 6,00 com o tipo de negociação de parcela única apareceu com **2 parcelas de R$ 3,00**, porque o campo estava preenchido com 2.

![Imagem 2: Ao clicar em "Apresentar Negociações" , a grade mostra o tipo de negociação com a quantidade informada no campo "Número…](https://ajuda.sankhya.com.br/hc/article_attachments/45020269605399)

### Como resolver

1. Acesse **Comercial » Arquivo » Cadastros » Tipos de Negociação** e abra o tipo de negociação usado no pedido.
2. Na aba **"Características"**, apague o valor do campo **"Número de parcelas"** e salve o cadastro.

   ![Imagem 3: Na aba "Características" , apague o valor do campo "Número de parcelas" e salve o cadastro.](https://ajuda.sankhya.com.br/hc/article_attachments/45018186783767)
3. Gere uma nova nota a partir do pedido e confirme. O pop-up não é mais apresentado.

### Observações

- Notas lançadas **antes** do ajuste continuam apresentando o pop-up, mesmo com o campo já vazio no cadastro. Por isso é necessário gerar uma nova nota a partir do pedido.
- O campo "Número de parcelas" só pode ser preenchido quando **"Apresentação da taxa"**, na mesma aba, está como **"Destacar na nota fiscal"**. Com outra opção, o sistema não salva o cadastro e exibe o erro CORE\_E00765. Por isso, ao apagar o "Número de parcelas", avalie com quem configurou o tipo de negociação se a apresentação da taxa também precisa ser revista.
- Com o campo preenchido, o sistema também deixa de processar devoluções para lançamentos de venda com esse tipo de negociação.

### Artigos relacionados

- [Tipos de Negociação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173)
