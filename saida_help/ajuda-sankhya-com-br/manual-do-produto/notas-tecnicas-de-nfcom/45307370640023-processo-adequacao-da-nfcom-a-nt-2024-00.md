---
id: "45307370640023"
titulo: "Processo Adequação da NFCom à NT 2024.001 v1.01 (cBenef, FCP e ICMSUFDest)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Notas Técnicas  > Notas Técnicas de NFCom"
atualizado_em: "2026-11-25T19:47:31Z"
---

# Processo Adequação da NFCom à NT 2024.001 v1.01 (cBenef, FCP e ICMSUFDest)

**Módulo:** Fiscal e Contábil › Documentos Eletrônicos
**Caminho de acesso:**
Menu Principal › [Comercial › Preferências › Empresa](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045114893-Prefer%C3%AAncias-da-Empresa#SubabaNFCom) › Aba Documentos Fiscais Eletrônicos › Subaba NFCom
Menu Principal › Cadastros › [Alíquotas de ICMS](https://ajuda.sankhya.com.br/hc/pt-br/sections/34971862600599-Cadastros)
**Versão mínima:** Sankhya Om 4.35

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#oque)
- [Contexto regulatório](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#contexto)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#antes)
- [O que foi alterado](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#alterado)
- [NT 2024.001 v1.01](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#v101)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#faq)

## O que é e para que serve

O **Processo Adequação da NFCom à NT 2024.001** descreve como o emissor de NFCom (Nota Fiscal Fatura de Serviço de Comunicação Eletrônica, modelo 62) do **Sankhya Om** atende à Nota Técnica 2024.001 v1.01. Com base no cadastro de alíquotas, o **Sankhya Om** gera automaticamente no XML da NFCom o Código de Benefício Fiscal (cBenef), o ICMS desonerado, o Fundo de Combate à Pobreza (FCP) no ICMS90 e o grupo de partilha do ICMS (`ICMSUFDest`).

Este artigo **não trata** do cadastro de alíquotas nem dos códigos de benefício fiscal de cada UF. Para isso, consulte os artigos de [Cadastros](https://ajuda.sankhya.com.br/hc/pt-br/sections/34971862600599-Cadastros).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)

## Contexto regulatório

A NT 2024.001 v1.01 ajusta o leiaute da NFCom ao Manual de Orientação do Contribuinte (MOC), Anexo I. Ela cria tags de rastreabilidade do benefício fiscal e da partilha do ICMS entre UFs.

**Datas de vigência:** homologação em 26/02/2024 e produção em 11/03/2024.

**Normas de referência:** NT 2024.001 v1.01 (NFCom); MOC, Anexo I.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)

## Antes de começar

Confira os itens abaixo, nesta ordem.

- **Versão do sistema.** Confirme que o ambiente está na versão 4.35 ou superior do **Sankhya Om**.
- **Ativação da NT.** Não é necessária. A NT 2024.001 não aparece na **Sub-aba Nota Técnica NFCom**: as tags são geradas automaticamente no XML.
- **Alíquotas de ICMS.** Nas alíquotas das operações enquadradas como ICMS20, ICMS40, ICMS51 ou ICMS90, preencha o campo **Cód. Mot. Desoneração ICMS**.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)

## O que foi alterado

### NT 2024.001 v1.01

O **Sankhya Om** gera as tags abaixo automaticamente, a partir das configurações já existentes no cadastro de alíquotas.

| Frente da NT 2024.001 v1.01 | Situação | Onde ver |
| --- | --- | --- |
| Código de Benefício Fiscal e ICMS desonerado | Entregue | [Código de Benefício Fiscal (cBenef)](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#cbenef) |
| FCP no ICMS90 | Entregue | [FCP no ICMS90](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#fcp) |
| Partilha do ICMS (ICMSUFDest) | Entregue | [Partilha do ICMS](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#icmsufdest) |
| Totalizadores | Entregue | [Totalizadores](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#totais) |

#### Código de Benefício Fiscal (cBenef)

**O que faz:** inclui no XML da NFCom a tag `cBenef` e o valor do ICMS desonerado (`vICMSDeson`).

**Quando usar:** nas operações enquadradas nos grupos ICMS20, ICMS40, ICMS51 ou ICMS90.

**Como funciona:** sempre que a operação se enquadra em um desses grupos, o **Sankhya Om** gera as duas tags automaticamente. O valor desonerado depende do campo **Cód. Mot. Desoneração ICMS** do cadastro da alíquota.

| **⚠️ Atenção**  Se o campo **Cód. Mot. Desoneração ICMS** não estiver preenchido no cadastro da alíquota, o ICMS desonerado (`vICMSDeson`) sai com valor zero. |
| --- |

#### FCP no ICMS90

O XML da NFCom já informava o FCP nos grupos ICMS00 e ICMS20. Nas operações tributadas no grupo ICMS90, ele passa a informar também o percentual (`pFCP`) e o valor (`vFCP`) do FCP sempre que a regra fiscal exigir.

#### Partilha do ICMS (ICMSUFDest)

Nas operações interestaduais destinadas a consumidor final não contribuinte, o **Sankhya Om** identifica que a partilha se aplica e gera automaticamente o grupo `ICMSUFDest` no XML.

#### Totalizadores

O grupo de totais da nota (`ICMSTot`) soma os valores de desoneração ligados ao Código de Benefício Fiscal nos grupos ICMS90 e ICMS51.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)

## Pontos de atenção

- Todas as tags desta NT são geradas a partir do cadastro de alíquotas. O XML reflete o que estiver configurado lá, sem campo novo na emissão da nota.
- O grupo `ICMSUFDest` só é gerado em operação interestadual com consumidor final não contribuinte.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)

## Perguntas frequentes

### Por que o ICMS desonerado saiu zerado na minha NFCom?

Porque o campo **Cód. Mot. Desoneração ICMS** não está preenchido na alíquota usada na operação. Preencha o campo, recalcule a nota e reenvie.

### Preciso informar o cBenef manualmente na nota?

Não. O **Sankhya Om** gera a tag automaticamente quando a operação se enquadra nos grupos ICMS20, ICMS40, ICMS51 ou ICMS90.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45307370640023-Processo-Adequa%C3%A7%C3%A3o-da-NFCom-%C3%A0-NT-2024-001-v1-01-cBenef-FCP-e-ICMSUFDest#sumario)
