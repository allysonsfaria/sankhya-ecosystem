---
id: "44822740101271"
titulo: "Por que o reajuste de dissídio não considera o salário posterior à data-base?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44822740101271-Por-que-o-reajuste-de-diss%C3%ADdio-n%C3%A3o-considera-o-sal%C3%A1rio-posterior-%C3%A0-data-base"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-09T20:12:40Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o reajuste de dissídio não considera o salário posterior à data-base?

Por que o dissídio não aplica o percentual sobre o salário recebido após a data-base?

O reajuste de dissídio é calculado sobre o **salário-base vigente na data-base**, informado no cadastro do reajuste. O sistema **não** aplica o percentual sobre aumentos concedidos depois dessa data. Ele apura o valor do reajuste a partir do salário da data-base e **soma esse valor ao salário atual** do colaborador. Por isso, o salário final pode parecer diferente do esperado quando houve aumento após a data-base.

### Como o sistema calcula o reajuste

O valor do reajuste vem do salário da data-base, e não do salário atual.

Veja um exemplo com data-base em 07/2026 e reajuste de 5%:

- **Salário-base na data-base (07/2026):** R$ 2.711,14.
- **Valor do reajuste:** R$ 2.711,14 × 5% = **R$ 135,55**.
- **Salário atual:** o colaborador recebeu um aumento em 08/2026 e passou a ganhar R$ 3.200,00.
- **Novo salário:** R$ 3.200,00 + R$ 135,55 = **R$ 3.335,55**.

Se o sistema aplicasse os 5% sobre o salário de R$ 3.200,00, o valor do reajuste seria maior. O comportamento descrito acima, no entanto, está correto.

### O que conferir antes de abrir um chamado

Confirme se a diferença vem do salário-base considerado no reajuste.

Ao analisar o resultado, verifique estes pontos:

- Confira o **salário-base na data-base** e o **percentual de reajuste** usados no reajuste salarial (Pessoal+ » Rotinas Folha » Reajuste Salarial).
- Verifique se o colaborador teve **aumento salarial após a data-base**. Nesse caso, o valor do reajuste é calculado sobre o salário da data-base e somado ao salário atual.
- Compare o **novo salário** com a soma do salário atual e do valor do reajuste, como no exemplo acima.

### Onde ficam as diferenças retroativas

As diferenças do dissídio são pagas na folha de dissídio, e não na folha mensal.

Após o reajuste, a **folha de dissídio** (folha complementar) contém as **diferenças retroativas**. A **folha mensal** traz somente o salário já reajustado. Calcule a folha de dissídio na tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e confira os valores retroativos nela. Não lance essas diferenças novamente na folha mensal, porque isso duplicaria o pagamento.
