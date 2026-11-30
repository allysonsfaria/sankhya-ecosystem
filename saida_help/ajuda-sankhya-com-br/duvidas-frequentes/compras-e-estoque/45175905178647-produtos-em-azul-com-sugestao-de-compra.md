---
id: "45175905178647"
titulo: "Produtos em azul com Sugestão de Compra Giro Ajustado zerada na Análise de Giro"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175905178647-Produtos-em-azul-com-Sugest%C3%A3o-de-Compra-Giro-Ajustado-zerada-na-An%C3%A1lise-de-Giro"
trilha: "Dúvidas Frequentes > Compras e Estoque"
atualizado_em: "2026-11-24T21:35:28Z"
rotulos: ["Artigo criado KCS", "CVE - KCS"]
---

# Produtos em azul com Sugestão de Compra Giro Ajustado zerada na Análise de Giro

Por que produtos aparecem em azul com a legenda "Giro ajustado" e quantidade sugerida em 'Sugestão de Compra Giro Ajustado ' igual a zero?

Na **"Análise de Giro"** (Comercial » Rotinas » Análise de Giro), a cor azul indica que a sugestão de compra passou pelo **ajuste do estoque**. Esse ajuste mantém o estoque final dentro dos limites de mínimo e máximo. Se o estoque final projetado ultrapassa o **"Estoque Máximo"** cadastrado no produto, o sistema reduz a sugestão. Quando o **"Estoque Máximo"** está configurado como **0,00**, a redução anula toda a sugestão, e o produto fica azul com quantidade sugerida **zero**. Esse é o comportamento esperado do sistema.

### Como o sistema calcula o giro ajustado

O sistema calcula a sugestão ajustada em duas etapas consecutivas.

**(1)** **Estoque final estimado:** o sistema projeta o estoque futuro com a fórmula **Estoque atual + Pedidos de compra pendentes − Pedidos de venda pendentes + Sugestão de compra giro = Estoque final**.

- Exemplo: 0 (estoque) + 0 (pedidos de compra) − 0 (pedidos de venda) + 2 (sugestão de compra giro) = **2** (estoque final).

**(2)** **Ajuste pelo estoque máximo:** se o estoque final for maior que o **"Estoque Máximo"** do produto, o sistema aplica a fórmula **Sugestão de compra giro − (Estoque final − Estoque máximo) = Sugestão de compra giro ajustado**.

- Exemplo com **"Estoque Máximo"** igual a 0: 2 − (2 − 0) = **0** (sugestão ajustada).

Como o estoque final de 2 unidades excede o máximo de 0,00, o sistema zera a sugestão e marca o produto em azul.

### O que verificar quando a sugestão sai zerada

Confira o campo **"Estoque Máximo"** na aba **"Estoque"** da tela **"Produtos"** (Configurações » Cadastros » Produtos). Se ele estiver com 0,00 a sugestão de compra ajustada sempre será reduzida a zero. Após revisar o valor, selecione a matriz na **"Análise de Giro"** e clique em **"Processar Matriz"** para atualizar a sugestão.
