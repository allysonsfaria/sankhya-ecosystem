---
id: "44951257625367"
titulo: "WMS_E00556: ''Não foram encontradas informações de estoque no endereço'' para geração da nota de ajuste. Verifique!"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44951257625367-WMS-E00556-N%C3%A3o-foram-encontradas-informa%C3%A7%C3%B5es-de-estoque-no-endere%C3%A7o-para-gera%C3%A7%C3%A3o-da-nota-de-ajuste-Verifique"
trilha: "Solução de Problemas > WMS"
atualizado_em: "2026-11-11T16:57:19Z"
rotulos: ["Consulta de estoque", "WMS - KCS", "Consulta de Estoque com Ocorrências", "produtos Kit"]
---

# WMS_E00556: ''Não foram encontradas informações de estoque no endereço'' para geração da nota de ajuste. Verifique!

**MENSAGEM**

WMS\_E00556: "Não foram encontradas informações de estoque no endereço ' ' para geração da nota de ajuste. Verifique!"

**SITUAÇÃO**

Ao gerar uma nota de ajuste para um produto do tipo Kit na tela **''Consulta de Estoque com Ocorrências''** (WMS » Consultas » Consulta Estoque com Ocorrências).

**SOLUÇÃO**

Evite a utilização de produtos Kit nos processos WMS e, quando necessário, realize os ajustes ou movimentações manualmente, fora dos fluxos automáticos.

**CAUSA**

O WMS não está preparado para trabalhar com produtos do tipo Kit, pois não contempla as regras de composição e separação dos Kits em seus componentes, processo realizado pelo core/Comercial.

Com isso, podem ocorrer inconsistências nos processos que envolvem esses produtos. Isso acontece porque o WMS considera o produto original, enquanto o sistema pode passar a considerar seus componentes nas etapas seguintes.

Essa limitação não afeta apenas a Consulta de Estoque com Ocorrências, podendo impactar outros processos do WMS.
