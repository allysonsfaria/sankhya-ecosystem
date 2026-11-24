---
id: "45147381805591"
titulo: "Por que não é possível excluir o cálculo de férias quando existe cálculo de 13º salário posterior?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147381805591-Por-que-n%C3%A3o-%C3%A9-poss%C3%ADvel-excluir-o-c%C3%A1lculo-de-f%C3%A9rias-quando-existe-c%C3%A1lculo-de-13%C2%BA-sal%C3%A1rio-posterior"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T15:13:29Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que não é possível excluir o cálculo de férias quando existe cálculo de 13º salário posterior?

O sistema permite excluir um cálculo apenas quando não há folhas posteriores já processadas?

O sistema bloqueia a exclusão do cálculo de férias de um funcionário quando existe, na mesma competência, uma folha calculada posteriormente, como a **1ª parcela do 13º salário**. Nessa situação, a mensagem **"Folha não pode ser excluída, pois existem cálculos dependentes com folhas validadas/integradas"** é apresentada. Esse é o **comportamento padrão do sistema**: ele só permite excluir um cálculo quando não existem folhas posteriores já processadas.

### Como excluir o cálculo de férias

Exclua primeiro a folha posterior e, depois, o cálculo de férias.

Esse procedimento é útil, por exemplo, quando é preciso cancelar as férias para calcular a rescisão do funcionário. Siga os passos:

**(1)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e localize o cálculo de **13º salário** do funcionário.

**(2)** **Exclua o cálculo de 13º salário** (1ª parcela), que foi calculado depois das férias.

**(3)** Ainda no **"Gerenciador de Folhas"**, localize o **cálculo de férias** do funcionário e exclua-o normalmente.

**(4)** Com os cálculos anteriores excluídos, acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e realize o cálculo da rescisão.

Se o bloqueio persistir, verifique se há outros cálculos posteriores na mesma competência, como folha mensal ou complementar, que também possam gerar a dependência.
