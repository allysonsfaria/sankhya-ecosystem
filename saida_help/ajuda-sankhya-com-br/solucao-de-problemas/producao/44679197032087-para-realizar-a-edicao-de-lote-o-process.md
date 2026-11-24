---
id: "44679197032087"
titulo: "Para realizar a Edição de Lote o Processo produtivo deve estar configurado para trabalhar com Lote Curinga (PROD_E00181)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44679197032087-Para-realizar-a-Edi%C3%A7%C3%A3o-de-Lote-o-Processo-produtivo-deve-estar-configurado-para-trabalhar-com-Lote-Curinga-PROD-E00181"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T15:34:03Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Documentos Eletrônicos", "editar lote", "PROD_E00181", "lote curinga"]
---

# Para realizar a Edição de Lote o Processo produtivo deve estar configurado para trabalhar com Lote Curinga (PROD_E00181)

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44679184394007) **MENSAGEM:**

[PROD\_E00181] Para realizar a Edição de Lote o Processo produtivo deve estar configurado para trabalhar com Lote Curinga.

**SITUAÇÃO:** Ao acionar o botão em outras opções **Editar Lote** na tela **Ordens de Produção - NOVA** (Produção » Rotinas » Ordens de Produção - Nova), para substituir o número de lote de uma OP, o sistema exibe a mensagem acima.

**![Imagem 2: SOLUÇÃO:](https://ajuda.sankhya.com.br/hc/article_attachments/44679197028375)SOLUÇÃO:**

Configure o Processo Produtivo da OP para trabalhar com Lote Curinga:

**(1)** Acesse a tela **Processo Produtivo - Nova (**Produção » Rotinas » Ordens de Produção - Nova**)** e localize o processo desejado, utilizando um já existente ou criando um novo.

**(2)** Na seção/aba de **Numeração de Lote**, defina o campo **Tipo do Nro. Lote** como **Manual** e marque a opção **Usa Lote Curinga** e informe, no campo **Lote Curinga e salve**, o valor fictício que será usado como número de lote provisório das ordens.

**(3)** Lance uma nova Ordem de Produção com esse processo: o lote curinga será carregado automaticamente na coluna **Nro. Lote** dos Produtos Acabados.

**(4)** Na tela **Ordens de Produção - NOVA**, botão outras opções, acione **Editar Lote** e informe o **Nro. Lote** real, a **Quantidade** e, quando aplicável, as datas de fabricação e validade.

**Observação:** A alteração do **lote curinga** é necessária quando o lote real produzido pelo terceiro ainda não é conhecido, sendo atribuído previamente à **produção simbólica**. Ressaltamos que **OPs geradas antes dessa configuração não passam a utilizá-la automaticamente**.

Caso não exista necessidade de alterar o lote da OP, recomendamos verificar se ela foi gerada com o **processo produtivo correto**.

![Imagem 3: Caso não exista necessidade de alterar o lote da OP, recomendamos verificar se ela foi gerada com o processo produtivo…](https://ajuda.sankhya.com.br/hc/article_attachments/44679759313303)

Para mais detalhes, consulte o artigo [Edição do Número de Lote](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603094-Edi%C3%A7%C3%A3o-do-N%C3%BAmero-de-Lote).

**![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44679184395543)CAUSA:**

A funcionalidade **Editar Lote** está disponível apenas para Ordens de Produção cujo Processo Produtivo esteja configurado com **Tipo do Nro. Lote = Manual** e com um **Lote Curinga** definido. O erro ocorre quando o processo produtivo da OP não possui essa configuração, pois não há lote curinga a ser substituído pelo lote real.
