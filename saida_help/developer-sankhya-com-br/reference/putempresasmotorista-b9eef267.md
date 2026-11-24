---
id: "https://developer.sankhya.com.br/reference/putempresasmotorista"
titulo: "Definir empresas vinculadas ao motorista"
url: "https://developer.sankhya.com.br/reference/putempresasmotorista"
trilha: "Reference > Putempresasmotorista"
---

# Definir empresas vinculadas ao motorista

put

https://api.sankhya.com.br/v1/parceiros/motoristas/{codigoMotorista}/empresas

Substitui os vínculos do motorista pela lista informada. Uma lista vazia remove todos os vínculos, deixando o motorista disponível para todas as empresas. Cada empresa precisa existir; se alguma for inválida, nada é gravado. Este recurso depende de uma versão recente do módulo ERP Core; se o ambiente ainda não o tiver, a requisição responde 400 com `error.details` iniciando por `MODULO_ERPCORE_DESATUALIZADO`.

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
