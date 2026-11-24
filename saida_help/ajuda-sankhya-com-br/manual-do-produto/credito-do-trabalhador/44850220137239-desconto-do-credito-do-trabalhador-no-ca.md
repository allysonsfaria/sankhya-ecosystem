---
id: "44850220137239"
titulo: "Desconto do Crédito do Trabalhador no cálculo de férias e na folha mensal: por que parece duplicado?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850220137239-Desconto-do-Cr%C3%A9dito-do-Trabalhador-no-c%C3%A1lculo-de-f%C3%A9rias-e-na-folha-mensal-por-que-parece-duplicado"
trilha: "Manual do Produto > Pessoas+ > Crédito do Trabalhador"
atualizado_em: "2026-11-10T20:33:06Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Desconto do Crédito do Trabalhador no cálculo de férias e na folha mensal: por que parece duplicado?

O desconto do Crédito do Trabalhador está em duplicidade no cálculo de férias e na folha mensal?

Não é duplicidade, é o **comportamento esperado do sistema**. No cálculo de férias, o sistema faz a **provisão do desconto** do Crédito do Trabalhador, ou seja, desconta antecipadamente o valor referente ao período de gozo. Na folha mensal, o sistema **ressarce** esse valor de forma proporcional aos dias de férias que pertencem a cada referência. O ressarcimento compensa a provisão, e o desconto não é cobrado duas vezes.

### Como o sistema ressarce o desconto provisionado

O ressarcimento é proporcional aos dias de gozo de cada mês.

O sistema divide o valor provisionado pelos dias de gozo das férias e multiplica o resultado pelos dias de férias que caem na referência da folha mensal:

**Ressarcimento = valor provisionado ÷ dias de gozo × dias de férias na referência**

Quando o gozo atravessa dois meses, o ressarcimento também é dividido entre as duas folhas mensais.

### Exemplo prático

Os dias de gozo se dividem entre duas referências e o ressarcimento acompanha essa divisão.

Considere férias com **30 dias de gozo**, iniciadas em **13/10/2026**, e uma provisão de desconto de **R$ 561,25** na folha de férias:

- **Referência 10/2026:** 19 dias de férias. Ressarcimento na folha mensal: 561,25 ÷ 30 × 19 = **R$ 355,46**.
- **Referência 11/2026:** 11 dias de férias. Ressarcimento na folha mensal: 561,25 ÷ 30 × 11 = **R$ 205,79**.

A soma dos dois ressarcimentos (R$ 355,46 + R$ 205,79) corresponde ao valor provisionado de **R$ 561,25**.

### Como conferir se o cálculo está correto

A conferência é feita comparando o ressarcimento com o valor provisionado.

Verifique se o valor provisionado na folha de férias é ressarcido integralmente, somando o ressarcimento da folha mensal de cada referência em que há dias de gozo. Se o ressarcimento da referência estiver proporcional aos dias de férias dela, o sistema calculou corretamente.

## 📋 Por que o sistema funciona dessa forma?

### Objetivo do provisionamento nas férias

O provisionamento do Crédito do Trabalhador nas férias tem como objetivo:

✅ **Garantir saldo suficiente** na folha mensal para pagamento da parcela
✅ **Evitar que o desconto ultrapasse 35%** da remuneração disponível (margem consignável)
✅ **Manter a conformidade** com a legislação trabalhista
✅ **Assegurar que a parcela seja descontada** mesmo quando o colaborador está em férias

## ✅ Pré-requisito: Lançamento da parcela como movimento mensal

Para que o provisionamento do eConsignado seja calculado automaticamente nas férias, é **obrigatório** que:

**A parcela do mês de férias já esteja lançada como movimento mensal**

**Passo a passo:**

1. Acesse **Pessoal+ > Rotinas Folha > Lançamento de Movimentos**
2. Selecione:
   - **Empresa**
   - **Referência** (competência do mês de férias)
   - **Funcionário**
3. Lance o evento de **Desconto Crédito Trabalhador** com o valor da parcela
4. Salve o lançamento
5. **Somente após esse lançamento**, processe o cálculo de férias

**⚠️ Importante:** Sem o lançamento prévio da parcela como movimento mensal, o sistema não conseguirá provisionar o desconto nas férias.

## 🎯 Resumo

O que parece ser um **desconto duplicado** do Crédito do Trabalhador entre férias e folha mensal é, na verdade, um **mecanismo de provisionamento** que funciona da seguinte forma:

1. ✅ **Nas férias:** O sistema desconta um valor **provisionado** para garantir saldo na folha mensal
2. ✅ **Na folha mensal:** O valor provisionado é **ressarcido** (devolvido)
3. ✅ **Na folha mensal:** O desconto **efetivo** da parcela é aplicado
4. ✅ **Resultado:** Apenas **uma parcela** é descontada no total

**Para que funcione corretamente:**

- A parcela deve estar lançada como movimento mensal **antes** do cálculo de férias
- Os eventos de provisão e ressarcimento devem estar ativos e configurados
- Todos os eventos de remuneração devem estar vinculados à **BASE MARGEM CRÉD. TRABALHADOR**
