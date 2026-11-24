---
id: "45117755607575"
titulo: "Adiantamento quinzenal descontado por atestado de curto período: por que ocorre e como evitar"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117755607575-Adiantamento-quinzenal-descontado-por-atestado-de-curto-per%C3%ADodo-por-que-ocorre-e-como-evitar"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T13:38:09Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Adiantamento quinzenal descontado por atestado de curto período: por que ocorre e como evitar

Por que o adiantamento quinzenal sofre desconto quando o funcionário tem um atestado de poucos dias?

O desconto ocorre por causa do **código de ocorrência** usado no lançamento do afastamento. Quando o atestado de 2 dias é lançado com o código **"4 - Acidente de Trabalho"** (como no caso de uma CAT), a fórmula do evento de adiantamento deduz esses dias do valor a receber.

### Por que o sistema deduz os dias no adiantamento

A dedução depende da função usada na fórmula do evento de adiantamento.

A fórmula personalizada do adiantamento utiliza a função **FDiasAfaMotivo**. Essa função trata determinados tipos de afastamento, como **acidente de trabalho**, **licença gestante** e **afastamentos superiores a 15 dias**. Quando o funcionário tem um desses afastamentos lançado, o sistema reduz o valor do adiantamento proporcionalmente aos dias afastados.

### Como evitar o desconto no adiantamento

Use esta orientação quando o afastamento **não for pago pelo INSS** e o adiantamento não deva sofrer dedução. Nesse caso, lance o afastamento com o código **"29 - Atestado > 15 relacionados ao trabalho"**, em vez do código **"4 - Acidente de Trabalho"**.

Para corrigir o lançamento, siga os passos:

**(1)** Acesse a tela **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e localize o afastamento do funcionário lançado com o código **"4 - Acidente de Trabalho"**.

**(2)** Altere o lançamento para o código **"29 - Atestado > 15 relacionados ao trabalho"**, mantendo as datas de início e término do afastamento.

**(3)** Recalcule a folha de adiantamento do funcionário na referência desejada.

**(4)** Confirme que o valor do adiantamento não sofreu dedução.

**(5)** Calcule a folha mensal e valide o resultado. Os dias de afastamento devem aparecer corretamente, por exemplo, **28 dias de salário base + 2 dias de atestado** (demonstrados no evento **552**).

### Como tratar outros funcionários com atestados

Revise os demais afastamentos que não devam gerar desconto no adiantamento.

Verifique se há outros funcionários com afastamentos lançados com o código **"4 - Acidente de Trabalho"** que não devam reduzir o adiantamento. Se houver, aplique a mesma correção e recalcule a folha de adiantamento de cada um.
