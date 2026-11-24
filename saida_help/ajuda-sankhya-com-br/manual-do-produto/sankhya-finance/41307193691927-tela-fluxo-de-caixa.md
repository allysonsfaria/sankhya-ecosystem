---
id: "41307193691927"
titulo: "Tela Fluxo de caixa"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa"
trilha: "Manual do Produto > Financeiro e Patrimônio > Sankhya Finance"
atualizado_em: "2026-11-19T17:31:16Z"
rotulos: ["Relatórios", "Análise Financeira", "Movimentação Financeira", "Financeiro", "Fluxo de Caixa"]
---

# Tela Fluxo de caixa

Módulo: Financeiro
Caminho de acesso: Menu Principal › Sankhya Finance › Fluxo de caixa

Esta tela está disponível exclusivamente para clientes Sankhya Cloud.

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#oque)
- [Filtros disponíveis](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#filtros)
- [Indicadores](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#indicadores)
- [Fluxo Projetado](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#projetado)
- [Insights](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#insights)
- [Resultado mensal](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#mensal)
- [Fluxo líquido mensal por natureza](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#liquido-natureza)
- [Fluxo por natureza](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#natureza)
- [Análise de Aging](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#aging)
- [Distribuição por banco](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#banco)
- [Detalhamento ao clicar nos gráficos](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#detalhamento)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#pontos)

## O que é e para que serve

O **Fluxo de caixa** reúne entradas e saídas em uma visão integrada, com projeção de curto prazo, distribuição por natureza e análise de vencimentos. Use esta tela para responder se o caixa se sustenta nos próximos dias, de onde vem e para onde vai o dinheiro, e qual o prazo até o vencimento dos valores a receber e a pagar. A tela é de consulta: não realiza lançamentos nem permite editar títulos.

Ela faz parte do conjunto de telas do Sankhya Finance; para entender como se encaixa na solução completa, consulte o [Guia Sankhya Finance](https://ajuda.sankhya.com.br/hc/pt-br/articles/41301087909655-Guia-Sankhya-Finance).

---

## Filtros disponíveis

Abra o painel de filtros pelo ícone no canto superior esquerdo. O indicador numérico ao lado do ícone mostra quantos filtros estão ativos. Todas as opções abaixo ficam reunidas no mesmo painel de filtro.

### Filtros principais

| **Filtro** | **O que faz** |
| --- | --- |
| **Período** | Intervalo de datas analisado. Nos gráficos, o título entra pela data de vencimento, inclusive quando já foi baixado: ele aparece no mês em que venceu, e não no mês em que foi pago. Com **Considerar float** ligado, vale o vencimento somado aos dias de carência do tipo de título. Com o Período em branco, a tela usa o ano atual |
| **Contas bancárias** | Restringe às contas selecionadas. Em branco, considera todas as contas ativas |
| **Empresa** | Restringe às empresas selecionadas |
| **Naturezas** | Restringe às naturezas selecionadas |
| **Centro de Resultado** | Restringe por centro de resultado |

### O que incluir

Defina quais tipos de lançamento entram nos gráficos e indicadores:

| **Opção** | **O que acrescenta** |
| --- | --- |
| **Recebidos** | Entradas já efetivadas |
| **Pagos** | Saídas já efetivadas |
| **A receber** | Entradas ainda não efetivadas |
| **A pagar** | Saídas ainda não efetivadas |
| **Previstos** | Lançamentos previstos, ainda não confirmados |
| **Saldo inicial** | Saldo das contas bancárias no início do período |

**⚠️ Atenção**

Ao menos uma dessas opções precisa estar marcada. Sem nenhuma, a tela não tem o que exibir.

### Opções de cálculo

Além de definir o que incluir, ajuste como os valores são calculados:

| **Opção** | **Efeito** |
| --- | --- |
| **Incluir contas inativas** | Considera também as contas bancárias desativadas |
| **Desconsiderar antecipação** | Exclui os títulos que participaram de antecipação bancária |
| **Considerar float** | Soma os dias de carência do tipo de título à data de vencimento |
| **Valores líquidos** | Usa o valor final do título, com acréscimos e deduções, em vez do valor bruto |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Indicadores

Quatro cards no topo resumem o período filtrado.

![Indicadores · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541594005655)

| **Indicador** | **O que mostra** |
| --- | --- |
| Total Entradas | Soma dos valores efetivamente recebidos no período |
| Total Saídas | Soma dos valores efetivamente pagos no período |
| Resultado do período | Total Entradas menos Total Saídas |
| Saldo atual das contas | Saldo consolidado das contas bancárias consideradas |

Total Entradas e Total Saídas usam a data da baixa dentro do Período. O Saldo atual das contas é o saldo das contas na data final do Período (o último saldo registrado até essa data). Com o Período terminando hoje, é o saldo de hoje.

**⚠️ Atenção**

Os gráficos usam a data de vencimento, e os cards Total Entradas e Total Saídas usam a data da baixa. Por isso, o mesmo título pode aparecer em meses diferentes. Exemplo: uma receita que vence em 10/10 e é recebida em 05/11 aparece em outubro nos gráficos e em novembro no card Total Entradas.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Fluxo Projetado

Projeta o saldo dos próximos dias a partir dos títulos em aberto, para você antecipar se o caixa corre risco de ficar negativo.

![Fluxo Projetado · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541609273623)

A projeção parte do saldo atual e soma, dia a dia, os títulos em aberto conforme o vencimento. Título a receber aumenta o saldo; título a pagar reduz. A curva começa sempre na data atual.

**Controles**

- **Caixa** ou **Competência** — define o regime da projeção.
- **7**, **15**, **30** ou **90 dias** — define o horizonte projetado.

**Faixa de resultado** — acima do gráfico, uma faixa informa se o saldo se sustenta no horizonte escolhido. Quando a projeção indica saldo negativo, a faixa aponta a data prevista e alerta para o risco de ruptura de caixa.

**⚠️ Atenção**

O Fluxo Projetado considera apenas os filtros de **Contas bancárias** e **Empresa**. Os demais filtros da tela não o afetam. Isso está indicado no próprio painel.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Insights

O painel Insights traz leituras automáticas sobre os dados financeiros da empresa.

![Insights · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541609274263)

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Resultado mensal

O gráfico **Resultado Mensal — Entradas vs Saídas** mostra, mês a mês, as entradas em barras verdes, as saídas em barras vermelhas e o Resultado do mês (entradas menos saídas daquele mês) em linha. O Resultado do mês não é o saldo bancário e não acumula de um mês para o outro. Cada título entra no mês do seu vencimento.

![Resultado mensal — Entradas vs Saídas · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541594008343)

Clique em uma barra para abrir os títulos do mês.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Fluxo líquido mensal por natureza

Mostra a evolução mês a mês das 5 naturezas com maior movimento no período, em linhas. O valor de cada mês é o que entrou menos o que saiu naquela natureza, pelo vencimento.

![Fluxo líquido mensal por natureza · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541609274519)

Cada linha é uma natureza. Use o gráfico para acompanhar tendência por categoria e identificar a natureza responsável por um salto ou uma queda no mês.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Fluxo por natureza

Mostra o total movimentado por natureza no período, em barras horizontais, separando entradas de saídas pela cor.

![Fluxo por natureza · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541609278103)

Clique em uma barra para abrir o detalhamento com os títulos daquela natureza.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Análise de Aging — Recebimentos e Pagamentos

Mostra, para os títulos em aberto, quantos dias faltam até o vencimento.

![Análise de Aging · 09/2026](https://ajuda.sankhya.com.br/hc/article_attachments/43541594009495)

| **Faixa** | **O que representa** |
| --- | --- |
| A vencer (hoje) | Vence hoje |
| 1-30 dias | Vence nos próximos 1 a 30 dias |
| 31-60 dias | Vence nos próximos 31 a 60 dias |
| 61-90 dias | Vence nos próximos 61 a 90 dias |
| 90+ dias | Vence daqui a mais de 90 dias |

Títulos já vencidos não aparecem. Entram só títulos com vencimento entre hoje e a data final do Período; se o Período termina antes de hoje, o gráfico fica vazio.

**ℹ️ Nota**

As cinco faixas são sempre exibidas, mesmo quando vazias, para facilitar a comparação visual.

Clique em uma barra para abrir o detalhamento com os títulos da faixa.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Distribuição por banco

Gráfico de rosca com a participação de cada banco no saldo total, acompanhado da tabela detalhada. Considera as contas com títulos no Período e mostra o saldo de cada conta na data final do Período.

Use o painel para apoiar decisões de transferência entre contas e identificar concentração em um único banco.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Detalhamento ao clicar nos gráficos

Os gráficos com detalhamento abrem uma janela com o recorte clicado. A janela apresenta três cards de resumo — tipo, total de títulos e valor total — seguidos da lista paginada, com as colunas título, parceiro, natureza, data de negociação, vencimento, valor líquido e situação.

**ℹ️ Nota**

A Distribuição por banco é a única que exibe entradas e saídas juntas na mesma lista.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41307193691927-Tela-Fluxo-de-caixa#sumario)

---

## Pontos de atenção

- O Fluxo Projetado tem filtros próprios: ele responde apenas a Contas bancárias e Empresa. Se você filtrar por natureza ou centro de resultado e o gráfico não mudar, é esse o motivo.
- Os indicadores de topo são realizados: Total Entradas e Total Saídas somam apenas o que foi baixado. O que está a vencer aparece na projeção e no aging, não nesses cards.
- Saldo atual das contas mostra o saldo na data final do Período. Se o Período termina no passado, o card mostra o saldo daquela data.
- Ao menos uma opção de inclusão precisa estar marcada. Com todas desmarcadas, a tela fica sem dados.
