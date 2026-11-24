---
id: "https://developer.sankhya.com.br/reference/atualizarmanifestotransporte"
titulo: "Atualizar um Manifesto de Transporte existente"
url: "https://developer.sankhya.com.br/reference/atualizarmanifestotransporte"
trilha: "Reference > Atualizarmanifestotransporte"
---

# Atualizar um Manifesto de Transporte existente

put

https://api.sankhya.com.br/v1/logistica/manifestos-transporte/{codigoViagem}

Atualiza somente os blocos enviados:

- `codigoEmpresa`: permitido apenas enquanto a viagem não tem documentos.
- `codigoRoteirizador`: código da viagem no roteirizador; `""` limpa o campo, `null` é ignorado.
- `codigoTransportadora` e `dataPrevistaSaida`: `""` limpa o campo, `null` é ignorado.
- `veiculo`: substitui os quatro veículos. Campos omitidos ou nulos ficam vazios.
- `motoristas`: substitui a lista de motoristas, com o principal. Uma lista vazia remove todos.
- `ufsPercurso`: substitui as UFs de percurso dos manifestos de cada UF de entrega informada.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

#

#

#

Updated 12 days ago

---

Did this page help you?
