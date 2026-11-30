---
id: "45295355523735"
titulo: "Desconto do Crédito do Trabalhador na rescisão com mais de um contrato: como o sistema calcula o valor"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295355523735-Desconto-do-Cr%C3%A9dito-do-Trabalhador-na-rescis%C3%A3o-com-mais-de-um-contrato-como-o-sistema-calcula-o-valor"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-26T13:25:36Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Desconto do Crédito do Trabalhador na rescisão com mais de um contrato: como o sistema calcula o valor

Por que o desconto do consignado na rescisão difere do valor esperado quando há vários lançamentos da rubrica?

Quando o colaborador possui **mais de um contrato** de consignado (Crédito do Trabalhador), o sistema apresenta **um lançamento da rubrica 10054 (Desconto Crédito Trabalhador) por contrato**. Por isso, o valor total descontado pode ser diferente do valor de cada parcela ou do saldo devedor.

O cálculo está correto quando respeita os limites da regra do **eConsignado**, descritos a seguir. O saldo que não for descontado na rescisão deve ser tratado conforme as regras do contrato e as orientações da instituição financeira.

### Como o sistema limita o valor descontado

O valor descontado na rescisão não pode ultrapassar os limites calculados sobre a **base margem**.

O sistema aplica o desconto em dois limites:

- **Limite total da margem:** a soma de todos os contratos não pode ultrapassar **35% da base margem**.
- **Limite da garantia rescisória:** cada contrato é calculado pela base margem multiplicada pelo **percentual das verbas rescisórias** oferecido em garantia. A soma dos percentuais dos contratos define o limite total de garantia.

Quando o valor calculado para um contrato ultrapassa o limite, o sistema desconta o **menor valor** apurado.

### Exemplo de cálculo com dois contratos

Considere um colaborador com dois contratos e **base margem de R$ 10.764,76**. A soma das garantias é de **25,84%** (18,56% + 7,28%).

- **Limite total da margem:** 10.764,76 × 35% = **R$ 3.767,66**. Os dois empréstimos juntos não podem ultrapassar esse valor.
- **Limite da garantia rescisória:** 10.764,76 × 25,84% = **R$ 2.781,61**.
- **Primeiro contrato:** o valor calculado é de **R$ 1.997,94**.
- **Segundo contrato:** 10.764,76 × 7,28% = **R$ 783,67**. Como esse valor ultrapassaria o limite de garantia, o sistema desconta **R$ 707,90**, que é o valor lançado.

Nesse cenário, o desconto menor que o esperado é o comportamento correto da rotina.

### Como conferir o desconto

Siga os passos abaixo para validar se o desconto lançado está de acordo com a regra:

**(1)** Acesse o portal **Emprega Brasil** e confira, para cada contrato, o **saldo devedor atualizado** e o **percentual de garantia das verbas rescisórias**.

**(2)** Acesse **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento), realize a importação do Crédito do Trabalhador e marque a opção **"Rescisão"**.

**(3)** Na tela **"Rescisão"**, aba **"Movimentações"**, confira se existe **um lançamento da rubrica 10054 para cada contrato** do colaborador.

**(4)** Calcule os limites com a **base margem** e os percentuais de garantia de cada contrato, como no exemplo acima, e compare o resultado com o valor lançado.

**(5)** Gere o **TRCT** e confira se o relatório apresenta a instituição financeira, o contrato, o saldo devedor, o percentual de garantia e o valor efetivamente descontado.

### Quando o desconto não deve ser realizado

Se o **saldo devedor** ou o **percentual de garantia** não estiver disponível no Emprega Brasil, o desconto **não deve ser realizado** pelo sistema. Nesse caso, evite ajustes manuais indevidos.

Se o valor ainda divergir depois dessa conferência, verifique também se a **base margem** está correta e se a importação foi feita com a opção **"Rescisão"** marcada.
