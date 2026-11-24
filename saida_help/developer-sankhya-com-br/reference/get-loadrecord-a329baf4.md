---
id: "https://developer.sankhya.com.br/reference/get_loadrecord"
titulo: "Consultas com loadRecord (para registro único)"
url: "https://developer.sankhya.com.br/reference/get_loadrecord"
trilha: "Reference > Get_Loadrecord"
---

# Consultas com loadRecord (para registro único)

get

https://api.sankhya.com.br/loadRecord

# Regras de negócio

A API possui um serviço genérico para aplicar consultas em todas as Entidades disponíveis no ERP: **CRUDServiceProvider.loadRecord** com o objetivo de obter 1 registro. O escopo da requisição é mais simples que **CRUDServiceProvider.loadRecord** e exige apenas o envio dos critérios por meio da tag "rows".

### Exemplo de uso:

- URL Gateway Produção: <https://api.sankhya.com.br/>
- URL Gateway Sandbox: <https://api.sandbox.sankhya.com.br/>

**URL de chamada**: https://[URL\_GATEWAY]/gateway/v1/mge/service.sbr?serviceName=CRUDServiceProvider.loadRecord&outputType=json

Vejamos a seguir a estrutura completa de uma requisição do serviço loadRecords:

{
"serviceName": "CRUDServiceProvider.loadRecord",
"requestBody": {
"dataSet": {
"rootEntity": "Produto",
"entity": [
{
"path": "",
"fieldset": {
"list": "CODPROD, DESCRPROD"
}
},
{
"path": "GrupoProduto",
"fieldset": {
"list": "CODGRUPOPROD, DESCRGRUPOPROD"
}
},
{
"path": "AliquotaIPI",
"fieldset": {
"list": "CODIPI, PERCENTUAL"
}
}
],
"rows": {
"row": {
"CODPROD": {
"$": "4"
}
}
}
}
}
}

O retorno para esta requisição é:

{
"serviceName": "CRUDServiceProvider.loadRecord",
"status": "1",
"pendingPrinting": "false",
"transactionId": "2B265FCF92393625B097EDE09B031295",
"responseBody": {
"entities": {
"total": "1",
"entity": {
"GrupoProduto\_CODGRUPOPROD": {
"$": "10401"
},
"AliquotaIPI\_PERCENTUAL": {
"$": "3"
},
"GrupoProduto\_DESCRGRUPOPROD": {
"$": "REVENDA DE PRODUTO IMPORTADO"
},
"\_rmd": {
"CODPROD": {
"$": "{"decVlr":2,"decQtd":0,"controle":{"tipoContEst":"N","listaContEst":[""],"usaMascara":false}}",
"provider": "PRODUTORMP"
}
},
"DESCRPROD": {
"$": "AGUA TONICA "
},
"CODPROD": {
"$": "4"
},
"AliquotaIPI\_CODIPI": {
"$": "2"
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

Consulta efetuada com sucesso

400

Requisição inválida

500

Erro interno do servidor

Updated 7 months ago

---

Did this page help you?
