---
id: "43548486121495"
titulo: "Como identificar a Ordem de Produção (OP) que gerou a reserva de estoque de um produto?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548486121495-Como-identificar-a-Ordem-de-Produ%C3%A7%C3%A3o-OP-que-gerou-a-reserva-de-estoque-de-um-produto"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T15:03:26Z"
rotulos: ["Produção", "OP", "Artigo criado KCS", "Produção - KCS", "reserva"]
---

# Como identificar a Ordem de Produção (OP) que gerou a reserva de estoque de um produto?

Ao consultar o estoque de um produto, é comum identificar uma quantidade **reservada** sem saber qual **Ordem de Produção (OP)** originou essa reserva. Isso ocorre porque as telas de consulta de estoque apresentam o **documento (nota/pedido)** responsável pela reserva, e não diretamente a OP.

Quando a reserva é originada pela Produção, o documento que reserva as matérias-primas é gerado a partir da Ordem de Produção e fica vinculado a ela. Dessa forma, o caminho para identificar a OP é: **localizar o documento que está reservando o produto** e, a partir dele, **consultar a OP vinculada**.

### Identificando os documentos que reservam o produto

O primeiro passo é descobrir quais notas estão reservando o estoque do produto. Para isso:

**(1)** Acesse a tela **"Gerência de Produtos"** (Comercial » Gerente » Gerência de Produtos) e informe o produto desejado nos filtros.
**(2)** Acesse a aba **"Reservas"**. Nela são listados todos os pedidos e notas que estão reservando o estoque do produto, com a quantidade vinculada e o **Número Único (NUNOTA)** de cada documento.
**(3)** Anote o **Número Único** das notas que estão reservando o produto.

**(4)** Pela tela **"Consulta de Produtos"** (Comercial » Consulta » Consulta de Produtos), é possível informar o produto e no painel **'Reservas'**, identificar qual o pedido/nota está atrelado a quantidade.

### Identificando a OP que gerou a nota

**(1)** Na tela **"Portal de Mov. Internas"** (Comercial » Consulta » Portal de Mov. Internas), filtre pelo pedido de requisição que está reservando o produto, selecione e clique no botão **'Outras opções'** e depois em **'Status Produção'**, será aberto um pop-up com a OP vinculada a essa reserva.

**(2)** Através da tela **"Configurador de layout da nota"** (Comercial » Configuração » Configurador de Layout da Nota), é possível inserir o campo **'Nro. Ordem Produção'** no Cabeçalho dos movimentos de pedidos de requisição.

**(3)** Via banco de dados, essa informação fica gravada no cabeçalho da nota, no campo **IDIPROC** da tabela **TGFCAB**, e pode ser consultada pela tela **"DBExplorer"** (Configurações » Avançado » DBExplorer) e execute a consulta abaixo, substituindo número\_da\_nota pelo Número Único anotado anteriormente:

```
SELECT NUNOTA, IDIPROC FROM TGFCAB WHERE NUNOTA = número_da_nota
SELECT NUNOTA, IDIPROC FROM TGFCAB WHERE NUNOTA IN (nota1, nota2, nota3)
```

**(4)** No resultado, verifique a coluna **IDIPROC**. Se a nota foi gerada a partir de uma Ordem de Produção, essa coluna apresentará o **número da OP** correspondente. Se a coluna estiver vazia, a reserva não foi originada pela Produção (por exemplo, um pedido de venda ou transferência).

Com o número da OP em mãos, acesse a tela **"Ordens de Produção - NOVA" aba Mov. Acessórias** (ou **"Operações de Produção"**) para acompanhar a situação da ordem e avaliar se a reserva ainda é necessária. Caso a OP tenha sido cancelada e a reserva continue ativa, consulte o artigo [Ao cancelar uma Operação de Produção (OP), como desfazer a reserva das Matérias-Primas?](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044529793).

### Exibir a OP diretamente nas telas do sistema

Caso seja necessário visualizar a OP de origem diretamente nas telas nativas (Gerência de Produtos ou em relatórios como o Kardex), é possível avaliar a **personalização** de um campo ou relatório para apresentar essa informação. Para isso, entre em contato com o Service Desk ou com o seu CS/GR para que seja encaminhada uma Ordem de Serviço (OS) à Unidade responsável, para avaliação e desenvolvimento da personalização.
