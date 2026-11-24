---
id: "https://developer.sankhya.com.br/reference/postempresasveiculo"
titulo: "Vincular empresas ao veículo"
url: "https://developer.sankhya.com.br/reference/postempresasveiculo"
trilha: "Reference > Postempresasveiculo"
---

# Vincular empresas ao veículo

post

https://api.sankhya.com.br/v1/veiculos/{codigoVeiculo}/empresas

Adiciona vínculos do veículo com as empresas informadas. Os vínculos existentes são mantidos; para remover um vínculo, use o DELETE. Um registro sem vínculo com empresa fica disponível para todas as empresas; com ao menos um vínculo, vale apenas para as empresas vinculadas. Este recurso depende de uma versão recente do módulo ERP Core; se o ambiente ainda não o tiver, a requisição responde 400 com `error.details` iniciando por `MODULO_ERPCORE_DESATUALIZADO`.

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

404

Veículo não encontrado.

500

Erro interno do servidor.

Updated 12 days ago

---

Did this page help you?
