---
id: "44768846969239"
titulo: "Pedido número único XXXX. Nota de numeração manual não pode ser incluída confirmada."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44768846969239-Pedido-n%C3%BAmero-%C3%BAnico-XXXX-Nota-de-numera%C3%A7%C3%A3o-manual-n%C3%A3o-pode-ser-inclu%C3%ADda-confirmada"
trilha: "Solução de Problemas > WMS"
atualizado_em: "2026-11-04T16:04:38Z"
rotulos: ["WMS - KCS", "BASENUMERACAO", "Pedido número único XXXX", "Nota de numeração manual não pode ser incluída confirmada"]
---

# Pedido número único XXXX. Nota de numeração manual não pode ser incluída confirmada.

**MENSAGEM**

Pedido número único XXXX. Nota de numeração manual não pode ser incluída confirmada.

**SITUAÇÃO**

A mensagem é apresentada no momento de gerar uma nova nota de Depósito a partir da Pesagem da mercadoria.

**SOLUÇÃO**

**(1)** Acesse a tela **''Tipos de Operação – TOP''** (Comercial » Arquivo » Cadastros » Tipos de Operação – TOP) e localize a TOP utilizada para gerar a Nota de Depósito (configurada no Contrato/Tipo de Movimentação da Pesagem). Clique na aba **''Impressão''** e verifique se a opção Numeração automática está marcada.

**(2)** Caso a numeração manual não seja obrigatória, desmarque a opção numeração automática dessa TOP e habilite a opção Numeração automática. Dessa forma, o próprio sistema gera o número no momento da confirmação, evitando o conflito.

**(3)** Caso a numeração manual seja necessária, não utilize essa TOP no processo automático Gerar Nota de Depósito, diretamente pela tela de Pesagem. Nesse cenário, inclua a nota manualmente como pendente/aberta, informe o número desejado e, em seguida, confirme o documento.

**(4)** Alternativa: acesse a aba **''Geral''** da TOP e marque a opção **''Nunca incluir Confirmada''**. Dessa forma, a nota será gerada com status Aberta, permitindo realizar a confirmação posteriormente.

**CAUSA**

A TOP usada pra gerar a Nota de Depósito está configurada para gerar a nota com **"Numeração Manual"** e também para gerá-la confirmada/liberada diretamente e uma nota de numeração manual não pode ser incluída já confirmada, logo, o sistema exige que o número seja informado manualmente antes, e isso só é possível se a nota entrar como **"Aberta"**, não indo direto pra **"Confirmada"**.
