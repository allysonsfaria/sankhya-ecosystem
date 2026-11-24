---
id: "45237684736663"
titulo: "Como enviar a exigibilidade suspensa do ISS na NFS-e"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Documentos Fiscais Eletrônicos > NFS-e"
atualizado_em: "2026-11-23T13:38:50Z"
---

# Como enviar a exigibilidade suspensa do ISS na NFS-e

**Módulo:** Fiscal › NFS-e
**Caminho de acesso:** Comercial › Arquivo › Cadastros › Natureza de Operação
Comercial › Arquivo › Cadastros › Tipos de Operação - TOP › aba NFS-e
Configurações › Cadastros › Endereços › Cidades › aba NFS-e
**Versão mínima:** Sankhya Om 4.35 (erpCore 5.26.6 · mgeliv 5.51.4)

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#oque)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#antes)
- [Como configurar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#configurar)
- [Quando a informação é enviada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#quando)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#pontos)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#faq)

**Telas relacionadas**

- [Natureza de Operação - Configuração e Emissão](https://ajuda.sankhya.com.br/hc/pt-br/articles/39151279595159)
- [Tipos de Operação - TOP](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114)
- [Cidades](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045110913)
- [Configurações gerais para NFS-e](https://ajuda.sankhya.com.br/hc/pt-br/articles/360047599473)

## O que é e para que serve

Quando o ISS de um serviço está com a exigibilidade suspensa por decisão judicial ou por procedimento administrativo, alguns municípios exigem que a NFS-e informe o tipo da suspensão e o número do processo. Sem essa informação, a prefeitura pode rejeitar a nota ou considerar o ISS devido.

Com esta configuração, o Sankhya Om envia o tipo da suspensão e o número do processo na NFS-e emitida pelo Nota Gateway, somente para as cidades em que você ligar a opção. Nas demais cidades, a nota continua sendo emitida como hoje.

A configuração envolve três telas:

- **Natureza de Operação:** indica se a natureza representa uma suspensão e de que tipo.
- **Tipos de Operação - TOP:** guarda o número do processo.
- **Cidades:** liga o envio para o município que exige a informação.

## Antes de começar

Confira se:

- A empresa emite NFS-e pelo Nota Gateway na cidade em questão.
- O município exige a informação da exigibilidade suspensa. Consulte as regras da prefeitura.
- Você tem o número do processo judicial ou administrativo que suspendeu a exigibilidade do ISS.

| **ℹ️ Nota**  O recurso depende das duas atualizações: erpCore 5.26.6 e mgeliv 5.51.4 ou superiores. Com apenas o erpCore atualizado, os campos aparecem nas telas, mas a NFS-e ainda não envia a exigibilidade suspensa. Com apenas o mgeliv atualizado, a nota é emitida como antes. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#sumario)

## Como configurar

### 1. Marque a natureza de operação como suspensa

1. Acesse **Comercial › Arquivo › Cadastros › Natureza de Operação**.
2. Abra a natureza usada nas notas com exigibilidade suspensa.
3. No campo **Exigibilidade suspensa**, selecione o tipo da suspensão:

   - **Suspensa por decisão judicial**
   - **Suspensa por procedimento administrativo**
4. Salve.

Todas as naturezas, inclusive as que já vêm no sistema, começam com **Não se aplica**. Para conhecer os demais campos da tela, acesse [Natureza de Operação - Configuração e Emissão](https://ajuda.sankhya.com.br/hc/pt-br/articles/39151279595159).

![Tela Natureza de Operação com a natureza 07 aberta e o campo Exigibilidade suspensa ao lado de Imune/Isenta, com a dica…](https://ajuda.sankhya.com.br/hc/article_attachments/45237746649623)

Campo Exigibilidade suspensa na Natureza de Operação. Captura: 10/2026

![Lista do campo Exigibilidade suspensa com as opções Suspensa por procedimento administrativo, Suspensa por decisão…](https://ajuda.sankhya.com.br/hc/article_attachments/45237738448023)

Opções do campo Exigibilidade suspensa. Captura: 10/2026

| **⚠️ Atenção**  O que define se a natureza é de suspensão é o campo **Exigibilidade suspensa**, e não o código ou a descrição da natureza. Uma natureza com a descrição "Exigibilidade suspensa", mas com o campo em **Não se aplica**, não envia a informação. |
| --- |

### 2. Informe o número do processo na TOP

1. Acesse **Comercial › Arquivo › Cadastros › Tipos de Operação - TOP**.
2. Abra a TOP usada nas notas de serviço com exigibilidade suspensa e vá até a aba **NFS-e**.
3. No campo **Número do processo**, informe o número do processo judicial ou administrativo.
4. Salve.

O campo **Número do processo** fica sempre disponível, qualquer que seja o **Cód. Natureza Oper. ISS (NFS-e)** selecionado, e mantém o valor quando você troca a natureza. O número é enviado completo, do jeito que foi digitado.

![Aba NFS-e da TOP com o campo Número do processo preenchido logo abaixo de Cód. Natureza Oper. ISS (NFS-e)](https://ajuda.sankhya.com.br/hc/article_attachments/45237731949207)

Campo Número do processo na aba NFS-e da TOP. Captura: 10/2026

### 3. Ligue o envio na cidade

1. Acesse **Configurações › Cadastros › Endereços › Cidades**.
2. Abra a cidade que exige a informação e vá até a aba **NFS-e**.
3. Ligue a opção **Enviar exigibilidade suspensa no Json?**, logo abaixo de **Gerar Código Natureza Operação ISS no Json**.
4. Salve.

A opção vem desligada em todas as cidades. Para conhecer as demais opções da aba, acesse [Cidades](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045110913-Cidades#abanfs-e).

![Aba NFS-e da tela Cidades com a opção Enviar exigibilidade suspensa no Json? abaixo de Gerar Código Natureza Operação…](https://ajuda.sankhya.com.br/hc/article_attachments/45237758421271)

Opção Enviar exigibilidade suspensa no Json? na aba NFS-e de Cidades. Captura: 10/2026

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#sumario)

## Quando a informação é enviada

A NFS-e leva o tipo da suspensão e o número do processo somente quando as três condições abaixo acontecem juntas. Se faltar qualquer uma delas, a nota é emitida normalmente, sem essa informação.

| **Enviar exigibilidade suspensa no Json? (Cidades)** | **Exigibilidade suspensa (Natureza de Operação)** | **Número do processo (TOP)** | **Resultado na NFS-e** |
| --- | --- | --- | --- |
| Ligada | Suspensa por decisão judicial | Preenchido | Envia a suspensão por decisão judicial e o número do processo |
| Ligada | Suspensa por procedimento administrativo | Preenchido | Envia a suspensão por procedimento administrativo e o número do processo |
| Desligada | Qualquer opção | Qualquer valor | Não envia. A nota sai como hoje |
| Ligada | Não se aplica | Qualquer valor | Não envia |
| Ligada | Suspensa por decisão judicial ou por procedimento administrativo | Vazio | Não envia |

A natureza considerada é a que a nota usa de fato. Se a natureza vier do contrato, da alíquota de ISS ou do cadastro do serviço (aba Configurações por Empresa), e não da TOP, vale o campo **Exigibilidade suspensa** dessa natureza. O número do processo vem sempre da TOP da nota. Para saber de onde a nota pega a natureza, acesse [Natureza de Operação - Configuração e Emissão](https://ajuda.sankhya.com.br/hc/pt-br/articles/39151279595159).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#sumario)

## Pontos de atenção

- **A emissão não é bloqueada.** Se faltar alguma das configurações, o sistema não exibe mensagem e a nota é emitida sem a exigibilidade suspensa. Confira as três telas antes de emitir.
- **O envio da natureza continua.** Se a cidade também estiver com **Gerar Código Natureza Operação ISS no Json** ligada, a nota envia o código da natureza e a exigibilidade suspensa juntos. Ligue as duas opções quando o município exigir as duas informações.
- **Cada cidade tem a sua regra.** A mesma TOP pode emitir para cidades com e sem a opção ligada. Cada nota sai no formato da cidade para a qual foi emitida.
- **Nada muda para quem não configurar.** Com a opção desligada na cidade, a NFS-e é emitida exatamente como antes.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#sumario)

## Perguntas frequentes

**A nota foi emitida sem a exigibilidade suspensa. O que devo conferir?**

Confira as três condições: a opção **Enviar exigibilidade suspensa no Json?** ligada na cidade, o campo **Exigibilidade suspensa** da natureza usada na nota diferente de **Não se aplica** e o **Número do processo** preenchido na TOP. Confira também se a natureza da nota não vem do contrato, da alíquota de ISS ou do cadastro do serviço.

**As naturezas de exigibilidade suspensa que já vêm no sistema já estão marcadas?**

Não. Todas as naturezas começam com **Não se aplica**, inclusive as que têm "Exigibilidade suspensa" na descrição. Marque o campo nas naturezas que você usa.

**Preciso desligar a opção Gerar Código Natureza Operação ISS no Json?**

Não. As duas opções funcionam juntas. Mantenha ligadas as que o município exige.

**A nota é rejeitada no sistema se o número do processo estiver vazio?**

Não. Sem o número do processo, a nota é emitida sem a exigibilidade suspensa. A prefeitura pode rejeitar a nota se exigir essa informação.

**Quais municípios exigem a exigibilidade suspensa?**

Cada prefeitura define as próprias regras. Consulte as exigências do município antes de ligar a opção na cidade.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45237684736663-Como-enviar-a-exigibilidade-suspensa-do-ISS-na-NFS-e#sumario)
