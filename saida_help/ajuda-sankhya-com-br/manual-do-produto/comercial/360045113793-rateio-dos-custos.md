---
id: "360045113793"
titulo: "Rateio dos Custos"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360045113793-Rateio-dos-Custos"
trilha: "Manual do Produto > Comercial e Vendas > Comercial > Comercial"
atualizado_em: "2026-11-16T13:55:08Z"
rotulos: ["AJUDA DO SKW", "manual", "Custos", "Configuração", "Atualização de Fórmula e Moeda", "Cálculo Civil", "Cálculo Prestação", "Civil", "Construção", "Construção Civil", "Construtora", "Contrato", "Contrato Construtora", "Empreendimentos", "Fórmulas", "Fórmulas para Cálculo Civil", "Incorporadoras", "Prestação", "Rateio de Custos", "Moeda", "Movimentação Financeira", "Centro de Resultado", "Atualização", "Financeiro", "Permutada", "Moviementação de Compra", "Área Real", "Fração Real", "Fração Contábil", "br.com.sankhya.civil.rateiodeentradas", "Rateio dos Custos manual", "Licença de Produto", "Módulo Contabilidade", "Unidade de Custeio"]
---

# Rateio dos Custos

```
![Módulo 36x36 FINAL.png](https://ajuda.sankhya.com.br/hc/article_attachments/16636366641687) Módulo: Comercial > Avançado
```

---

**Importante:** para ter acesso a essa tela, você deve possuir a licença para o produto **30638 - Incorporadoras/W**.

Após lançada toda a movimentação de compras e financeira, é realizado o rateio dos custos conforme áreas definidas no cadastro de [Centros de Resultado](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606754), em que temos à disposição os campos:

- **Área Real:** Área real da unidade ou do empreendimento
- **Área contábil:** Área contábil ou área equivalente ao memorial descritivo do empreendimento
- **Área permutada:** Área permutada da unidade ou empreendimento
- **Fração real:** Fração real da unidade em relação ao total do empreendimento
- **Fração contábil:** Fração contábil do empreendimento conforme memorial descritivo.

No momento do encerramento do período, acesse a tela Rateio dos Custos.

![Imagem 1: No momento do encerramento do período, acesse a tela Rateio dos Custos.](https://ajuda.sankhya.com.br/hc/article_attachments/360083081854)

Nesta tela, é obrigatório informar a **Unidade de Custeio**: o Centro de Resultado Analítico que concentra os custos lançados até o momento e que serão rateados. Pode ser qualquer Centro de Resultado Analítico da mesma filiação, ou seja, com o mesmo Centro de Resultado Pai.

A Unidade de Custeio é a origem dos custos e não recebe parcela do rateio. Os valores são distribuídos entre os demais Centros de Resultado Analíticos com o mesmo Centro de Resultado Pai, exibidos na grade **Unidades**.

**⚠️ Atenção**

O campo **Unidade de Custeio** não aceita Centros de Resultado Sintéticos (Pai), porque as rotinas do Sankhya Om aceitam apenas Centros de Resultado Analíticos. Ao informar um Centro de Resultado Sintético, o Sankhya Om exibe a mensagem "Centro de Resultado não existe ou não pode ser usado aqui" (`CORE_E01315`).

Depois que você informar os filtros da tela, o Sankhya Om exibe, na parte superior, os Centros de Resultado do empreendimento e, na parte inferior, todos os lançamentos de compras e financeiros de despesas da Unidade de Custeio que serão rateados.

Esta rotina dispõe de duas possibilidades de rateio: uma gerencial, que efetua o rateio pelos percentuais informados no campo **"Fração real"**, e o contábil, que utiliza o percentual informado no campo **"Fração Contábil"** do Centros de Resultado.

**Nota:** A definição de rateio é um critério da empresa; somente o **"Rateio Contábil"** que torna-se obrigatório quando a empresa utilizar o módulo **"Contabilidade"** da solução.
