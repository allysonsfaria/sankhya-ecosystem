---
id: "https://developer.sankhya.com.br/reference/post_excluiitemmovimento"
titulo: "Excluir Itens de Movimentos"
url: "https://developer.sankhya.com.br/reference/post_excluiitemmovimento"
trilha: "Reference > Post_Excluiitemmovimento"
---

# Excluir Itens de Movimentos

post

https://api.sankhya.com.br/ExcluiItemMovimento

# Regras de negócio

O objetivo é incluir um **pedido de venda** ou **pedido de compra** negociado, por exemplo em 01/01 para ser entregue em até 31/12, durante esse prazo de negociação, ocorrem algumas variações do preço e quantidade dos itens, assim como itens excluídos e incluídos na negociação, por isso existe a necessidade de manter um **pedido de venda** faturado parcialmente e que poderá sofrer manutenções/alterações.

Será necessário efetuar algumas, configurações como do tipo de operação - top e habilitar algumas marcações "Permitir Alteração após confirmar" e "Permite alterar itens após faturar parcialmente" e "Gravar histórico de alterações do pedido" que possibilita a alteração do **pedido de compra** ou **pedido de venda**, faturado parcialmente no sistema.

**OBS:** Caso tenha alguma necessidade de configuração do ERP procure “Consultor” ou acesso o link de apoio:
 <https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109773-Altera%C3%A7%C3%A3o-de-Pedidos-Parcialmente-Faturados#prefer%C3%AAncias>

### Dependências

Para realizar a exclusão de itens no pedido, os seguintes itens são obrigatórios:

**1)** Logar no sistema utilizando o Serviço de Login descrito nesta documentação em Login;
 **2)** Produtos/Serviços preeviamente cadastrados e ativos;
 **3)** Empresas previamente cadastradas e ativas;
 **4)** Top's configuradas devidamente tipo de movimentação **"Pedido de venda"**;
 **5)** Tipo de operação(TOP) utilizado no pedido deve estar configurada para permitir a alteração do **"pedido"** após a **"confirmação"** do mesmo.

### Detalhes Técnicos

O serviço utilizado para exclusão de itens no pedido é o **CACSP.excluirItemNota** que instancia as entidades principais para exclusão de item no pedido, as entidades que este serviço utiliza são:

**• CabecalhoNota;** **• ItemNota.**

Os campos obrigatórios dependem estritamente da configuração de TOP,empresa, produto, etc. Portanto, neste exemplo colocamos os campos tipicamente obrigatórios em todos os casos de uso. Este exemplo não tenta exaurir as possibilidades,que são muitas, então em alguns casos a chamada a esse serviço pode resultar em mensagem de erro exigindo que outros campos sejam enviados.

Apenas um item pedido/nota pode ser enviado por vez.
 Para realizar a exclusão do item no pedido através do Json, os campos abaixo são obrigatórios:

**CABEÇALHO DO PEDIDO**

- NUNOTA – Numero Único da nota;

**ITENS DO PEDIDO**

- SEQUENCIA - Sequência do item no pedido;

### Descritivo de Campos das Entidades

Acesse [aqui](http://swagger.sankhya.com.br/tabelas/TGFCAB.html) o dicionário de dados da tabela **TGFCAB**
 Acesse [aqui](http://swagger.sankhya.com.br/tabelas/TGFITE.html) o dicionário de dados da tabela **TGFITE**

### Exemplo de uso:

**URL de chamada**:

- URL Gateway Produção: <https://api.sankhya.com.br/>
- URL Gateway Sandbox: <https://api.sandbox.sankhya.com.br/>

**URL de chamada**: https://[URL\_GATEWAY]/gateway/v1/mgecom/service.sbr?serviceName=CACSP.excluirItemNota&outputType=json
**Corpo de Requisição Padrão para Inclusão:**

{
"serviceName":"CACSP.excluirItemNota",
"requestBody":{
"nota":{
"itens":{
"item":{
"NUNOTA":{
"$":"7468"
},
"SEQUENCIA":{
"$":"4"
}
}
}
}
}
}

**Retorno:**

{
"serviceName": "CACSP.excluirItemNota",
"status": "1",
"pendingPrinting": "false",
"transactionId": "6E87F2164B6D912C169CA006E6FACC2F",
"responseBody": {}
}

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

201

Exclusão de item realizada com sucesso!

400

Requisição inválida

500

Erro interno do servidor

Updated 7 months ago

---

Did this page help you?
