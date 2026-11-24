---
id: "44999694926487"
titulo: "Tela Consulta de Tabelas de Combustíveis — Reforma Tributária"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria"
trilha: "Manual do Produto > Fiscal e Contábil > Reforma Tributária > Cadastro de impostos"
atualizado_em: "2026-11-13T11:51:41Z"
---

# Tela Consulta de Tabelas de Combustíveis — Reforma Tributária

**Módulo:** Fiscal
**Caminho de acesso:** Menu Principal › Livros Fiscais › Cadastros › Consulta de Tabelas de Combustíveis (Reforma Tributária)
**Versão mínima:** Módulo Livros Fiscais 5.53.0

**Você encontra neste artigo:**

| [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#o-que-%C3%A9-e-para-que-serve)  [Grade de consulta](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#grade-de-consulta)  [Aba Identificação](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#aba-identifica%C3%A7%C3%A3o)  [Aba Combustíveis Sujeitos à Tributação Monofásica](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#aba-combust%C3%ADveis-sujeitos-%C3%A0-tributa%C3%A7%C3%A3o-monof%C3%A1sica) | [Aba Índice de Mistura](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#aba-%C3%ADndice-de-mistura)  [Aba Valores de Referência](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#aba-valores-de-refer%C3%AAncia)  [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#pontos-de-aten%C3%A7%C3%A3o)  [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/44999694926487-Tela-Consulta-de-Tabelas-de-Combust%C3%ADveis-Reforma-Tribut%C3%A1ria#perguntas-frequentes) |
| --- | --- |

---

## O que é e para que serve

A tela **Consulta de Tabelas de Combustíveis (Reforma Tributária)** exibe, por produto ANP, os parâmetros de referência usados no cálculo da tributação monofásica de combustíveis: a alíquota Ad Rem do ICMS vigente, o percentual obrigatório de mistura de biocombustível, os valores de referência do combustível fóssil e do biocombustível, e as alíquotas Ad Rem e Ad Valorem de IBS e CBS por tributo. Ela é **somente consulta** — não permite cadastrar, editar ou excluir nenhum valor, e não substitui a parametrização feita nas telas de Alíquotas de IBS e CBS.

| **ℹ️ Nota**  "Somente informativo. A configuração das alíquotas Ad Rem e Ad Valorem deve ser feita na tela de Alíquotas de IBS e CBS." O sistema usa automaticamente a divisão entre combustível fóssil e biocombustível, os campos do Índice de Mistura e os Valores de Referência. Você configura, na tela de Alíquotas de IBS e CBS, as alíquotas Ad Rem e Ad Valorem, junto com o CST e o `cClassTrib`, para tratar cada exceção de forma adequada. |
| --- |

---

## Grade de consulta

A grade exibe uma linha por produto ANP sujeito à tributação monofásica. Use os filtros no topo para localizar um produto específico.

- **Ativo** — filtra por situação do registro (padrão: Sim).
- **Produto ANP** — filtra por código ou descrição do produto.
- **Vigência** — filtra por período de vigência.

Colunas exibidas na grade:

- **Código do Produto ANP** — código oficial ANP do combustível.
- **Descrição** — nome do produto.
- **Origem do Combustível** — classificação ANP de origem do produto, quando aplicável.
- **Unidade Tributável** — unidade de medida usada no cálculo (ex.: L, KG).
- **Alíquota Ad Rem do ICMS** — alíquota Ad Rem do ICMS vigente para o produto, mantida como referência histórica.
- **Data Início da Vigência** e **Data Fim da Vigência** — período de vigência do registro.
- **Ativo** — indica se o registro está vigente.

![Grade da tela Consulta de Tabelas de Combustíveis com os filtros Ativo, Produto ANP e Vigência e uma linha por produto…](https://ajuda.sankhya.com.br/hc/article_attachments/44999725551255)

Clique duas vezes em uma linha para abrir o registro e consultar os detalhes nas abas Identificação, Combustíveis Sujeitos à Tributação Monofásica, Índice de Mistura e Valores de Referência.

---

## Aba Identificação

### Produto ANP

- **Código do Produto ANP** — código oficial ANP do combustível (obrigatório).
- **Descrição** — nome do produto (obrigatório).
- **Origem do Combustível** — classificação ANP de origem do produto, quando aplicável.
- **Unidade Tributável** — unidade de medida usada no cálculo (ex.: L, KG).
- **Alíquota Ad Rem do ICMS** — alíquota Ad Rem do ICMS vigente para o produto, mantida como referência histórica.

### Vigência

- **Data Início da Vigência** e **Data Fim da Vigência** — período de vigência do registro.
- **Data/Hora Alteração** — data e hora da última atualização do registro.

### Situação

- **Ativo** — indica se o registro está vigente.

![Aba Identificação de um registro da Consulta de Tabelas de Combustíveis, com as seções Produto ANP, Vigência e Situação](https://ajuda.sankhya.com.br/hc/article_attachments/44999686477207)

---

## Aba Combustíveis Sujeitos à Tributação Monofásica

Reúne os parâmetros de referência por tributo (IBS e CBS) e por componente do combustível (produto, combustível fóssil e biocombustível), nos dois regimes de cálculo — Ad Rem e Ad Valorem.

### Ad Rem (R$ por unidade)

- **Alíquota Ad Rem IBS - Produto** (R$/unidade)
- **Alíquota Ad Rem IBS - Combustível Fóssil**
- **Alíquota Ad Rem IBS - Biocombustível**
- **Alíquota Ad Rem CBS - Produto**
- **Alíquota Ad Rem CBS - Combustível Fóssil**
- **Alíquota Ad Rem CBS - Biocombustível**

### Ad Valorem (%)

- **Alíquota IBS - Produto** (%)
- **Alíquota IBS - Combustível Fóssil** (%)
- **Alíquota IBS - Biocombustível** (%)
- **Alíquota CBS - Produto** (%)
- **Alíquota CBS - Combustível Fóssil** (%)
- **Alíquota CBS - Biocombustível** (%)

| **ℹ️ Nota**  As alíquotas Ad Rem e Ad Valorem do Biocombustível desta aba alimentam automaticamente o cálculo do ajuste de mistura (`gpBioDiferença`) na NF-e da distribuidora, quando o percentual efetivo de mistura do produto (`pBio`) diverge do percentual obrigatório (`pBioObrig`, aba Índice de Mistura). As demais alíquotas desta aba servem de referência para o motor de cálculo. |
| --- |

![Aba Combustíveis Sujeitos à Tributação Monofásica, com as alíquotas Ad Rem e Ad Valorem de IBS e CBS por produto,…](https://ajuda.sankhya.com.br/hc/article_attachments/44999725622167)

---

## Aba Índice de Mistura

- **Mistura Obrigatória de Biocombustível** (%) — percentual obrigatório de mistura de biocombustível (etanol anidro) definido pela IT 2025.004 (`pBioObrig`). Usado automaticamente pelo motor de cálculo para apurar a diferença em relação ao percentual efetivo de mistura do produto (`pBio`, cadastrado no campo **Percentual do Índice de Mistura**, na guia Combustível do cadastro do produto).

![Aba Índice de Mistura, com o campo Mistura Obrigatória de Biocombustível](https://ajuda.sankhya.com.br/hc/article_attachments/44999700522263)

---

## Aba Valores de Referência

- **Valor de Referência do Combustível** — valor de referência (R$) usado como base monetária no cálculo Ad Valorem do ajuste de mistura, para o combustível fóssil.
- **Valor de Referência do Biocombustível** — valor de referência (R$) usado como base monetária no cálculo Ad Valorem do ajuste de mistura, para o biocombustível.

![Aba Valores de Referência, com os campos Valor de Referência do Combustível e Valor de Referência do Biocombustível](https://ajuda.sankhya.com.br/hc/article_attachments/44999717345815)

---

## Pontos de atenção

- **Somente leitura:** não há botões de cadastrar, editar ou excluir nesta tela.
- **Atualização automática:** o percentual obrigatório de mistura (`pBioObrig`), os valores de referência (`vRefBioComb`) e as alíquotas desta tela são atualizados conforme a IT 2025.004 e a tabela do comitê — não dependem de cadastro manual.
- **Configuração real do IBS/CBS:** continua nas telas de Alíquotas de IBS e Alíquotas de CBS, nas seções IBS Monofásico e CBS Monofásica, incluindo CST e `cClassTrib`.

---

## Perguntas frequentes

### Por que não consigo editar os valores desta tela?

Porque ela é somente consulta. Os parâmetros exibidos aqui são de referência — para configurar o cálculo do IBS e do CBS monofásicos, acesse as telas de Alíquotas de IBS e Alíquotas de CBS.

### Onde configuro as alíquotas Ad Rem e Ad Valorem usadas no cálculo de IBS/CBS?

Nas telas de [Alíquotas de IBS](https://ajuda.sankhya.com.br/hc/pt-br/articles/33820442146199-Tela-Cadastro-de-Al%C3%ADquotas-IBS-Reforma-Tribut%C3%A1ria#sec-ibs-monofasico) e [Alíquotas de CBS](https://ajuda.sankhya.com.br/hc/pt-br/articles/33822014543895-Tela-Cadastro-de-Al%C3%ADquotas-CBS-Reforma-Tribut%C3%A1ria#sec-cbs-monofasica), nas seções IBS Monofásico e CBS Monofásica, junto com o CST e o `cClassTrib`.

### O que é a Mistura Obrigatória de Biocombustível?

É o percentual de mistura de biocombustível (etanol anidro) exigido pela IT 2025.004 para cada produto (`pBioObrig`). O sistema compara esse percentual com o percentual efetivo de mistura do produto para apurar o ajuste de mistura na NF-e da distribuidora.

### Qual a relação entre esta tela e o campo "Percentual do Índice de Mistura" do produto?

O percentual efetivo de mistura do produto (`pBio`) é cadastrado na guia Combustível do cadastro do produto. Esta tela mostra o percentual **obrigatório** (`pBioObrig`); a diferença entre os dois é o que o sistema usa para calcular o ajuste de mistura.
