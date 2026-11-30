---
id: "44850500275223"
titulo: "Como lançar um pedido de compra com adiantamento e demais parcelas confirmadas só na entrada da nota"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850500275223-Como-lan%C3%A7ar-um-pedido-de-compra-com-adiantamento-e-demais-parcelas-confirmadas-s%C3%B3-na-entrada-da-nota"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:25:56Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Como lançar um pedido de compra com adiantamento e demais parcelas confirmadas só na entrada da nota

É possível parametrizar um pedido de compra com uma parcela de adiantamento real confirmada e as demais aguardando a entrada da nota?

Atualmente, **não é possível** fazer essa amarração diretamente nos portais. Ou seja, não há parametrização que registre uma parcela do pedido como **real confirmada** e mantenha as demais aguardando a entrada da nota. Para atender esse cenário, utilize uma das alternativas abaixo.

### Alternativa 1: rotina de Adiantamento/Empréstimo

Registre o adiantamento e compense os títulos depois.

Utilize a rotina de **"Adiantamento/Empréstimo"** (Configurações » Rotinas » Adiantamento/Empréstimo) para registrar o adiantamento ao fornecedor e, na sequência, faça as compensações:

- O **título de despesa** é baixado com o valor do adiantamento realizado.
- Quando a nota de compra for lançada, compense o título de receita gerado pelo adiantamento com o título de despesa da nota. O título da nota é desdobrado: a parte compensada é baixada e o saldo permanece em aberto, com o mesmo vencimento.

A compensação é feita na tela **"Compensação Financeira"** (Financeiro » Rotinas » Compensação Financeira): filtre o parceiro, selecione o título de despesa da nota e o título de receita do adiantamento e clique em **"Acertar"**.

Para mais detalhes, consulte o artigo [Como realizar adiantamento e empréstimos a fornecedores](https://ajuda.sankhya.com.br/hc/pt-br/articles/37728648375447).

### Alternativa 2: Compensação de Crédito/Débito do parceiro

Compense o valor no momento da confirmação da nota.

Utilize a **"Compensação de Crédito/Débito"** do parceiro, que permite realizar a compensação no momento da confirmação da nota de compra.

Para mais detalhes, consulte o artigo [Compensação de Crédito ou Débito em Compra ou Venda](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044601914).
