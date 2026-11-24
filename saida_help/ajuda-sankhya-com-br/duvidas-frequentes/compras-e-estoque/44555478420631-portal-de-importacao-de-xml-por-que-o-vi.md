---
id: "44555478420631"
titulo: "Portal de Importação de XML: por que o vínculo do produto é preenchido automaticamente?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44555478420631-Portal-de-Importa%C3%A7%C3%A3o-de-XML-por-que-o-v%C3%ADnculo-do-produto-%C3%A9-preenchido-automaticamente"
trilha: "Dúvidas Frequentes > Compras e Estoque"
atualizado_em: "2026-10-30T14:26:41Z"
rotulos: ["Artigo criado KCS", "Docs Eletrônicos - KCS", "KCS OUT_26"]
---

# Portal de Importação de XML: por que o vínculo do produto é preenchido automaticamente?

Ao importar uma nota fiscal pelo **Portal de Importação de XML** (Comercial » Rotinas » Portal de Importação de XML), o sistema pode preencher automaticamente o vínculo do produto, associando-o a um produto já cadastrado no Sankhya, mesmo sem intervenção do usuário.

Esse comportamento ocorre quando a parametrização de vínculo prioriza a referência do produto durante a importação.

#### **(1)**Por que o vínculo é preenchido sozinho

O sistema compara a referência informada no XML com o campo **Referência** do cadastro de produtos.

Quando o XML apresenta a informação **SEM GTIN** e existe um produto cadastrado no Sankhya com esse mesmo valor no campo Referência, o sistema interpreta que os dados correspondem ao mesmo produto e realiza o vínculo automaticamente.

Isso pode ocasionar associações indevidas entre os produtos da nota fiscal e os produtos cadastrados no sistema.

#### **(1)**Como evitar o vínculo automático indevido

Para evitar o vínculo automático incorreto, é necessário ajustar a referência no cadastro do produto:

**(1)** Acesse a tela **Produtos** (Configurações » Cadastros » Produtos).

**(2)** Localize o produto que está sendo vinculado incorretamente durante a importação.

**(3)** Verifique o campo **Referência**. Caso esteja preenchido com o valor SEM GTIN, remova essa informação ou substitua pelo EAN correto do produto, caso exista.

**(4)** Salve as alterações no cadastro.

**(5)** Acesse novamente o **Portal de Importação de XML** e realize uma nova importação do documento para validar o vínculo.

Após o ajuste, o sistema deixará de identificar indevidamente o produto pela referência SEM GTIN, evitando associações automáticas incorretas durante a importação de XML.

**CAUSA:**

Esse comportamento ocorre devido à parametrização de vínculo de produtos utilizada pelo Portal de Importação de XML, que prioriza a identificação pela referência do produto.
