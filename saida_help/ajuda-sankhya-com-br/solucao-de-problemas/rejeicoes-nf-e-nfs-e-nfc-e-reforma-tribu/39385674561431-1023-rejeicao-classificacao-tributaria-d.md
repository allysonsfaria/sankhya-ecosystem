---
id: "39385674561431"
titulo: "[1023] Rejeição: Classificação Tributária do IBS/CBS informada inexistente [nItem: 999]"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39385674561431--1023-Rejei%C3%A7%C3%A3o-Classifica%C3%A7%C3%A3o-Tribut%C3%A1ria-do-IBS-CBS-informada-inexistente-nItem-999"
trilha: "Solução de Problemas > Rejeições: NF-e / NFS-e / NFC-e - Reforma tributária "
atualizado_em: "2026-11-06T17:09:39Z"
rotulos: ["Configuração", "NF-e", "SEFAZ", "Impostos", "Artigo criado KCS", "Alíquotas de CBS", "Alíquotas de IBS", "Docs Eletrônicos - KCS"]
---

# [1023] Rejeição: Classificação Tributária do IBS/CBS informada inexistente [nItem: 999]

[1023] Rejeição: Classificação Tributária do IBS/CBS informada inexistente [nItem: 999]

### SITUAÇÃO

Esta rejeição ocorre durante a transmissão da NF-e ou NFC-e quando o sistema identifica que o **"Código de Classificação Tributária (cClassTrib)"** do IBS/CBS informado no item do documento fiscal não existe na tabela oficial de classificações tributárias da Reforma Tributária.

### SOLUÇÃO

Para corrigir esta rejeição, siga os passos abaixo:

**(1)** Na **Central de Vendas**, identifique o item rejeitado por meio do número informado na mensagem de rejeição.

**(2)** Na grade de itens, selecione o produto identificado e, no botão **Outras Opções**, clique em **Consultar/Alterar dados dos Impostos do Item...**.

**(3)** Localize os impostos **IBS** e **CBS** e verifique o valor informado no campo **Código de Classificação Tributária**.

**(4)** Consulte a **Tabela de Classificação Tributária de IBS/CBS/Monofasia** vigente e confirme se o código informado existe e está válido.

**(5)** Certifique-se de que o **Código de Classificação Tributária (cClassTrib)** é compatível com o **CST do IBS/CBS** utilizado no documento.

**(6)** Caso identifique uma inconsistência, acesse a tela correspondente ao imposto que deverá ser ajustado:

- **Alíquotas de IBS** (Livros Fiscais » Cadastros » Alíquotas de IBS);
- **Alíquotas de CBS** (Livros Fiscais » Cadastros » Alíquotas de CBS).

**(7)** Localize o cadastro da alíquota e, na aba **Identificação**, ajuste o campo **Código de Classificação Tributária** conforme a tabela oficial vigente.

**(8)** Após realizar o ajuste, retorne à **Central de Vendas**, exclua o item da nota e realize um novo lançamento do produto para que a tributação seja recalculada.

**(9)** Gere novamente o lote da **NF-e** ou **NFC-e**.

### CAUSA

A rejeição ocorre porque o **"Código de Classificação Tributária (cClassTrib)"** informado no grupo de tributação do IBS/CBS não consta na tabela oficial de classificações tributárias estabelecida pela Reforma Tributária (Lei Complementar nº 214/2025). Isso pode acontecer por:

- Utilização de código desatualizado ou descontinuado;
- Código inexistente na tabela oficial de classificações;

A validação é realizada pela regra UB14-10, que verifica se o **"cClassTrib"** informado existe na tabela oficial antes de autorizar o documento fiscal.

Nota Técnica 2025.002 v.1.50

![Imagem 1: Nota Técnica 2025.002 v.1.50](https://ajuda.sankhya.com.br/hc/article_attachments/42427518543895)
