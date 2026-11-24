---
id: "https://developer.sankhya.com.br/reference/get_precoproduto"
titulo: "Consulta de Preços"
url: "https://developer.sankhya.com.br/reference/get_precoproduto"
trilha: "Reference > Get_Precoproduto"
---

# Consulta de Preços

get

https://api.sankhya.com.br/PrecoProduto

# Regras de negócio

Para realizar consulta “Tabela de Preço” no carregamento das regras/exceções da tabela de preço, o sistema irá trazer os registros de forma paginada, ou seja, os dados não irão ser carregados todos de uma vez só. O sistema irá trazer aos poucos os registros, para que você possa ir utilizando a tela enquanto as informações não são totalmente carregadas.

Além disso, é possível que seja editado um registro (somente no modo formulário) enquanto os demais registros são carregados na tela. Quando estiver sendo feita a edição de um registro e o carregamento de todos os registros for concluído, o sistema irá emitir uma mensagem para confirmação da edição.

**OBS:** Caso tenha alguma necessidade de configuração do ERP procure “Consultor” ou acesso o link de apoio:
 <https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603854-Tabelas-de-Pre%C3%A7os>

### Dependências

**Não possui dependências**

### Detalhes Técnicos

No endpoint ConsultaProdutosSP.consultaProdutos, não é possível informar os parâmetros codtab ou nutab, pois o serviço retorna exclusivamente os preços previamente configurados na própria consulta de produtos, desconsiderando quaisquer códigos de tabela informados na requisição.

### Exemplo de uso:

- URL Gateway Produção: <https://api.sankhya.com.br/>
- URL Gateway Sandbox: <https://api.sandbox.sankhya.com.br/>

**URL de chamada**: https://[URL\_GATEWAY]/gateway/v1/mgecom/service.sbr?serviceName=ConsultaProdutosSP.consultaProdutos&outputType=json
**Corpo de requisição**

{
"serviceName": "ConsultaProdutosSP.consultaProdutos",
"requestBody": {
"filtros": {
"criterio": {
"resourceID": "br.com.sankhya.com.cons.consultaProdutos",
"PERCDESC": "0",
"CODPROD": {
"$": "6"
}
},
"isPromocao": {
"$": "false"
},
"isLiquidacao": {
"$": "false"
}
}
}
}
}

**Retorno:**

{
"serviceName": "ConsultaProdutosSP.consultaProdutos",
"status": "1",
"pendingPrinting": "false",
"transactionId": "DA7090050593CA45FA74E760480BAA0B",
"responseBody": {
"produtos": {
"maxregconsprod": {
"$": "0"
},
"produto": {
"ISPROMOCAO": "false",
"ISLIQUIDACAO": "false",
"Cadastro\_COMPLDESC": {},
"Cadastro\_CODPROD": {
"$": "6"
},
"Cadastro\_DESCRPROD": {
"$": "AR CONDICIONADO YORK 18.000 BTU'S"
},
"TIPCONTEST": {
"$": "N"
},
"TIPLANCNOTA": {
"$": "A"
},
"Preço\_1": {
"$": "0.00",
"PRECOBASE\_Preço\_1": "0"
},
"DECQTD": {
"$": "0"
},
"ORDEMMEDIDA": {
"$": "0"
},
"Estoque\_1": {},
"DECVLR": {
"$": "2"
},
"CODVOL": {
"$": "UN"
},
"DESCRPROD": {
"$": "AR CONDICIONADO YORK 18.000 BTU'S"
},
"CODPROD": {
"$": "6"
},
"TEMIMAGEM": {
"$": "N"
},
"PRECOBASE": {
"$": "0.00"
}
}
}
}
}

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

201

Cadastro efetuado com sucesso

400

Requisição inválida

500

Erro interno do servidor

Updated 7 months ago

---

Did this page help you?
