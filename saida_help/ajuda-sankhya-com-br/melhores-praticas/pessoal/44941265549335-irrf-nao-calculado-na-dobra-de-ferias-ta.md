---
id: "44941265549335"
titulo: "IRRF não calculado na dobra de férias: tabela de faixas não configurada para a referência do cálculo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941265549335-IRRF-n%C3%A3o-calculado-na-dobra-de-f%C3%A9rias-tabela-de-faixas-n%C3%A3o-configurada-para-a-refer%C3%AAncia-do-c%C3%A1lculo"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-11T19:21:32Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# IRRF não calculado na dobra de férias: tabela de faixas não configurada para a referência do cálculo

Por que o IRRF não é calculado sobre a dobra de férias mesmo com os eventos na base?

Mesmo com os eventos da dobra de férias vinculados à base de cálculo, o sistema não desconta o IRRF quando a **tabela de faixas** não está configurada corretamente para a **referência do cálculo**. Sem os valores da tabela naquela referência, o sistema não consegue apurar o imposto e o desconto não é lançado.

Para corrigir, cadastre a tabela de faixas correspondente à referência e recalcule as férias:

**(1)** Acesse a tela **"Tabela de Faixas"** (Pessoal+ » Cadastros » Tabela de Faixas) e localize a tabela de **IRRF**.

**(2)** Confira se há valores cadastrados para a **referência do cálculo de férias**. Verifique também se não existem lacunas ou valores incorretos nas faixas.

**(3)** Cadastre a tabela de faixas correspondente à referência do cálculo.

**(4)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e **recalcule o recibo de férias**.

**(5)** Confira se a **base de IRRF de férias** aparece no recibo e se o **desconto de IRRF** foi lançado.

### Tabela de isenção do IRRF sem valores na referência

Verifique se a tabela de isenção também está cadastrada na referência do cálculo.

A tabela **"7542 - Isenção IRRF"** é consultada pela fórmula do evento de IRRF. Se ela não tiver valores na referência, o cálculo do imposto pode ser afetado. Na tela **"Tabela de Faixas"**, confira se a tabela tem valores na referência afetada e nas seguintes. Se não tiver, use o botão **"Duplicar valores"** para copiar os dados da última referência cadastrada. Depois, recalcule as férias.

### O que conferir se o problema persistir

Revise a configuração dos eventos de dobra de férias e do evento de IRRF de férias.

- Na tela **"Eventos"** (Pessoal+ » Cadastros » Eventos), abra a aba **"Incidências"** dos eventos da dobra de férias. Confira se o campo **"Incide IRRF"** está marcado para o tipo de folha de férias.
- Use **eventos específicos para cada tipo de folha**. Se a dobra de férias também tiver reflexo na folha mensal, não use o mesmo evento nos dois tipos de folha.
- No evento de IRRF de férias, confirme que a fórmula é a padrão Sankhya atualizada e que as bases vinculadas são as de IRRF de férias. Confira também se o evento vem depois dos eventos que reduzem a base, como INSS e pensão.
- Verifique se não há um evento padrão e um personalizado com a mesma finalidade ativos ao mesmo tempo.
- Eventos personalizados **não recebem atualização automática de legislação**. Mantenha as incidências alinhadas manualmente com as diretrizes fiscais vigentes.
