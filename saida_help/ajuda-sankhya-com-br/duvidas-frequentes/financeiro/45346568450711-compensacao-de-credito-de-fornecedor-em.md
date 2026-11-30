---
id: "45346568450711"
titulo: "Compensação de crédito de fornecedor em compra a prazo redistribui o valor das parcelas proporcionalmente"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45346568450711-Compensa%C3%A7%C3%A3o-de-cr%C3%A9dito-de-fornecedor-em-compra-a-prazo-redistribui-o-valor-das-parcelas-proporcionalmente"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:55:20Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Compensação de crédito de fornecedor em compra a prazo redistribui o valor das parcelas proporcionalmente

Por que a compensação gera parcelas adicionais em vez de abater a parcela específica?

Na confirmação da nota de compra a prazo, o sistema **não abate o crédito diretamente na parcela lançada para ele**. Ele desconta o crédito do valor total da nota e **redistribui o saldo restante entre as parcelas**, mantendo o peso (percentual) que cada uma tinha sobre o total. Por isso, a parcela do crédito é baixada e surgem novos títulos com valores diferentes dos lançados.

**Exemplo do cenário:** uma nota de compra de **R$ 375,00**, com tipo de negociação a prazo em 2x e crédito de adiantamento do fornecedor de **R$ 50,00**.

- Parcela 1 (entrada, referente ao crédito): R$ 50,00.
- Parcela 2 (boleto): R$ 325,00.
- Resultado após a confirmação: o crédito de R$ 50,00 é baixado e são gerados dois títulos, de **R$ 43,33** e de **R$ 281,67**.

### Como o sistema calcula a compensação

O abatimento segue a proporção de cada parcela no total.

Na confirmação, a regra de compensação calcula quanto cada parcela representa do valor total da nota (R$ 375,00):

- **Parcela 1 (entrada):** R$ 50,00 ÷ R$ 375,00 = **13,33%**.
- **Parcela 2 (boleto):** R$ 325,00 ÷ R$ 375,00 = **86,67%**.

Ao abater os **R$ 50,00** do crédito, restam **R$ 325,00**. Os percentuais acima são aplicados sobre esse saldo:

- **Entrada:** R$ 325,00 × 13,33% = **R$ 43,33** (abatimento de apenas R$ 6,67).
- **Boleto:** R$ 325,00 × 86,67% = **R$ 281,67**.

### Por que a edição manual das parcelas altera o resultado

A divisão de 50% vale só na geração automática das parcelas.

A configuração de divisão em **50% do tipo 18** é aplicada **somente no momento em que o sistema gera as parcelas automaticamente**. No cenário analisado, a nota foi gerada com duas parcelas de **R$ 187,50**. Depois, os valores foram editados manualmente para **R$ 50,00** e **R$ 325,00**, e a edição **descaracterizou a regra automática de 50%**.

Após a edição, a primeira parcela passou a representar só 13,33% da nota, e o abatimento nela foi menor. Se os valores originais não tivessem sido alterados, a proporção de 50/50 teria sido mantida e as duas parcelas ficariam em **R$ 162,50**.

Exemplo com a divisão de 50% mantida: nota de R$ 375,00 e crédito do fornecedor de R$ 50,00. Na aba **"Financeiro"** da nota, as duas parcelas passam a R$ 162,50 cada (destaque em vermelho) e os títulos de compensação do crédito são gerados já baixados (destaque em azul).

![Prévia da imagem](https://ajuda.sankhya.com.br/hc/article_attachments/45411610580759)

### Como evitar o rateio inesperado

Preserve os valores gerados pelo sistema antes de confirmar a nota.

**Qualquer ajuste manual nos valores das parcelas altera o peso de cada título** no rateio automático da compensação. Se a compensação precisa seguir a proporção definida no tipo de negociação, **não edite manualmente os valores das parcelas** antes de confirmar a nota.

Se o seu processo exige abater o crédito em uma parcela específica, envie uma **sugestão de melhoria** pela Comunidade Sankhya, na seção de sugestões (https://community.sankhya.com.br/sugestoes).
Ou ainda, poderá utilizar a compensação manual, através da rotina [**Compensação Financeira**](https://ajuda.sankhya.com.br/hc/pt-br/articles/32420764417559-Compensa%C3%A7%C3%A3o-Financeira).

### Pré-requisitos para a compensação na confirmação da nota

A compensação automática do crédito do fornecedor só ocorre com as configurações abaixo.

Na tela **"Preferências"** (Configurações » Avançado » Preferências), verifique os parâmetros:

- **"COMPENSADEBFOR"** (Compensar débito do fornecedor automaticamente): deve estar ligado para que o crédito seja compensado na confirmação da nota.
- **"TIPTITDEBFOR"** (Tipo de título para compensação de Débito): o título de crédito do fornecedor precisa estar com o tipo de título informado neste parâmetro. Títulos com outro tipo de título não são considerados na compensação.
- **"AVISARDEBFOR"** (Avisar que o fornecedor possui Débito?): quando ligado, o sistema exibe na confirmação a mensagem "Esse fornecedor possui um débito de R$ XX".

Parâmetro "COMPENSADEBFOR" ligado na tela "Preferências":

![Prévia da imagem](https://ajuda.sankhya.com.br/hc/article_attachments/45411610581655)

Para mais detalhes sobre a rotina, consulte o artigo [Compensação de Crédito ou Débito em Compra ou Venda](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044601914).
