---
id: "43548414069911"
titulo: "Por que o custo novo aparece zerado na apropriação CIP para a Tarifa CIP?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548414069911-Por-que-o-custo-novo-aparece-zerado-na-apropria%C3%A7%C3%A3o-CIP-para-a-Tarifa-CIP"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-10-26T14:02:50Z"
rotulos: ["Artigo criado KCS", "Produção - KCS", "custo zero tarifa cip"]
---

# Por que o custo novo aparece zerado na apropriação CIP para a Tarifa CIP?

Ao realizar a apropriação de custos indiretos de produção (CIP) para a Tarifa CIP, pode ocorrer de o campo **"Custo Novo"** ser apresentado com valor zerado na tela de apropriação. Essa situação pode gerar dúvidas quanto ao correto funcionamento do cálculo e à atualização dos custos das tarifas vinculadas ao processo produtivo.

O comportamento do **"Custo Novo"** zerado está diretamente relacionado à configuração dos filtros utilizados na tela de apropriação e à existência de movimentos financeiros ou requisições que compõem o custo da tarifa no período selecionado. Caso não haja títulos financeiros ou requisições filtrados para a Tarifa CIP no período informado, o sistema calculará o novo custo como zero, pois não há base de valores para rateio.

### Como garantir que o cálculo do custo novo seja realizado corretamente?

Para que o **"Custo Novo"** seja calculado corretamente para a Tarifa CIP, é fundamental verificar se os filtros de financeiros, requisições e/ou contábeis estão devidamente configurados na tela de apropriação de custos. Além disso, é necessário que existam movimentos financeiros (como contas a pagar de energia, água, etc.) ou requisições internas vinculadas à tarifa e ao período selecionado.

Caso não haja nenhum movimento correspondente, o sistema apresentará o custo novo como zero, pois não há valor a ser apropriado. Siga os passos abaixo para validar:

**(1)** Acesse a tela **"Apropriação de Custos Indiretos de Produção"** (Produção » Rotinas » Apropriação de Custos Indiretos de Produção (CIP)).
**(2)** Selecione a empresa e o período desejado para filtrar as ordens de produção.
**(3)** Configure corretamente os filtros de financeiros, requisições e/ou contábeis, garantindo que estejam relacionados à Tarifa CIP.
**(4)** Clique no **"Botão Calcular"** para que o sistema apure o novo custo com base nos movimentos encontrados.
**(5)** Verifique se o campo **"Custo Novo"** foi preenchido. Se continuar zerado, revise os filtros e a existência de movimentos ou abra um chamado no Service Desk.

### Quais são os impactos do custo novo zerado?

Se o **"Custo Novo"** permanecer zerado após a apropriação, a Tarifa CIP não terá atualização de custo para o período, mantendo o valor anterior ou ficando sem custo apropriado. Isso pode impactar a composição do custo dos produtos acabados que consomem essa tarifa, levando a distorções no custo final dos itens produzidos.

Portanto, é essencial garantir que os movimentos estejam corretamente lançados e os filtros adequados para que o custo novo seja calculado e apropriado de forma correta, refletindo a realidade dos custos indiretos de produção.
