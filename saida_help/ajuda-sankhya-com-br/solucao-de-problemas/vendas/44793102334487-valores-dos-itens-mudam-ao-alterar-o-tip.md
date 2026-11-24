---
id: "44793102334487"
titulo: "Valores dos itens mudam ao alterar o tipo de negociação por causa do recálculo da tabela de preços."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793102334487-Valores-dos-itens-mudam-ao-alterar-o-tipo-de-negocia%C3%A7%C3%A3o-por-causa-do-rec%C3%A1lculo-da-tabela-de-pre%C3%A7os"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-08T19:17:07Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "CVE - KCS", "Financeiro - KCS"]
---

# Valores dos itens mudam ao alterar o tipo de negociação por causa do recálculo da tabela de preços.

Por que os valores dos itens mudam ao alterar a condição de pagamento em orçamentos, pedidos e notas?

Os valores mudam porque o sistema **recalcula o preço dos itens** quando o tipo de negociação é alterado. Isso acontece em empresas que trabalham com **tabela de preços**, na qual cada item tem um preço diferente conforme a opção selecionada. O comportamento é do próprio funcionamento do sistema e não indica falha.

### Por que o recálculo acontece

O sistema recalcula os itens conforme a tabela de preços.

Ao alterar o tipo de negociação, o sistema recalcula o valor dos itens conforme o parâmetro **"TIPTABPRECOS"**, que determina o recálculo de acordo com o perfil. Por isso, o valor dos lançamentos pode divergir do valor original.

Com o parâmetro **"Recalcula preços quando altera Tipo de Negociação" ("RECPRECOTPV")** definido como **"Sempre"**, o recálculo é feito a cada alteração do tipo de negociação. Nesse caso, um valor informado manualmente pode ser substituído pelo preço da tabela. Isso inclui, por exemplo, **serviços de preço variável** que não constam na tabela de preços, cujo valor pode ser zerado.

### Como evitar o recálculo dos itens

Desative o parâmetro **"RECPRECOTPV"** para manter os valores originais.

Para que o recálculo não ocorra ao alterar o tipo de negociação, siga os passos:

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências).

**(2)** Localize o parâmetro **"RECPRECOTPV"**.

**(3)** Desative o parâmetro, definindo o valor como **"Nunca"**, e salve a alteração.

Com o parâmetro em **"Nunca"**, o sistema **não recalcula automaticamente o preço de tabela** ao alterar o tipo de negociação. Se precisar atualizar o preço conforme a nova negociação, faça a alteração **manualmente**. Com o parâmetro em **"Sempre"**, o recálculo é automático, mas o valor aplicado anteriormente pode ser removido. Defina o valor do parâmetro conforme o processo da empresa e a necessidade de atualizar o preço automaticamente.

### Impacto nos juros do tipo de negociação

Com o recálculo desativado, os juros também deixam de ser recalculados.

Se o tipo de negociação utiliza **juros**, eles **não serão recalculados** quando o parâmetro **"RECPRECOTPV"** estiver desativado. Avalie esse impacto antes de alterar o parâmetro.

### Recálculo ao faturar mesmo com RECPRECOTPV em Nunca

Algumas configurações ainda permitem o recálculo no faturamento.

Mesmo com o parâmetro **"RECPRECOTPV"** definido como **"Nunca"**, o sistema recalcula o valor unitário do item **ao faturar um lançamento** se uma destas condições for atendida:

- No cadastro do produto, o campo **"Digitação na nota"** está como **quantidade**.
- Na venda, um destes parâmetros está ligado: **"DESCFOB"**, **"PERCDESCFOB"**, **"USASIMFORMAPGTO"**, **"PERCDESCFOBCAB"**, **"USAPRECPELATOP"** ou **"USAPRECTOPPDV"**.
