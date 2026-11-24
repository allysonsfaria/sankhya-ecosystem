---
id: "44617296499095"
titulo: "Por que a diferença de centavos fica na última parcela no Adiantamento/Empréstimo c/ repasse ao Fornecedor?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617296499095-Por-que-a-diferen%C3%A7a-de-centavos-fica-na-%C3%BAltima-parcela-no-Adiantamento-Empr%C3%A9stimo-c-repasse-ao-Fornecedor"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-19T17:59:34Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que a diferença de centavos fica na última parcela no Adiantamento/Empréstimo c/ repasse ao Fornecedor?

Na tela **"Adiantamento/Empréstimo c/ repasse ao Fornecedor"** (Configurações » Rotinas), ao parcelar a despesa pela opção **Outras Opções » Parcelar título de despesa**, a diferença de centavos fica sempre na **última parcela**, mesmo com a marcação **"Ajusta arredondamento na 1ª parcela"** (ou **"Truncar valores no parcelamento"**) ativa no Tipo de Título.

**Exemplo:** despesa de R$ 100,00 parcelada em 3 vezes. O sistema gera R$ 33,33, R$ 33,33 e **R$ 33,34**, mesmo com o ajuste na 1ª parcela marcado.

### Quando o comportamento ocorre

O resultado aparece quando todas as condições abaixo acontecem ao mesmo tempo:

- O lançamento é feito na tela **"Adiantamento/Empréstimo c/ repasse ao Fornecedor"**;
- O título de despesa é parcelado pela opção **Outras Opções » Parcelar título de despesa**;
- A divisão do valor pela quantidade de parcelas gera sobra de centavos;
- O Tipo de Título usado tem **"Ajusta arredondamento na 1ª parcela"** e/ou **"Truncar valores no parcelamento"** marcadas na aba **"Preferências de Cartão"**.

### Por que acontece

Esse é o **comportamento padrão** da tela e não indica erro de configuração.

- As marcações **"Ajusta arredondamento na 1ª parcela"** e **"Truncar valores no parcelamento"** ficam na aba **"Preferências de Cartão"** do Tipo de Título e valem **somente para o fluxo de cartão**.
- Como o adiantamento com repasse gera um lançamento de **origem financeira**, o parcelamento dessa tela também **não valida as configurações do Tipo de Negociação**.
- O "Parcelar título de despesa" é um parcelamento simplificado: divide o valor, arredonda para duas casas e lança a sobra na última parcela.

Em teste com o Tipo de Título **Nota Fiscal**, subtipo **À vista**, os valores foram os mesmos com as marcações ligadas ou desligadas:

| Despesa | Marcação alternada | Parcelas geradas (ligada ou desligada) |
| --- | --- | --- |
| R$ 100,00 em 3 parcelas | Ajusta arredondamento na 1ª parcela | R$ 33,33 / R$ 33,33 / **R$ 33,34** |
| R$ 8,77 em 8 parcelas | Truncar valores no parcelamento | 7 × R$ 1,10 e a última de **R$ 1,07** |

![Imagem 1: 7 × R$ 1,10 e a última de R$ 1,07](https://ajuda.sankhya.com.br/hc/article_attachments/45010010560663)

### Como colocar a diferença na primeira parcela

A grade de títulos de despesa permite editar o valor das parcelas **antes de confirmar** o adiantamento. Faça o ajuste manualmente:

1. Acesse **Configurações » Rotinas » Adiantamento/Empréstimo c/ repasse ao Fornecedor** e preencha o lançamento normalmente.
2. Clique em **Outras Opções » Parcelar título de despesa**, informe a quantidade de parcelas e gere o parcelamento.

   ![Imagem 2: Clique em Outras Opções » Parcelar título de despesa , informe a quantidade de parcelas e gere o parcelamento.](https://ajuda.sankhya.com.br/hc/article_attachments/45010038138135)

   ![Imagem 3: Clique em Outras Opções » Parcelar título de despesa , informe a quantidade de parcelas e gere o parcelamento.](https://ajuda.sankhya.com.br/hc/article_attachments/45010038138775)
3. Na grade de despesas, edite a coluna **"Vlr do Desdobramento"** da primeira e da última parcela para trocar a diferença de lugar.
4. Confira se o totalizador da grade continua igual ao valor original da despesa e confirme o lançamento.

**Exemplo com R$ 8,77 em 8 parcelas:** altere a primeira parcela de R$ 1,10 para **R$ 1,07** e a última de R$ 1,07 para **R$ 1,10**. As demais continuam em R$ 1,10 e o total permanece em **R$ 8,77**.

![Imagem 4: Exemplo com R$ 8,77 em 8 parcelas: altere a primeira parcela de R$ 1,10 para R$ 1,07 e a última de R$ 1,07 para R$ 1,10…](https://ajuda.sankhya.com.br/hc/article_attachments/45010038140183)

### Observações

- O parcelamento da despesa só pode ser feito **durante a inclusão** do adiantamento. Depois da confirmação, a tela não permite refazer o parcelamento.
- Não há previsão de implementação para que essa tela respeite as marcações do Tipo de Título.
- Nas vendas com cartão, as marcações do Tipo de Título continuam funcionando normalmente.

### Artigos relacionados

- [Adiantamento/Empréstimo c/ repasse ao Fornecedor](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045110713)
- [Tipos de Título](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606494)
- [Adiantamento/Empréstimo](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044598534)
