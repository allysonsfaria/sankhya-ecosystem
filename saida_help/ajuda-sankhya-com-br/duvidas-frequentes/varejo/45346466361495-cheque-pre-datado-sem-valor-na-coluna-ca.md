---
id: "45346466361495"
titulo: "Cheque pré-datado sem valor na coluna Calculado da Apuração de Caixa no PDV Web"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45346466361495-Cheque-pr%C3%A9-datado-sem-valor-na-coluna-Calculado-da-Apura%C3%A7%C3%A3o-de-Caixa-no-PDV-Web"
trilha: "Dúvidas Frequentes > Varejo"
atualizado_em: "2026-11-27T17:59:38Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# Cheque pré-datado sem valor na coluna Calculado da Apuração de Caixa no PDV Web

**SITUAÇÃO**

Por que o cheque pré-datado não aparece na coluna Calculado da Apuração de Caixa?

O motivo é que o tipo de título utilizado no recebimento do cheque pré-datado está sem a opção "Baixa Automática" habilitada.

Na Apuração de Caixa, as colunas funcionam da seguinte maneira:

- Informado: valor digitado manualmente pelo usuário no fechamento do caixa.
- Calculado: valor apurado automaticamente pelo sistema com base nos lançamentos do período.

A coluna Calculado considera somente os recebimentos cuja baixa foi realizada automaticamente. Por isso, se o tipo de título do cheque pré-datado não estiver configurado corretamente, o valor não será apresentado.

Esse comportamento se aplica somente à configuração padrão do usuário **caixa** **PDV**. Para o PDV Identificado, essa regra não se aplica.

#### **(1)**Como ativar a baixa automatica:

Habilite a baixa automática no tipo de título utilizado no recebimento:

**(1)** Acesse a tela **"Tipo de Título"** (Financeiro » Arquivos » Cadastros » Tipos de Título » Tipos de Título).

**(2)** Localize o **tipo de título** utilizado no recebimento em cheque pré-datado no PDV Web.

**(3)** Na aba '**Fast Service'**, habilite a opção **"Baixa Automática"** nesse tipo de título.

**(4)**Com a configuração ativa, o recebimento por cheque pré-datado passa a ser apresentado na coluna **"Calculado"**.

### Causa

Outras formas de recebimento também podem não apresentar valores quando a baixa não é realizada corretamente.

Um exemplo são os cartões de crédito e débito, cuja apuração depende de a baixa ter sido realizada pelo mesmo usuário do caixa.

Nesses casos, o valor deverá ser preenchido manualmente na coluna Informado durante o fechamento do caixa.
