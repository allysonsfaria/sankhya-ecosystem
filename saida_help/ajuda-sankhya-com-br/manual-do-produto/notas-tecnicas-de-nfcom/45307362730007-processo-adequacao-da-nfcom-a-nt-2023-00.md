---
id: "45307362730007"
titulo: "Processo Adequação da NFCom à NT 2023.002 v1.00 (NFCom de Ajuste)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Notas Técnicas  > Notas Técnicas de NFCom"
atualizado_em: "2026-11-25T19:47:31Z"
---

# Processo Adequação da NFCom à NT 2023.002 v1.00 (NFCom de Ajuste)

**Módulo:** Fiscal e Contábil › Documentos Eletrônicos
**Caminho de acesso:**
Menu Principal › [Comercial › Preferências › Empresa](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045114893-Prefer%C3%AAncias-da-Empresa#SubabaNFCom) › Aba Documentos Fiscais Eletrônicos › Subaba NFCom
Menu Principal › Cadastros › [Tipo de Operação - TOP](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114-Tipos-de-Opera%C3%A7%C3%A3o-TOP)
**Versão mínima:** —

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#oque)
- [Contexto regulatório](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#contexto)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#antes)
- [O que foi alterado](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#alterado)
- [NT 2023.002 v1.00](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#v100)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#faq)

## O que é e para que serve

O **Processo Adequação da NFCom à NT 2023.002** descreve como o emissor de NFCom (Nota Fiscal Fatura de Serviço de Comunicação Eletrônica, modelo 62) do **Sankhya Om** atende à Nota Técnica 2023.002 v1.00 na emissão da **NFCom de Ajuste** (finalidade 4). Para cumprir as regras de rastreabilidade da SEFAZ, o **Sankhya Om** valida o vínculo com a NFCom de origem e gera no XML as tags `indNotaEntrada`, `chNFComAnt` e `nItemAnt`.

Este artigo **não trata** da emissão de NFCom normal, de substituição ou em contingência. Para esses casos, acesse [Procedimentos e configurações para a emissão da NFCom](https://ajuda.sankhya.com.br/hc/pt-br/articles/29711263175063-Procedimentos-e-configura%C3%A7%C3%B5es-para-a-emiss%C3%A3o-da-NFCom-Nota-Fiscal-Fatura-de-Servi%C3%A7os-de-Comunica%C3%A7%C3%A3o-Eletr%C3%B4nica).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)

## Contexto regulatório

A NT 2023.002 v1.00, publicada em outubro de 2023, define as regras de rastreabilidade da NFCom de Ajuste. A nota de ajuste precisa referenciar a NFCom de origem e os itens ajustados e indicar se o ajuste é de entrada ou de saída. A SEFAZ rejeita a NFCom de Ajuste que tiver, ao mesmo tempo, itens com CFOP (Código Fiscal de Operações e Prestações) de entrada e de saída.

**Normas de referência:** NT 2023.002 v1.00 (NFCom).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)

## Antes de começar

Confira os itens abaixo, nesta ordem.

- **Ativação da NT.** Não é necessária. A NT 2023.002 não aparece na **Sub-aba Nota Técnica NFCom**: as regras são aplicadas automaticamente na emissão da NFCom de Ajuste.
- **NFCom de origem autorizada.** A nota que você vai ajustar deve ter finalidade **Normal** ou **Ajuste** e estar **Autorizada**.
- **Configuração da TOP.** Na Aba **NF-e/NFC-e/CF-e** da **TOP (Tipo de Operação)** da nota de ajuste, a marcação **Agrupar produtos semelhantes na NF-e?** deve estar igual à da TOP da nota de origem: as duas marcadas ou as duas desmarcadas.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)

## O que foi alterado

### NT 2023.002 v1.00

Ao emitir uma NFCom de Ajuste (finalidade 4), o **Sankhya Om** aplica as regras abaixo antes de gerar o XML.

#### Vínculo obrigatório com a NFCom de origem

Você precisa selecionar a NFCom de origem (chave de 44 posições) ao emitir a NFCom de Ajuste. Sem esse vínculo, o **Sankhya Om** bloqueia a emissão e exibe um erro. O **Sankhya Om** preenche automaticamente, em todos os itens vinculados, as tags `chNFComAnt` (chave da nota de origem) e `nItemAnt` (item da nota de origem).

#### Situação da NFCom de origem

A NFCom vinculada deve ter finalidade **Normal** ou **Ajuste** e estar **Autorizada**. O **Sankhya Om** impede o vínculo com uma nota **Cancelada** ou **Substituída** e também confere a existência da nota de origem, o CNPJ do emitente e a compatibilidade do tipo de faturamento.

#### Indicador de Nota de Entrada (indNotaEntrada)

**O que faz:** identifica a NFCom de Ajuste como nota de entrada, pela tag `indNotaEntrada`. A tag é opcional e exclusiva da NFCom de Ajuste (finalidade 4).

**Como funciona:**

- Com o indicador informado, a nota é de entrada e aceita só CFOP iniciado em 1, 2 ou 3.
- Sem o indicador, a nota é de saída e aceita só CFOP iniciado em 5, 6 ou 7.
- O **Sankhya Om** valida a combinação entre o indicador e o CFOP dos itens antes do envio e exibe as mesmas rejeições do ambiente autorizador.

| **⚠️ Atenção**  Uma mesma NFCom de Ajuste não pode ter itens com CFOP de entrada e itens com CFOP de saída. Se tiver, a SEFAZ rejeita a nota. Emita um ajuste para cada sentido da operação. |
| --- |

#### Configuração igual na TOP

**O que faz:** garante que a nota de ajuste agrupe os itens da mesma forma que a nota de origem.

**Como funciona:** o **Sankhya Om** compara a marcação **Agrupar produtos semelhantes na NF-e?**, da Aba **NF-e/NFC-e/CF-e** da TOP, entre a nota de ajuste e a nota de origem. Se uma estiver marcada e a outra desmarcada, a emissão é bloqueada com a mensagem "Nota de ajuste não permitida para Tipos de Operação com configuração distinta do campo 'Agrupar produtos semelhantes na NF-e'".

**Configurações relacionadas:**

| Necessidade | Onde configurar |
| --- | --- |
| Marcação **Agrupar produtos semelhantes na NF-e?** | [Tipo de Operação - TOP](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114-Tipos-de-Opera%C3%A7%C3%A3o-TOP) › Aba NF-e/NFC-e/CF-e |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)

## Pontos de atenção

- A NFCom de Ajuste é sempre validada antes da geração do XML. Se faltar o vínculo, se a nota de origem estiver cancelada ou substituída ou se a TOP estiver configurada de forma diferente, a nota não é emitida.
- A combinação entre o **Indicador de Nota de Entrada** e o CFOP dos itens é validada antes do envio: nota de entrada aceita só CFOP iniciado em 1, 2 ou 3, e nota de saída, só CFOP iniciado em 5, 6 ou 7.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)

## Perguntas frequentes

### Posso ajustar uma NFCom cancelada ou substituída?

Não. A NFCom de origem deve estar **Autorizada** e ter finalidade **Normal** ou **Ajuste**.

### Minha NFCom de Ajuste foi bloqueada mesmo com o vínculo informado. Por quê?

Confira a marcação **Agrupar produtos semelhantes na NF-e?** nas TOPs da nota de ajuste e da nota de origem. Ela precisa estar igual nas duas.

### Como ajusto, de uma vez, itens de entrada e itens de saída?

Não é possível. Emita uma NFCom de Ajuste só com CFOP de entrada e outra só com CFOP de saída.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307362730007-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2023-002-v1-00-NFCom-de-Ajuste#sumario)
