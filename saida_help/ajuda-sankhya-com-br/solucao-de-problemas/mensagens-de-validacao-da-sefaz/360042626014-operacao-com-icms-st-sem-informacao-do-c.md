---
id: "360042626014"
titulo: "Operação com ICMS-ST sem informação do CEST.(NT2015/003)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360042626014-Opera%C3%A7%C3%A3o-com-ICMS-ST-sem-informa%C3%A7%C3%A3o-do-CEST-NT2015-003"
trilha: "Solução de Problemas > Mensagens de validação da SEFAZ"
atualizado_em: "2026-10-23T18:57:19Z"
rotulos: ["ERRONF", "#PUBLIFER", "Configuração", "NF-e", "SEFAZ", "ICMS", "Impostos", "806", "Falta de Informação do CEST em ICMS-ST", "Artigo atualizado KCS", "Docs Eletrônicos - KCS", "CEST"]
---

# Operação com ICMS-ST sem informação do CEST.(NT2015/003)

### SITUAÇÃO:

Esta rejeição ocorre ao tentar gerar o lote de NF-e quando o produto possui operação com Substituição Tributária (ICMS-ST), mas o campo **"Código Especificador da Substituição Tributária (CEST)"** não está preenchido no cadastro do produto ou não foi atualizado na nota fiscal.

### SOLUÇÃO:

Para resolver a rejeição 806, siga os passos abaixo:

**(1)**  Verifique a preferência **"UFNFESEMCEST"** (Configurações >> Preferências). Se o seu estado estiver informado neste parâmetro, remova-o e salve a preferência. Esta configuração impede a geração do CEST no XML da NF-e.

**(2)**  Acesse o cadastro de **"Produtos"** (Configurações >> Cadastros >> Produtos) e localize o produto que está apresentando a rejeição.

**(3)**  Na aba **"Impostos"**, preencha o campo **"Código Especificador ST (CEST)"** com o código correto conforme a tabela oficial da SEFAZ. Se a empresa utiliza **"Impostos por Empresa"**, acesse a aba **"Impostos/Informações por Empresa"** e verifique o preenchimento do campo **"Código Especificador ST"**.

**(4)**  Na mesma aba **"Impostos"**, verifique se o campo **"Tipo de Substituição"** está como **"Revenda com Substituição Tributária (ST na Compra)"**, caso a ST tenha sido realizada na compra.

**(5)**  Após os ajustes, remova o item da nota e insira-o novamente ou refature o pedido para atualizar a informação. Gere o lote da NF-e novamente.

### OBSERVAÇÕES E CONFIGURAÇÃO DE TELA:

- Se não localizar o campo, acesse **"Configuração de Tela"** (Configurações >> Configurações >> Configuração de Tela), pesquise por **"Cód"**, localize **"Código Especificador ST"** e adicione-o aos **"Campos Selecionados"**.
- Consulte a tabela oficial da SEFAZ em: <https://www.codigocest.com.br/> ou solicite apoio da sua contabilidade.
- Confira a [Nota Técnica 2015/003](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=pLuHNFf7xvE=).

### CAUSA:

A rejeição ocorre quando a operação possui ICMS-ST (listados abaixo) mas o CEST não foi declarado no XML. O sistema exige o preenchimento no cadastro do produto.

| **CST** | **DESCRIÇÃO** |
| --- | --- |
| 10 | Tributada com cobrança de ICMS por substituição tributária. |
| 30 | Isenta ou não tributada com cobrança de ICMS por substituição tributária. |
| 60 | ICMS cobrado anteriormente por substituição tributária. |
| 70 | Com redução de base de cálculo e cobrança de ICMS por substituição tributária. |
| 90 | Outros, desde que com a **"TAG vICMSST"**. |

Para optantes pelo **"Simples Nacional"**, a rejeição ocorre com os CSOSN: 201, 202, 203, 500 e 900 (com **"TAG vICMSST"**).
