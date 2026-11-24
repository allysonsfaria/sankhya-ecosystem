---
id: "39318742080535"
titulo: "Como configurar o múltiplo de compra na Análise de Giro"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39318742080535-Como-configurar-o-m%C3%BAltiplo-de-compra-na-An%C3%A1lise-de-Giro"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-10-29T01:56:42Z"
rotulos: ["Produtos", "Configuração", "Análise de Giro", "Estoque", "Artigo criado KCS", "CVE - KCS"]
---

# Como configurar o múltiplo de compra na Análise de Giro

Para garantir que a sugestão de compra respeite a embalagem ou lote mínimo dos fornecedores, utilize o recurso de múltiplos de compra dentro da tela **"Análise de Giro"** (Comercial » Rotinas » Análise de Giro). Abaixo, siga o passo a passo para realizar a configuração necessária:

### Configuração de múltiplos por produto

Para que o sistema aplique o fator de arredondamento na quantidade sugerida, proceda com as seguintes ações:

**(1)**  Acesse o cadastro de **"Produtos"** (Comercial » Arquivo » Cadastros » Produtos) e localize o item desejado.

**(2)**  Na aba **"Geral"**, localize o campo **"Qtd. multiplicador Compra"** e informe de quantas em quantas unidades o produto deve ser comprado. Exemplo: se o fornecedor vende em caixas com 12 unidades, informe **12**.

**(3)**  Clique no botão **"Salvar"** para gravar as alterações realizadas no cadastro.

**(4)**  Retorne à tela **"Análise de Giro"** (Comercial » Rotinas » Análise de Giro) e processe novamente a sugestão de compra.

Após processar, o sistema arredonda a quantidade sugerida **para cima**, até o próximo múltiplo configurado. Exemplo: com sugestão de 30 unidades e múltiplo 12, a quantidade ajustada será 36.

A coluna **"Sug.Compra"** continua mostrando o valor original. O valor ajustado aparece na coluna **"Sug.Compra Mult.Cpa"**; se ela não estiver visível, inclua-a pela configuração da grade. Ao gerar o pedido pela Análise de Giro, o sistema usa a quantidade ajustada, garantindo que o pedido esteja em conformidade com as regras de embalagem do fornecedor.

### Múltiplo diferente por fornecedor

Se cada fornecedor trabalha com uma embalagem diferente, informe o múltiplo no campo **"Multipl. Compra"** da aba **"Produtos Equivalentes"** do produto, na linha do fornecedor. Quando preenchido, esse valor tem prioridade sobre o campo **"Qtd. multiplicador Compra"**.

### Importante: validação nas compras

Depois de configurado, o múltiplo também é exigido nos pedidos, notas e devoluções de compra desse produto. Se a quantidade não for múltipla, o sistema exibe a mensagem **"Quantidade do produto ... não atende a especificação de múltiplo para compra deste produto/parceiro"**. Para dispensar essa validação em uma operação específica, marque a opção **"Ignorar agrupamento mínimo de compra"** na TOP utilizada.
