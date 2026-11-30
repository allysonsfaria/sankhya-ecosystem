---
id: "https://developer.sankhya.com.br/reference/getempresasmotorista"
titulo: "Consultar empresas vinculadas ao motorista"
url: "https://developer.sankhya.com.br/reference/getempresasmotorista"
trilha: "Reference > Getempresasmotorista"
---

# Consultar empresas vinculadas ao motorista

get

https://api.sankhya.com.br/v1/parceiros/motoristas/{codigoMotorista}/empresas

Retorna as empresas vinculadas ao motorista. Uma lista vazia indica que o motorista está disponível para todas as empresas. Este recurso depende de uma versão recente do módulo ERP Core; se o ambiente ainda não o tiver, a requisição responde 400 com `error.details` iniciando por `MODULO_ERPCORE_DESATUALIZADO`.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

400

Requisição inválida.

401

Não autorizado.

500

Erro interno do servidor.

Updated 18 days ago

---

Did this page help you?
