---
id: "https://developer.sankhya.com.br/reference/addpedidostoordemcarga"
titulo: "Adicionar Pedidos à Ordem de Carga (Lista)"
url: "https://developer.sankhya.com.br/reference/addpedidostoordemcarga"
trilha: "Reference > Addpedidostoordemcarga"
---

# Adicionar Pedidos à Ordem de Carga (Lista)

put

https://api.sankhya.com.br/v1/logistica/empresas/{codigoEmpresa}/ordens-carga/{codigoOrdemCarga}/pedidos/{codigoPedido}

Adiciona um pedido a uma Ordem de Carga existente.

**Regras para atualização de ordem de carga no pedido:**

- A Ordem de Carga deve estar com a situação Aberta.
- O pedido não pode estar totalmente faturado.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

201

Todos os pedidos foram adicionados com sucesso.

400

O pedido não pôde ser processado devido a dados inválidos ou violação das regras de negócio.

404

Ordem de Carga ou Empresa não encontrada.

Updated 7 months ago

---

Did this page help you?
