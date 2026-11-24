---
id: "44850334704791"
titulo: "Como fazer o vencimento respeitar o dia da semana fixo definido no parceiro"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850334704791-Como-fazer-o-vencimento-respeitar-o-dia-da-semana-fixo-definido-no-parceiro"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-24T13:52:41Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Como fazer o vencimento respeitar o dia da semana fixo definido no parceiro

Como fazer o sistema ajustar o vencimento para um dia da semana fixo, como a sexta-feira?

Quando o parceiro tem um dia da semana fixo para pagamento (por exemplo, sexta-feira) e o prazo vem do tipo de negociação, o sistema pode **calcular o prazo, mas não ajustar o vencimento para o dia da semana definido**. Nesse caso, o vencimento cai em outro dia, mesmo com o campo preenchido no cadastro do parceiro.

Para o sistema transferir o vencimento para o dia fixo configurado no parceiro, é necessário **habilitar o parâmetro "USARDIAFIXOVCT"**. Siga os passos:

**(1)** No tipo de negociação (Comercial » Arquivo » Cadastros » Tipos de Negociação), confira se o prazo da parcela está configurado conforme a condição desejada (por exemplo, 70 dias).

**(2)** No cadastro do parceiro (Configurações » Cadastros » Parceiros), na aba **"Crédito"**, informe o dia da semana desejado (por exemplo, sexta-feira) no campo **"Dia da Semana para Pagamento"**.

**(3)** Na tela **"Preferências"** (Configurações » Avançado » Preferências), habilite o parâmetro **"USARDIAFIXOVCT"**.

**(4)** Realize novamente o cálculo dos vencimentos e confira se a data gerada corresponde ao dia da semana fixo definido no parceiro.

Após a ativação do parâmetro, o cálculo dos vencimentos passa a considerar corretamente o dia da semana configurado.

**Exemplo:** parceiro com **"Dia da semana para pagamento"** = Sexta-feira e tipo de negociação de 21 dias. Com negociação em 22/11/2026, o prazo cairia em 13/12/2026 (domingo); com o parâmetro **"USARDIAFIXOVCT"** habilitado, o vencimento da parcela foi gerado em **18/12/2026 (sexta-feira)**.

![Imagem 1: Exemplo: parceiro com "Dia da semana para pagamento" = Sexta-feira e tipo de negociação de 21 dias. Com negociação em…](https://ajuda.sankhya.com.br/hc/article_attachments/45221636422679)

### Outros parâmetros que influenciam o cálculo

Revise os parâmetros de vencimento quando a data continuar incorreta.

Se, mesmo com o **"USARDIAFIXOVCT"** habilitado, o vencimento não sair como esperado, **revise os demais parâmetros que influenciam o cálculo da data de vencimento** na tela **"Preferências"**. Dois exemplos:

- **"TRANSFVENC"**: transfere o vencimento para o próximo dia útil quando ele cai em fim de semana ou feriado.
- **"DTCALCVENC"**: define a data base usada para calcular o vencimento (por exemplo, negociação ou faturamento).
- "**POSVENCDIAFIX**" (Posterga vencimento com dia fixo): define se o vencimento é levado para o próximo dia fixo configurado.
- "**CALDIAFIXOVCT**" (Altera cálculo de vencimento para dias fixos): usado nos **dias fixos do mês** (Dia 1 a Dia 6 da aba "Crédito"). Para o dia da semana, apenas o "USARDIAFIXOVCT" é necessário.

### Artigo relacionado

[Como configurar para trabalhar com Vencimento Fixo para Dia de Pagamento?](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044519893)
