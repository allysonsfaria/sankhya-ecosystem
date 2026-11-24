---
id: "https://developer.sankhya.com.br/reference/postnfe"
titulo: "Inclusão de Nota Fiscal Completa"
url: "https://developer.sankhya.com.br/reference/postnfe"
trilha: "Reference > Postnfe"
---

# Inclusão de Nota Fiscal Completa

post

https://api.sankhya.com.br/v1/vendas/nfe

Importa uma NF-e própria (modelo 55) já autorizada externamente (ex.: Magis5, Mercado Livre Full), gravando diretamente Cabeçalho, Itens, Financeiro e, opcionalmente, o XML autorizado.

Restrições importantes desta operação:

- **Sem transmissão à SEFAZ e sem recálculo de impostos** — os valores fiscais informados no payload são gravados como enviados.
- **Sem validação de saldo de estoque** — o estoque é movimentado conforme a Tipo de Operação informada.
- **Somente NF-e aprovada** (`statusNFe = "A"`) pode ser importada.
- A `chaveNFe` não pode já existir em uma nota ativa nem em uma nota cancelada — chaves duplicadas são rejeitadas.
- O somatório de `valorParcela` em `financeiros` deve fechar com `valorNota` (tolerância de 0,01).
- Em `financeiros`, apenas os campos `tipoPagamento`, `dataVencimento`, `valorParcela` e `cartao` são processados por este endpoint; `cheque` e `idTransacao` são reservados para consulta (GET) e não são persistidos aqui.
- Os totais do objeto `reformaTributaria` (IBS/CBS/IS) são calculados automaticamente a partir dos impostos informados em `itens[].impostos[]` — não é necessário (nem persistido) enviá-los no cabeçalho.
- **Sem validação do XML enviado** — a API não valida chave de acesso, `cStat`, assinatura ou qualquer outro conteúdo do XML; apenas grava o XML recebido e, quando presente, extrai o protocolo de autorização (`protNFe`).

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

#

401

Não autorizado.

#

500

Erro interno.

Updated about 1 month ago

---

Did this page help you?
