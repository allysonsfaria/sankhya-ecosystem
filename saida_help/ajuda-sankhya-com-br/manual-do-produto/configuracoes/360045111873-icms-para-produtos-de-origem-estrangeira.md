---
id: "360045111873"
titulo: "ICMS para produtos de Origem Estrangeira"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360045111873-ICMS-para-produtos-de-Origem-Estrangeira"
trilha: "Manual do Produto > Configurações e Cadastros > Configurações"
atualizado_em: "2026-11-16T12:33:26Z"
rotulos: ["Produtos", "Configuração", "NF-e", "Origem", "SEFAZ", "ICMS", "Impostos", "ALIQPRODESTRAN", "Estrangeira", "ICMS para produtos de Origem Estrangeira manual", "Configuração de Alíquota de ICMS para Produtos de Origem Estrangeira"]
---

# ICMS para produtos de Origem Estrangeira

Nos lançamentos referentes a Pedidos de Venda, Pedidos de Compra, Notas de Venda ou Notas de Compra, quando os produtos negociados para fora do estado são de origem estrangeira, a alíquota de ICMS utilizada é de 4%. Salvo algumas exceções, esta é uma regra tributária, que é inclusive validada pela SEFAZ na emissão da NF-e. As configurações abaixo visam permitir que essa alíquota de ICMS possa ser configurada sem a necessidade de cadastro de várias exceções.

O Sankhya Om substitui a alíquota de ICMS padrão por uma alíquota de origem estrangeira em operações específicas. Para que essa substituição ocorra, as regras abaixo são validadas em cascata.

## Pré-requisitos do produto

Para que o Sankhya Om avalie as regras de origem estrangeira, o produto precisa estar classificado com uma origem internacional.

- No [Cadastro de Produtos](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045112113-Produtos-), aba [Geral](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045112113-Produtos-#abageral), preencha o campo **Origem do Produto** com a opção `1`, `2`, `3` ou `8`.

| **ℹ️ Nota**  Confira também a aba **Impostos › Informações por empresa** do Cadastro de Produtos. Se o campo **Origem do Produto** estiver preenchido ali para a empresa, o Sankhya Om considera essa origem no lugar da informada na aba **Geral**. |
| --- |

## Ordem de busca da alíquota

Quando a operação exige a alíquota de origem estrangeira, o Sankhya Om busca o percentual nesta ordem:

1. O campo **Alíquota p/ Origem Estrangeira** da regra encontrada no cadastro de [Alíquotas de ICMS](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044602934-Al%C3%ADquotas-de-ICMS), aba [Geral](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044602934-Al%C3%ADquotas-de-ICMS#abageral).
2. Se esse campo estiver vazio, o parâmetro **Alíquota Padrão Produto de Origem Estrangeira** (`ALIQPRODESTRAN`).
3. Se o parâmetro estiver nulo, o campo **Alíquota** da aba **Geral** do cadastro de Alíquotas de ICMS, que é a alíquota padrão.

| **⚠️ Atenção**  Se o campo **Alíquota p/ Origem Estrangeira** ou o parâmetro `ALIQPRODESTRAN` estiver preenchido com o valor exato `0` (zero), o Sankhya Om considera a alíquota estrangeira zerada. O ICMS da operação é calculado com a alíquota padrão da nota, desconsiderando as configurações de origem estrangeira. |
| --- |

![Campo Alíquota p/ Origem Estrangeira na aba Geral do cadastro de Alíquotas de ICMS](https://ajuda.sankhya.com.br/hc/article_attachments/360068421673)

## Condições de aplicação

O Sankhya Om aplica a alíquota de origem estrangeira sempre que a nota atende aos pré-requisitos do produto e a pelo menos uma das três condições abaixo.

### Condição 1: regime TTS interestadual

- A marcação **Calcular ICMS Regime TTS E-Commerce Vinculado?** está marcada.
- A operação é interestadual.
- O Código de Situação Tributária (CST) do item é `00`, `10`, `20`, `30`, `40`, `41`, `50`, `60`, `70` ou `90`.
- O Código Fiscal de Operações e Prestações (CFOP) da nota não está na lista de exceções.

### Condição 2: regime TTS por faixa de CFOP

- O CST do item é `00`, `10`, `20`, `30`, `40`, `41`, `50`, `60`, `70` ou `90`.
- A operação atende a uma destas combinações:
  - Marcação **Calcular ICMS Regime TTS E-Commerce Vinculado?** marcada: CFOP entre 5000 e 7000, fora da lista de exceções.
  - Marcação **Calcular ICMS Regime TTS E-Commerce Vinculado?** desmarcada: CFOP entre 6000 e 7000, fora da lista de exceções.

### Condição 3: pedidos com origem estrangeira

- O [Tipo de Operação (TOP)](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114-Tipos-de-Opera%C3%A7%C3%A3o-TOP) utilizado é de Pedido de Venda ou Pedido de Compra (tipo de movimento `P` ou `O`).
- A operação é interestadual, ou seja, a UF de origem é diferente da UF de destino.
- A marcação **Calcular ICMS de Origem Estrangeira**, na aba [Impostos](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114-Tipos-de-Opera%C3%A7%C3%A3o-TOP#abaimpostos) da TOP, está marcada.

| **ℹ️ Nota**  Nas condições 1 e 2, o Sankhya Om não aplica a alíquota de origem estrangeira se a nota usar um destes CFOPs: 1664, 1665, 1902, 1903, 1906, 1907, 1909, 1913, 1916, 1925, 2664, 2665, 2902, 2903, 2907, 2909, 2913, 2916, 2925, 5664, 5665, 5902, 5903, 5906, 5907, 5909, 5913, 5916, 5925, 6664, 6665, 6902, 6903, 6909, 6913 ou 6925. |
| --- |
