---
id: "43549269146775"
titulo: "Produtos não apresentados na importação de pedido no PDV Web"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43549269146775-Produtos-n%C3%A3o-apresentados-na-importa%C3%A7%C3%A3o-de-pedido-no-PDV-Web"
trilha: "Melhores Práticas > Varejo"
atualizado_em: "2026-11-16T19:23:30Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Varejo - KCS"]
---

# Produtos não apresentados na importação de pedido no PDV Web

Ao importar um pedido no **PDV Web**, acessando o **Portal de Caixa (Comercial > Consulta)**, pode ocorrer de alguns produtos não serem apresentados na grade de itens.

Esse comportamento ocorre quando o produto está configurado no cadastro com o campo **"Usado Como"**, localizado na tela **Produtos** (Configurações » Cadastros » Produtos), na sub-aba **"Geral"**, com uma opção diferente das aceitas pelo PDV Web.

### Solução:

**(1)**Acesse o **Cadastro de Produtos** (**Configurações > Cadastros > Produtos**) e localize o produto que não está sendo apresentado.

Na aba **Geral**, localize o campo **"Usado Como"** e verifique a configuração realizada.

Para que o produto seja apresentado no PDV Web, o campo Usado Como deve estar configurado como:

| Código | Descrição | Vende no PDV? |
| --- | --- | --- |
| R | Revenda | Sim |
| V | Venda (Fabricação Própria) | Sim |
| D | Revenda por fórmula | Sim |

**Importante:** Se o produto já estiver configurado corretamente e, mesmo assim, não aparecer no PDV Web, siga estas verificações:

- Consulte a tabela TGFITE utilizando o número único do pedido, via DBexplorer.
- Confira a classificação do campo Usado Como dos itens lançados no pedido.
- Verifique se a classificação dos itens está correta, conforme as opções permitidas.

### Causa

O PDV Web importa apenas produtos configurados corretamente no campo **"Usado Como"**, conforme as classificações mencionadas anteriormente. Produtos classificados como **Consumo**, por exemplo, não são apresentados na grade de itens do pedido importado.
