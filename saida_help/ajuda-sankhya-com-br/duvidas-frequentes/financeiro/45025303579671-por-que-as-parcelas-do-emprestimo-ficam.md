---
id: "45025303579671"
titulo: "Por que as parcelas do empréstimo ficam iguais mesmo com o primeiro vencimento mais distante no Adiantamento/Empréstimo?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45025303579671-Por-que-as-parcelas-do-empr%C3%A9stimo-ficam-iguais-mesmo-com-o-primeiro-vencimento-mais-distante-no-Adiantamento-Empr%C3%A9stimo"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-19T18:06:00Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que as parcelas do empréstimo ficam iguais mesmo com o primeiro vencimento mais distante no Adiantamento/Empréstimo?

Ao lançar um empréstimo na tela **"Adiantamento/Empréstimo"** (Configurações » Rotinas » Adiantamento/Empréstimo) com **"Tipo de parcelamento"** igual a **"Juros simples"**, as parcelas de receita são geradas com valores iguais, mesmo quando o primeiro vencimento está mais distante que os demais. A primeira parcela não é calculada proporcionalmente aos dias entre a data do empréstimo e o primeiro vencimento.

### Por que acontece

Esse é o comportamento padrão da rotina. A taxa informada em **"Tx. de juros(%)"** é aplicada sobre o valor total do empréstimo, e os juros são distribuídos igualmente entre as parcelas. Os campos **"Frequência"** e **"Base de vencimento"** definem apenas as datas das parcelas e não alteram o período de cálculo dos juros.

A marcação **"Incluir prazo para a primeira parcela"** também não gera uma primeira parcela proporcional.

**Exemplo testado:** empréstimo de R$ 1.000,00, 3 parcelas mensais, juros simples de 2% com **"Cobrar juros de todo o período (embutido)"** e primeiro vencimento informado para 45 dias depois do empréstimo.

![Imagem 1: Exemplo testado: empréstimo de R$ 1.000,00, 3 parcelas mensais, juros simples de 2% com "Cobrar juros de todo o período…](https://ajuda.sankhya.com.br/hc/article_attachments/45036308718999)

Com a marcação **"Incluir prazo para a primeira parcela"** desligada ou ligada, o resultado foi o mesmo: parcelas de R$ 340,00, R$ 340,00 e R$ 340,01, totalizando R$ 1.020,01.

![Imagem 2: Com a marcação "Incluir prazo para a primeira parcela" desligada ou ligada, o resultado foi o mesmo: parcelas de R$…](https://ajuda.sankhya.com.br/hc/article_attachments/45036337129879)

### Como obter juros proporcionais ao período

Escolha uma das alternativas abaixo, conforme a necessidade:

- **Informar a taxa já proporcional:** calcule antes a taxa correspondente ao período desejado e informe esse valor em **"Tx. de juros(%)"**. Por exemplo, para considerar 25 dias de uma taxa mensal de 1,5%, informe 1,25%.
- **Lançar sem juros e calcular depois:** lance o empréstimo sem taxa de juros e use a rotina **"Cálculo de Juros e Multas"**, que permite informar o período em dias. O valor calculado é gravado no Financeiro.
- **Ajustar as parcelas no Financeiro:** conclua o empréstimo normalmente e, na **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira), altere o valor das parcelas de receita conforme o cálculo feito em planilha ou calculadora.

### Observações

- Na tela "Adiantamento/Empréstimo", os valores das parcelas de receita não podem ser editados na grade antes da confirmação. O ajuste manual só é possível depois, no Financeiro.

### Artigos relacionados

- [Adiantamento/Empréstimo](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044598534)
- [Movimentação Financeira](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045114753)
