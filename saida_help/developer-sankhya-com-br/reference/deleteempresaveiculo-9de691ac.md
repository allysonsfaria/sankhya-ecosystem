---
id: "https://developer.sankhya.com.br/reference/deleteempresaveiculo"
titulo: "Remover vínculo do veículo com uma empresa"
url: "https://developer.sankhya.com.br/reference/deleteempresaveiculo"
trilha: "Reference > Deleteempresaveiculo"
---

# Remover vínculo do veículo com uma empresa

delete

https://api.sankhya.com.br/v1/veiculos/{codigoVeiculo}/empresas/{codigoEmpresa}

Remove o vínculo do veículo com a empresa informada. Sem nenhum vínculo, o veículo volta a ficar disponível para todas as empresas. Este recurso depende de uma versão recente do módulo ERP Core; se o ambiente ainda não o tiver, a requisição responde 400 com `error.details` iniciando por `MODULO_ERPCORE_DESATUALIZADO`.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

200

Vínculo removido com sucesso.

400

Requisição inválida.

401

Não autorizado.

404

Vínculo não encontrado.

500

Erro interno do servidor.

Updated 18 days ago

---

Did this page help you?
