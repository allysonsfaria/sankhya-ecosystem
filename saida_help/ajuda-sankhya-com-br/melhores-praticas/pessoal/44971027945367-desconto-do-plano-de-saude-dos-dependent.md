---
id: "44971027945367"
titulo: "Desconto do plano de saúde dos dependentes zerado por falta de valores na tabela de faixa"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971027945367-Desconto-do-plano-de-sa%C3%BAde-dos-dependentes-zerado-por-falta-de-valores-na-tabela-de-faixa"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-18T20:06:18Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Desconto do plano de saúde dos dependentes zerado por falta de valores na tabela de faixa

Por que o desconto do plano de saúde dos dependentes aparece zerado no Lançamento de Movimento?

Na tela **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento), opção **"Por funcionário"**, aba **"Visualização"**, o evento de desconto do plano de saúde dos dependentes pode aparecer **zerado**. Isso ocorre quando a **tabela de faixa** usada no cálculo **não tem valores cadastrados na referência** da folha. Sem valores na vigência, o evento não calcula o desconto.

Em um caso real, o evento de desconto do plano de saúde dos dependentes não calculava valor porque a tabela de faixa estava sem valores nas referências mais recentes.

### Como corrigir o desconto zerado

Cadastre os valores na tabela de faixa e recalcule as folhas.

**(1)** Acesse a tela **"Tabelas de Faixas"** (Pessoal+ » Cadastros » Tabelas de Faixas) e localize a tabela de faixa usada pelo plano de saúde dos dependentes.

**(2)** Verifique se a tabela possui **valores na referência** em que o evento aparece zerado. A **referência** da tabela indica o mês inicial da vigência.

**(3)** **Cadastre os valores** das faixas na primeira referência que está sem valores.

**(4)** **Duplique essa vigência** para as referências seguintes que também estejam sem valores.

**(5)** **Recalcule as folhas** das referências afetadas. No caso descrito, o recálculo foi feito a partir da referência 10/2026. Após o recálculo, o evento é calculado automaticamente com os valores atualizados.

Para saber mais sobre o cadastro da tabela e das faixas, consulte o artigo **"Como configurar a tabela de faixas do plano de saúde"**.
