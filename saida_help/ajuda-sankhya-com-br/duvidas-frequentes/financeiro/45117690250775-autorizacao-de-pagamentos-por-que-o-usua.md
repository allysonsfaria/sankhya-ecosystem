---
id: "45117690250775"
titulo: "Autorização de Pagamentos: por que o Usuário Solicitante não aparece?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117690250775-Autoriza%C3%A7%C3%A3o-de-Pagamentos-por-que-o-Usu%C3%A1rio-Solicitante-n%C3%A3o-aparece"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-24T14:23:53Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Autorização de Pagamentos: por que o Usuário Solicitante não aparece?

Por que o campo **"Usuário Solicitante"** aparece vazio, ou a solicitação nem aparece, na tela **"Autorização de Pagamentos"**?

### Situação

O usuário acessa a tela **"Autorização de Pagamentos"** (Financeiro » Avançado » Autorização de Pagamentos) esperando ver quem solicitou a liberação de um título de despesa, mas o campo "Usuário Solicitante" não está preenchido ou a tela retorna **"Nenhum registro encontrado"**.

### Explicação

A solicitação de liberação do **Evento 24 (Autorização de Pagamento)** só é criada quando alguém **tenta baixar** um título de despesa cujo valor é **maior que o "Valor mínimo p/Autorização de Pagamento"** configurado na TOP de baixa. É nesse momento que o sistema registra o usuário que tentou a baixa como **Usuário Solicitante**.

Por isso, o campo fica vazio ou a solicitação não aparece quando:

- a baixa do título ainda não foi tentada;
- o valor do título não ultrapassa o valor mínimo configurado na TOP de baixa;
- a TOP usada na baixa não tem valor mínimo informado.

**Observação:** quando quem tentou a baixa é o usuário **SUP**, o campo "Usuário Solicitante" mostra o código **0**, que é o código desse usuário. Não se trata de campo vazio.

### Fluxo esperado

**(1)** Na tela **"Tipos de Operação - TOP"**, na TOP de pagamento usada na baixa, aba **"Financeiro"**, informe o **"Valor mínimo p/Autorização de Pagamento"**.

![Imagem 1: (1) Na tela "Tipos de Operação - TOP" , na TOP de pagamento usada na baixa, aba "Financeiro" , informe o "Valor mínimo…](https://ajuda.sankhya.com.br/hc/article_attachments/45270502268951)

**(2)** Na **"Movimentação Financeira"**, tente baixar um título de despesa com valor acima desse mínimo. O sistema exibe o aviso **"Título não baixado, pois depende de liberação de limites!"** e informa que a solicitação foi criada.

![Imagem 2: (2) Na "Movimentação Financeira" , tente baixar um título de despesa com valor acima desse mínimo. O sistema exibe o…](https://ajuda.sankhya.com.br/hc/article_attachments/45270517631255)

**(3)** Na tela **"Autorização de Pagamentos"**, informe o usuário liberador e clique em **"Aplicar"**. A solicitação aparece como **Pendente**, com o **Evento 24**, o **Valor limite**, o **Valor atual** e o **Usuário Solicitante** preenchidos.

![Imagem 3: (3) Na tela "Autorização de Pagamentos" , informe o usuário liberador e clique em "Aplicar" . A solicitação aparece…](https://ajuda.sankhya.com.br/hc/article_attachments/45270517631639)

### Artigos relacionados

[Evento 24 - Autorização de Pagamento](https://ajuda.sankhya.com.br/hc/pt-br/articles/360046365814)
