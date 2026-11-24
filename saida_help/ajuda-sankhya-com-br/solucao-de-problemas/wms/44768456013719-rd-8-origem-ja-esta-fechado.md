---
id: "44768456013719"
titulo: "RD-8 origem já está fechado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44768456013719-RD-8-origem-j%C3%A1-est%C3%A1-fechado"
trilha: "Solução de Problemas > WMS"
atualizado_em: "2026-11-04T14:11:03Z"
rotulos: ["WMS - KCS", "RD-8 origem já está fechado", "A nota fica como pedente"]
---

# RD-8 origem já está fechado

**MENSAGEM**

RD-8 origem já está fechado

**SITUAÇÃO**

Ao faturar um pedido de armazenagem em uma nota fiscal de transporte

**SOLUÇÃO**

**(1)** Acesse a tela **''Tipos de Operação** **- TOP''** (Comercial » Arquivo » Cadastros » Tipos de Operação - TOP).

**(2)** Na aba **''Geral''**, realize a marcação da opção **''A nota fica como pedente''** na TOP de pedido de armazenagem. 

**(3)** Salve e crie um novo pedido de armazenagem.

**CAUSA**

O Pedido de Armazenagem é um documento do Tipo de Movimento 8 (Pedido de Armazenagem – RD). Antes de realizar o faturamento, o sistema verifica se o documento ainda está pendente.

Neste caso, como o RD já foi encerrado ou consumido anteriormente (por exemplo, por um faturamento ou encerramento manual), ele não está mais pendente. Por isso, o sistema bloqueia uma nova tentativa de faturamento a partir desse documento.
