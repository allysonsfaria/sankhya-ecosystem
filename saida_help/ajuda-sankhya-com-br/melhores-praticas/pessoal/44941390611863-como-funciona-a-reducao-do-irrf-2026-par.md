---
id: "44941390611863"
titulo: "Como funciona a redução do IRRF 2026 para rendimentos tributáveis entre R$ 5.000,01 e R$ 7.350,00?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941390611863-Como-funciona-a-redu%C3%A7%C3%A3o-do-IRRF-2026-para-rendimentos-tribut%C3%A1veis-entre-R-5-000-01-e-R-7-350-00"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-11T13:22:42Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Como funciona a redução do IRRF 2026 para rendimentos tributáveis entre R$ 5.000,01 e R$ 7.350,00?

Por que o sistema parece não aplicar a redução do IRRF na faixa de R$ 5.000,01 a R$ 7.350,00?

O sistema **aplica a redução** nessa faixa. Ela só incide quando os **rendimentos tributáveis** do colaborador estão dentro do intervalo. Salários brutos acima de R$ 7.350,00, sem descontos que os reduzam a esse intervalo, seguem direto a tabela progressiva e não recebem o redutor. Por isso, o valor do IRRF pode parecer divergente da expectativa.

### Como o sistema aplica cada faixa

O sistema aplica a regra da Lei nº 15.270/2025 conforme os rendimentos tributáveis:

- **Até R$ 5.000,00:** isenção do IRRF.
- **De R$ 5.000,01 até R$ 7.350,00:** o sistema calcula o IRRF pela tabela progressiva e aplica o redutor `978,61 - (0,133145 × rendimentos tributáveis)`.
- **Acima de R$ 7.350,00:** o sistema calcula o IRRF diretamente pela tabela progressiva, sem redutor.

O redutor **nunca é maior que o IRRF calculado pela regra tradicional**, o que evita imposto negativo.

### Exemplo: rendimentos acima de R$ 7.350,00

Considere salário de R$ 9.389,11 e INSS de R$ 988,71. Como os rendimentos estão acima de R$ 7.350,00, o sistema não aplica o redutor:

- Base: R$ 9.389,11 - R$ 988,71 = R$ 8.400,40.
- IRRF: R$ 8.400,40 × 27,5% - R$ 908,73 = **R$ 1.401,38**.

### Exemplo: rendimentos entre R$ 5.000,01 e R$ 7.350,00

Considere salário de R$ 9.389,11, desconto de 10 faltas de R$ 3.129,70 e INSS de R$ 677,82. Os rendimentos tributáveis (salário menos faltas) somam R$ 6.259,40, dentro da faixa do redutor.

- Redutor: 978,61 - (0,133145 × 6.259,40) = **R$ 145,20**.
- Base do IRRF: R$ 9.389,11 - R$ 3.129,70 - R$ 677,82 = R$ 5.581,59.
- IRRF tradicional: R$ 5.581,59 × 27,5% - R$ 908,73 = R$ 626,20.
- IRRF final: R$ 626,20 - R$ 145,20 = **R$ 481,00**.

O redutor é calculado sobre os **rendimentos tributáveis** (R$ 6.259,40), e não sobre a base já descontada do INSS (R$ 5.581,59).

### O que conferir se o redutor não for aplicado

Se o cálculo não apresentar o redutor mesmo com rendimentos dentro da faixa, confira os pontos abaixo.

**(1)** Acesse a tela **"Tabela de Faixas"** (Pessoal+ » Cadastros » Tabela de Faixas) e localize a tabela **"7542 - Isenção IRRF"**.

**(2)** Confirme que a tabela está cadastrada para a **referência do cálculo**, com os limites de **R$ 5.000,00** e **R$ 7.350,00** e o coeficiente **0,133145** na faixa do redutor.

**(3)** Se a tabela existir apenas para 01/2026, use o botão **"Duplicar valores"** (ou **"Replicar para outras referências"**) para copiá-la às demais referências de 2026.

**(4)** Verifique se a **data de pagamento** da folha é a partir de **01/01/2026**. A regra considera essa data, e não a competência.

**(5)** Confirme que o **Pessoal+** está na versão **5.72.4** ou superior e **recalcule a folha**.

Se o problema persistir, reabra o atendimento com **prints** da tela de parâmetros e os **logs** do cálculo.
