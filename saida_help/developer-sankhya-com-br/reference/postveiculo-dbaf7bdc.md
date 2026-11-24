---
id: "https://developer.sankhya.com.br/reference/postveiculo"
titulo: "Incluir veículo"
url: "https://developer.sankhya.com.br/reference/postveiculo"
trilha: "Reference > Postveiculo"
---

# Incluir veículo

post

https://api.sankhya.com.br/v1/veiculos

Inclui um veículo e, opcionalmente, vincula as empresas informadas em `empresas`. O veículo é identificado pela placa: se já existir um veículo com a placa informada, ele é reaproveitado, então reenviar a mesma requisição não duplica o cadastro. O envio de `empresas` depende de uma versão recente do módulo ERP Core; se o ambiente ainda não a tiver, a requisição responde 400 com `error.details` iniciando por `MODULO_ERPCORE_DESATUALIZADO`.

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

Updated 12 days ago

---

Did this page help you?
