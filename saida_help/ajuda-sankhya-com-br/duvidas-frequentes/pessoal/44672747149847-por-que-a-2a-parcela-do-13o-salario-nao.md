---
id: "44672747149847"
titulo: "Por que a 2ª parcela do 13º salário não considera o valor das incorporações"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44672747149847-Por-que-a-2%C2%AA-parcela-do-13%C2%BA-sal%C3%A1rio-n%C3%A3o-considera-o-valor-das-incorpora%C3%A7%C3%B5es"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-11-05T09:47:23Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a 2ª parcela do 13º salário não considera o valor das incorporações

A 2ª parcela do 13º salário pode ignorar o valor correto das incorporações quando a **referência do mês anterior ao cálculo está em aberto**. Por exemplo, o cálculo é feito na referência 12/2026, mas a referência 11/2026 ainda não foi fechada. Nesse caso, o valor das incorporações **não é registrado no acumulado do ano** e, por isso, **não é considerado** no cálculo da parcela.

### Como identificar a divergência

O valor da incorporação é diferente do apresentado na folha.

Ao calcular a 2ª parcela, compare os valores nestes pontos:

- Acesse a Tela Cálculos (Pessoal+ » Rotinas Folha » Cálculos) na aba **"LOG"** do evento **"302 - 2ª Parcela do 13º Salário"**, verifique o valor da variável **"VLRINCORPORA"**.
- No demonstrativo da folha mensal da referencia anterior a do calculo atual, verifique o valor do evento **"950 - Incorporações"**.

Se o valor da variável **"VLRINCORPORA"** for diferente do valor do evento **"950"**, confira a situação da referência anterior.

### Como corrigir

**(1)** Identifique a referência em que a 2ª parcela do 13º salário foi calculada. Por exemplo, 12/2026.

**(2)** Verifique se a **referência do mês anterior** (por exemplo, 11/2026) está **em aberto**.

**(3)** Se estiver em aberto, realize o **fechamento da referência anterior** pela Tela Gerenciador de Folhas (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

**(4)** Execute novamente o cálculo da 2ª parcela do 13º salário e confira na aba **"LOG"** do evento **"302"** se a variável **"VLRINCORPORA"** apresenta o valor esperado.

Após o fechamento da referência, o valor das incorporações é registrado no acumulados do ano e considerado corretamente no cálculo da 2ª parcela.
