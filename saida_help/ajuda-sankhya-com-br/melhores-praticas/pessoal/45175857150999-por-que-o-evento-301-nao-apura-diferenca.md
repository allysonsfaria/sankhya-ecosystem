---
id: "45175857150999"
titulo: "Por que o evento 301 não apura diferença da 1ª parcela do 13º após reajuste salarial"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175857150999-Por-que-o-evento-301-n%C3%A3o-apura-diferen%C3%A7a-da-1%C2%AA-parcela-do-13%C2%BA-ap%C3%B3s-reajuste-salarial"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-23T14:19:27Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o evento 301 não apura diferença da 1ª parcela do 13º após reajuste salarial

O evento 301 não apura a diferença do adiantamento quando o salário é reajustado após o pagamento da 1ª parcela?

O evento **"301 - Adiantamento de 13º salário"** não apura a diferença quando a 1ª parcela do 13º salário já foi calculada e paga antes do reajuste. Isso é o **comportamento padrão** do sistema. O sistema considera a 1ª parcela **já quitada**, com base no salário vigente na data em que ela foi paga, e não recalcula o valor com o salário atualizado.

### Quando o comportamento ocorre

A 1ª parcela já foi paga e o colaborador teve reajuste depois.

Esse cenário acontece quando a 1ª parcela foi paga antecipadamente, por exemplo em junho por determinação sindical, e o colaborador recebeu aumento por mérito ou promoção entre o pagamento e o cálculo da folha de adiantamento de novembro.

Nesse caso, a fórmula padrão do evento **"301"** consulta o histórico de lançamentos do funcionário. Ao encontrar o valor do adiantamento já pago, ela mantém esse valor em vez de recalcular a parcela com o salário atual. Por isso, o sistema não gera nenhum valor de diferença na competência de novembro.

**Exemplo:**

- Salário na época do pagamento da 1ª parcela: 4.238,57. Valor adiantado: 2.119,29.
- Salário atual, após o reajuste: 6.799,26. Metade do salário: 3.399,63.
- Diferença esperada pelo usuário: 3.399,63 - 2.119,29 = **1.280,34**.
- O sistema não apura essa diferença no cálculo do evento **"301"**.

### Onde a diferença é acertada

A diferença é absorvida no cálculo da 2ª parcela.

O reajuste não se perde. O cálculo da **2ª parcela** (dezembro) utiliza o **salário atualizado** e abate o valor já adiantado. Dessa forma, a diferença é quitada integralmente nessa parcela.

### Como pagar a diferença antes da 2ª parcela

Só é possível com um ajuste personalizado.

Se a empresa precisar pagar a diferença junto da 1ª parcela, por exigência sindical ou por política interna, o comportamento padrão do evento **"301"** (Pessoal+ » Cadastros » Eventos) não atende. É necessário um **ajuste personalizado**, como:

- criar uma **fórmula específica** para apurar a diferença; ou
- fazer um **lançamento complementar** da diferença.

### Adiantamento pago nas férias

O mesmo comportamento vale para a antecipação paga junto às férias.

Quando o adiantamento do 13º é pago nas férias, o sistema também o considera como a **1ª parcela oficial**. Se houver reajuste depois, o valor adiantado não é atualizado no cálculo da 1ª parcela.
