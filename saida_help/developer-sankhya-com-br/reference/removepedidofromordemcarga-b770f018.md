---
id: "https://developer.sankhya.com.br/reference/removepedidofromordemcarga"
titulo: "Remover Pedido Específico da Ordem de Carga"
url: "https://developer.sankhya.com.br/reference/removepedidofromordemcarga"
trilha: "Reference > Removepedidofromordemcarga"
---

# Remover Pedido Específico da Ordem de Carga

put

https://api.sankhya.com.br/v1/logistica/empresas/{codigoEmpresa}/ordens-carga/{codigoOrdemCarga}/pedidos/{codigoPedido}/delete

Remove um único pedido de uma Ordem de Carga existente, identificado pelo `codigoPedido` no path.

**Regras para atualização de ordem de carga no pedido:**

- A Ordem de Carga deve estar com a situação Aberta.
- O pedido deve estar confirmado e não faturado totalmente.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

204

Pedido removido com sucesso.

400

O pedido não pôde ser removido devido a violação das regras de negócio.

404

Ordem de Carga, Empresa ou Pedido não encontrado.

Updated 7 months ago

---

Did this page help you?
