---
id: "30451087647127"
titulo: "Venda Mais TradeMaster · Devolução da NF-e"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/30451087647127-Venda-Mais-TradeMaster-Devolu%C3%A7%C3%A3o-da-NF-e"
trilha: "Manual do Produto > Financeiro e Patrimônio > Sankhya Finance > Venda Mais > Venda Mais - TradeMaster"
atualizado_em: "2026-10-29T14:58:45Z"
rotulos: ["NF-e", "SEFAZ", "Crédito", "Financeiro", "Devolução", "Configurações Venda Mais", "Venda Mais", "Status Venda Mais"]
---

# Venda Mais TradeMaster · Devolução da NF-e

> **Importante:** este processo faz parte do [Venda Mais com a TradeMaster](https://ajuda.sankhya.com.br/hc/pt-br/articles/15769219612951) e vale somente para as empresas que já utilizam esse parceiro. As novas contratações do Venda Mais são feitas com a CashU: acesse [Processo Venda Mais com a CashU](https://ajuda.sankhya.com.br/hc/pt-br/articles/44602184058647).

Se uma **venda negociada pelo Venda Mais** for devolvida, o sistema comunica a devolução ao parceiro de crédito garantindo que não haja cobranças indevidas. Esse comportamento varia conforme o **tipo de emissão**:

- **emissão de terceiros:** se campo **NF-e** do cadastro da TOP estiver como **Convencional**, **Terceiros** ou **Import.Doc**., a devolução será enviada para o parceiro de crédito quando a nota de devolução for **confirmada** e **não** dependerá de aprovação junto à SEFAZ;

**Importante:** a devolução de terceiros ao parceiro de crédito será contemplada a partir da **versão 4.35**.

- **emissão própria:** se campo **NF-e** do cadastro da TOP estiver configurado como **Normal** ou **Devolução**, a devolução será enviada para o parceiro de crédito após a aprovação na SEFAZ;
- **ajuste ou complementar:** se campo **NF-e** do cadastro da TOP estiver igual a **Ajuste** ou **Complementar**, a nota **não será enviada** ao parceiro de crédito.

O status da devolução pode ser acompanhado pelo campo **Status Venda Mais**.

![Imagem 1: O status da devolução pode ser acompanhado pelo campo Status Venda Mais .](https://ajuda.sankhya.com.br/hc/article_attachments/30474798019479)

O status **Devolução pendente de envio** será apresentado por alguns instantes, até que a comunicação com o parceiro de crédito seja efetivada. Sendo a devolução **aceita** pelo parceiro de crédito, o **Status Venda Mais** será atualizado para **Devolução aprovada**. Caso **não** seja aceito, o status será **Falha no envio da devolução**.

Com o retorno da **Devolução Aprovada**, os títulos de despesa relacionados à devolução serão renegociados automaticamente, assim como acontece nas vendas, transferindo a titularidade para o parceiro de crédito.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/30451087647127-Venda-Mais-TradeMaster-Devolu%C3%A7%C3%A3o-da-NF-e#top)
