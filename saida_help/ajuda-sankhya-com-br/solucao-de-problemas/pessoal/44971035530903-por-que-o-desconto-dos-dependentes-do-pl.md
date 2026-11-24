---
id: "44971035530903"
titulo: "Por que o desconto dos dependentes do plano de saúde não aparece no cálculo da rescisão?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971035530903-Por-que-o-desconto-dos-dependentes-do-plano-de-sa%C3%BAde-n%C3%A3o-aparece-no-c%C3%A1lculo-da-rescis%C3%A3o"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T20:01:20Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o desconto dos dependentes do plano de saúde não aparece no cálculo da rescisão?

O desconto do plano de saúde não aparece na rescisão por falta da folha mensal anterior calculada?

Quando o desconto dos dependentes do plano de saúde, lançado como **lançamento fixo**, não aparece na rescisão, a causa pode ser a **folha mensal da referência anterior**. Se ela não foi calculada para o funcionário desligado, o evento de desconto não chega à referência da rescisão, e a rescisão é calculada sem ele.

### Por que o lançamento fixo não chega à rescisão

O lançamento fixo só avança de referência no fechamento da folha.

O lançamento fixo passa para a referência seguinte **somente no fechamento** da referência anterior. Além disso, o sistema leva o lançamento **apenas para funcionários com folha calculada** na referência que está sendo fechada.

Se o funcionário não tem a **folha mensal** da referência anterior calculada, o fechamento não leva o evento de desconto para a referência do desligamento. Nesse caso, a rescisão é calculada sem o desconto dos dependentes.

Evite pagar as verbas do mês anterior diretamente na folha de rescisão. A **rescisão calcula apenas as verbas do mês do desligamento**. As verbas do mês anterior devem ser pagas na **folha mensal** da própria referência.

### Como corrigir o desconto na rescisão

Calcule e feche a folha mensal anterior antes de recalcular a rescisão.

**(1)** Calcule a **folha mensal** do funcionário na referência anterior à do desligamento.

**(2)** Realize o **fechamento** dessa referência. O fechamento leva os lançamentos fixos do evento de desconto do plano de saúde para a referência seguinte.

**(3)** Calcule novamente a **rescisão** na referência do desligamento e confira se o desconto dos dependentes foi apresentado.

### O que fazer nos próximos desligamentos

Confirme a folha mensal anterior calculada e fechada antes da rescisão.

Antes de calcular a rescisão, verifique se a **folha mensal da referência anterior** está **calculada e fechada**. Assim, os lançamentos fixos, como o desconto do plano de saúde dos dependentes, chegam corretamente à referência da rescisão.
