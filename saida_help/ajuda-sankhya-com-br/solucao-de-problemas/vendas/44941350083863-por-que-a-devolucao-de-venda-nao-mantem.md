---
id: "44941350083863"
titulo: "Por que a devolução de venda não mantém o vencimento da venda e recalcula pelo prazo?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941350083863-Por-que-a-devolu%C3%A7%C3%A3o-de-venda-n%C3%A3o-mant%C3%A9m-o-vencimento-da-venda-e-recalcula-pelo-prazo"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-19T17:53:11Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que a devolução de venda não mantém o vencimento da venda e recalcula pelo prazo?

Nos casos em que o vencimento da venda foi **informado manualmente** no pedido ou na nota, **definido pelo cadastro do parceiro** ou configurado no campo **"Vencto fixo"**, localizado na aba **"Parcelas"** da tela **"Tipos de Negociação"** (Comercial » Arquivo » Cadastros » Tipos de Negociação), o título da venda é gerado com essa data. Entretanto, ao realizar a devolução dessa venda, o título financeiro pode apresentar um vencimento diferente do original, calculado pelas regras de recálculo da operação (como o prazo do tipo de negociação), em vez de manter a data utilizada na venda.

**Exemplo:** tipo de negociação com prazo de 30 dias e vencimento fixo em 20/01/2027. A venda lançada em 12/11/2026 gera o título com vencimento em **20/01/2027**. A devolução dessa venda gera o título com vencimento em **12/12/2026** (data da devolução + 30 dias). O mesmo acontece quando o vencimento da venda é alterado manualmente: um título informado com vencimento em 25/01/2027 gera, na devolução, um título com vencimento em 12/12/2026.

### Quando o comportamento ocorre

Quando o vencimento da venda foi **informado manualmente** ou veio do **"Vencto fixo"** do tipo de negociação, o vencimento é recalculado na devolução se as duas condições abaixo acontecerem ao mesmo tempo:

- O parâmetro **"Usa Tipo de alteração da Data de Vencimento (TOP) - HABTIPALTDTVENC"**, na tela "Preferências" (Configurações » Avançado » Preferências), está **ligado**;
- Na TOP de devolução, aba **"Financeiro"**, o campo **"Tipo de Alteração da Data de Vencimento"** está como **"Recalcular"**.

Com o parâmetro desligado, o sistema não considera esse campo da TOP e se comporta como na opção "Manter".

Quando o vencimento da venda veio dos **"Dias fixos para pagamento"** do cadastro do parceiro (Configurações » Cadastros » Parceiros, aba **"Crédito"**), o comportamento é diferente: com o parâmetro **"Utiliza regra de vencimento para dias fixos? - USARDIAFIXOVCT"** ligado, a devolução aplica novamente os dias fixos cadastrados no parceiro no momento da devolução, **inclusive com a TOP em "Manter"**. Assim, se os dias fixos do parceiro forem alterados entre a venda e a devolução, o título da devolução seguirá a configuração atual do parceiro.

### Como manter o vencimento da venda na devolução

**(1)** Acesse a tela **"Tipos de Operação - TOP"** (Comercial » Arquivo » Cadastros » Tipos de Operação - TOP) e localize a TOP utilizada na devolução de venda. Por padrão, é a TOP informada no campo **"TOP p/Devolução"**, na aba "Geral" da TOP de venda.

**(2)** Na aba **"Financeiro"**, altere o campo **"Tipo de Alteração da Data de Vencimento"** para **"Manter"**. Se preferir decidir a cada devolução, utilize a opção **"Perguntar"**.

**(3)** Salve a alteração.

**(4)** Gere uma nova devolução da venda e confira, na aba **"Financeiro"** da nota de devolução, se o vencimento é o mesmo do título da venda.

- **Importante:** o ajuste vale para as devoluções geradas depois da alteração. Devoluções já geradas não têm o vencimento alterado automaticamente.
- Se o parceiro utiliza **"Dias fixos para pagamento"**, confira o cadastro do parceiro antes de gerar a devolução, pois o vencimento da devolução seguirá os dias fixos cadastrados nesse momento.

### Parâmetros que influenciam

Na tela "Preferências" (Configurações » Avançado » Preferências), os parâmetros abaixo interferem no vencimento do título da devolução:

- **Usa Tipo de alteração da Data de Vencimento (TOP) - HABTIPALTDTVENC:** quando ligado, o sistema respeita o campo "Tipo de Alteração da Data de Vencimento" da TOP (Manter, Recalcular ou Perguntar). Quando desligado, o comportamento é equivalente à opção "Manter".
- **Data Base p/ Cálculo do Vencimento no Faturamento - DTCALCVENC:** define a data usada como base no recálculo (negociação, faturamento ou saída). O vencimento recalculado é essa data somada ao prazo da parcela do tipo de negociação.
- **Utiliza regra de vencimento para dias fixos? - USARDIAFIXOVCT:** habilita a seção "Dias fixos para pagamento" no cadastro do parceiro. Quando ligado, a devolução aplica os dias fixos do parceiro mesmo com a TOP em "Manter".
- **Altera cálculo de vencimento para dias fixos? - CALDIAFIXOVCT:** trabalha em conjunto com o USARDIAFIXOVCT para que o vencimento da venda seja calculado pelos dias fixos do parceiro.

### Observações

- O parâmetro HABTIPALTDTVENC vale para todas as TOPs que utilizam o campo "Tipo de Alteração da Data de Vencimento". Por isso, ajuste a TOP de devolução em vez de desligar o parâmetro, para não alterar o comportamento de outras operações.
- Quando os títulos da venda já estão vencidos, a devolução segue outra regra de cálculo do vencimento, descrita no manual [Tipos de Negociação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173) (campo "Vencto fixo").

### Artigos relacionados

- [Tipos de Operação - TOP](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114)
- [Parâmetros que influenciam no cálculo da Data de Vencimento](https://ajuda.sankhya.com.br/hc/pt-br/articles/25144670234135)
- [Como configurar para trabalhar com Vencimento Fixo para Dia de Pagamento?](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044519893)
- [Tipos de Negociação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173)
