---
id: "43941854197527"
titulo: "Processo Adequação da DANFE à NT 2026.010 (Reforma Tributária)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Notas Técnicas  > Notas Técnicas de NFe e NFCe"
atualizado_em: "2026-11-30T13:43:42Z"
---

# Processo Adequação da DANFE à NT 2026.010 (Reforma Tributária)

**Módulo:** Fiscal e Contábil › Documentos Fiscais Eletrônicos
**Caminho de acesso:**
Menu Principal › Comercial › Arquivo › Cadastros › Modelo de Impressão (modelos de DANFE retrato e paisagem, botão **Baixar Modelos Padrões**)
Menu Principal › Comercial › Preferências › Empresa (ou Financeiro › Preferências › Empresa) › [Preferências da Empresa](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045114893) › aba NF-e/NFC-e › campo Relatório Formatado DANFE
**Versão mínima:** Módulo ERP Core 5.30.2 · Sankhya Om 4.36 e 4.35b935

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#oque)
- [Contexto regulatório](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#contexto)
- [Antes de começar: o que configurar para a NT funcionar](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#antes)
- [O que foi alterado](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#alterado)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#faq)

## O que é e para que serve

O **Processo Adequação da DANFE à NT 2026.010** descreve como o **Sankhya Om** passa a imprimir o DANFE — a representação gráfica da NF-e modelo 55, nos formatos retrato e paisagem — no leiaute oficial da Reforma Tributária, com os totais e os valores por item de **IBS**, **CBS** e **Imposto Seletivo (IS)**, em conformidade com a Nota Técnica 2026.010 v1.00. Ele vale para toda empresa que emite NF-e modelo 55 e orienta a troca do modelo de impressão que a empresa já usa.

Este artigo **não trata** da geração e autorização da NF-e com os campos da Reforma — esta entrega é só de leiaute de impressão, os campos já saem no XML autorizado hoje; do **QR Code** no DANFE, que fica para uma NT futura; do **DANFE Simplificado**, da **Etiqueta**, da **NFC-e** e dos modelos de **Nota/Pedido**; nem do DANFE da nota recebida de fornecedor (consulta, importação de XML e MD-e), que fica em melhorias futuras (ver [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#atencao)).

## Contexto regulatório

A NT 2026.010 v1.00 (ENCAT/RFB) define o leiaute oficial do DANFE da NF-e modelo 55 com os tributos da Reforma Tributária. A adequação é só de leiaute: os valores de IBS, CBS e IS, a classificação tributária, a redução de alíquota e a monofasia já saem no XML autorizado guardado na nota — o DANFE passa a lê-los e a exibi-los, sem alterar o cálculo nem a emissão da NF-e. Pela NT (item 4.4), o DANFE **não cria, não infere e não imprime campo sem dado** no XML.

| Bloco do DANFE | Campos do XML | Onde aparece |
| --- | --- | --- |
| Total do IBS/CBS/IS | `vIBSUF`, `vIBSMun`, `vCBS`, `vIS`, `vIBSMono`, `vCBSMono`, `vIBSMonoReten`, `vCBSMonoReten` | Área de totais, sempre impresso, logo após o bloco ICMS/IPI |
| Quadro do emitente | `CRT`, `tpRegimeIBSCBS` | Código do Regime Tributário, e área do Tipo de Regime de Apuração (reservada e ligada à informação) |
| Item da nota | `cClassTrib`, `vBC`, `pIBSUF`, `pIBSMun`, `pCBS`, `vBCIS`, `pIS`, `pAliqEfet` | Classificação tributária, base, alíquota e valor de IBS UF, IBS Município, CBS e IS, por item |

| **ℹ️ Nota**  A NT 2026.010 não prevê período de teste em homologação: o prazo de implantação é direto em produção, em **01/12/2026**. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#sumario)

## Antes de começar: o que configurar para a NT funcionar

O DANFE não vem embutido na versão do Sankhya Om: atualizar a versão do ERP não troca o DANFE automaticamente. Toda empresa que emite NF-e modelo 55 precisa trocar os arquivos do relatório do DANFE pelos do modelo novo. Siga os itens abaixo, nesta ordem.

1. **Versão do sistema.** Confirme que o ambiente está no **Módulo ERP Core** 5.30.2 ou superior.
2. **Baixe o modelo novo.** Em **Modelo de Impressão** (**Comercial › Arquivo › Cadastros**), use o botão **Baixar Modelos Padrões** e utilize o modelo **DANFE 4.0** — é esse que traz o leiaute da NT 2026.010, nos formatos retrato e paisagem.
3. **Personalização existente.** Com modelo personalizado, refaça a personalização sobre o modelo novo baixado — o Sankhya Om não atualiza um modelo personalizado sozinho.
4. **Cadastre o modelo novo em separado.** Recomendamos criar um **novo registro** em **Modelo de Impressão** para o modelo da NT 2026.010, em vez de sobrepor os arquivos do modelo que a empresa já usa. Assim o modelo atual fica preservado — útil para reimprimir notas antigas no leiaute anterior, se precisar — e a troca fica só em apontar o campo **Relatório Formatado DANFE** (aba **NF-e/NFC-e** de **Preferências da Empresa**) para o registro novo. As demais configurações das Preferências da Empresa não mudam.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#sumario)

## O que foi alterado

### Bloco de totais do IBS/CBS/IS

O DANFE passa a trazer o bloco **Total do IBS/CBS/IS**, logo após o bloco de ICMS/IPI, com os 8 valores da NT (`vIBSUF`, `vIBSMun`, `vCBS`, `vIS`, `vIBSMono`, `vCBSMono`, `vIBSMonoReten` e `vCBSMonoReten`). Esse bloco é **sempre impresso**, mesmo na nota sem IBS, CBS ou IS: o campo sem informação na nota fica em branco, e o que vem com zero sai **0,00**. Nenhum valor é inventado.

### Quadro do emitente: Regime Tributário

O quadro do emitente passa a trazer o **Código do Regime Tributário** (`CRT`) e uma área reservada para o **Tipo de Regime de Apuração** (`tpRegimeIBSCBS`), ligada a essa informação. Essa área fica **vazia** enquanto a nota não trouxer o campo — a emissão desse dado depende de uma frente externa a esta entrega.

### Campos por item

Cada item da nota passa a trazer a **classificação tributária** (`cClassTrib`), a **base** (`vBC`, `vBCIS`), a **alíquota** e o **valor** do **IBS UF** (`pIBSUF`), do **IBS Município** (`pIBSMun`), do **CBS** (`pCBS`) e do **Imposto Seletivo** (`pIS`). Quando há redução de alíquota, o item imprime a **alíquota efetiva** (`pAliqEfet`); nos demais casos, imprime a alíquota vigente.

### Quadros facultativos

Os quadros de **FCP**, **DIFAL**, tributo **monofásico**, **ISSQN**, **fatura/duplicatas** e **transporte** só aparecem quando há dado correspondente no XML.

Por padrão, as duplicatas do quadro de fatura continuam vindo do **financeiro**, como hoje. Para que o quadro venha do XML, é preciso ligar um parâmetro, explicado no artigo de ajuda. Sem esse parâmetro ligado, uma renegociação ou baixa feita depois da emissão pode mostrar parcelas diferentes das que estão no XML.

### Canhoto

O canhoto pode ser suprimido por um parâmetro do próprio modelo de impressão. No leiaute **retrato**, a faixa do canhoto some sem deixar espaço em branco; no **paisagem**, a faixa fica em branco.

### Leiautes retrato e paisagem

Os dois leiautes trazem os mesmos campos desta NT. O **retrato** é a referência principal; o **paisagem** é o formato alternativo.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#sumario)

## Pontos de atenção

- **Nota com muitos itens.** A nota longa pode ganhar página com os campos novos por item. A fonte **não** é reduzida automaticamente para evitar isso — qualquer ajuste de medição volta para o PM avaliar.
- **Modelo personalizado não se atualiza sozinho.** Quem personalizou o DANFE precisa baixar o modelo novo e refazer a personalização sobre ele — o modelo personalizado atual não muda por conta própria.
- **Cadastre o modelo novo em separado, sem sobrepor o existente.** Recomendamos criar um registro novo em Modelo de Impressão para o leiaute da NT 2026.010, em vez de substituir os arquivos do modelo atual. Isso preserva o modelo anterior disponível para reimprimir notas antigas, e volta a trocar de modelo só reapontando o campo Relatório Formatado DANFE.
- **Tipo de Regime de Apuração vazio.** A área reservada para esse campo no quadro do emitente só deixa de ficar vazia quando a NF-e passar a emitir essa informação — depende de uma frente fora desta entrega.
- **DANFE da nota recebida de fornecedor não muda.** Consulta, importação de XML e MD-e continuam sem os tributos da Reforma; fica para melhoria futura.
- **Campo faltando no XML.** Se algum cenário do checklist mostrar campo faltando no XML autorizado, a correção é na emissão da NF-e, não no DANFE.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/43941854197527-Processo-Adequa%C3%A7%C3%A3o-da-DANFE-%C3%A0-NT-2026-010-Reforma-Tribut%C3%A1ria#sumario)

## Perguntas frequentes

### Preciso fazer alguma coisa para receber o novo DANFE?

Sim. Toda empresa que emite NF-e modelo 55 troca os arquivos do relatório do DANFE pelos do modelo novo, seguindo o artigo de ajuda. Nenhuma configuração muda nas Preferências da Empresa, e atualizar a versão do ERP não troca o DANFE automaticamente.

### Por que não manter um DANFE com leiaute próprio?

O DANFE é a representação gráfica do que o governo emite nos portais. Um leiaute próprio diverge do documento oficial.

### Personalizei o modelo de DANFE. O que acontece com a minha personalização?

Ela não muda sozinha. Baixe o modelo novo, refaça a personalização sobre ele e cadastre-o como um registro novo em Modelo de Impressão, em vez de sobrepor o modelo atual — assim o modelo personalizado de hoje fica preservado.

### E se a nota não tiver IBS, CBS ou IS, ou tiver só parte deles?

O bloco de totais aparece sempre. O campo sem informação na nota fica em branco, o que vem com zero sai 0,00, e os quadros facultativos só aparecem com dado. Nada é inventado.

### Uma nota antiga, reimpressa depois da troca, sai no leiaute novo?

Sim, porque o campo Relatório Formatado DANFE passa a apontar para o modelo novo. Os campos que essa nota não tinha ficam em branco. Para reimprimir no leiaute anterior, aponte esse campo de volta para o modelo antigo — por isso recomendamos cadastrá-lo como um registro novo, sem sobrepor o modelo existente.

### A fatura do DANFE sai do XML?

Por padrão, não: as duplicatas continuam vindo do financeiro, como hoje. Para sair do XML, ligue o parâmetro explicado no artigo de ajuda — sem ele, uma renegociação ou baixa feita depois da emissão pode mostrar parcelas diferentes das do XML.

### Dá para tirar o canhoto do DANFE?

Sim, por um parâmetro do próprio modelo. No retrato, a faixa do canhoto some sem deixar espaço; no paisagem, ela fica em branco.

### O DANFE da nota que recebo de fornecedor também muda?

Não nesta entrega. Ele segue sem IBS/CBS/IS e está em melhorias futuras.

### E o QR Code?

Fica para outra Nota Técnica, fora desta entrega.
