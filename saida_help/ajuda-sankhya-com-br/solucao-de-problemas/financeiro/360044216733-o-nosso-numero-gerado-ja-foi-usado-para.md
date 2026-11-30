---
id: "360044216733"
titulo: "O nosso número gerado já foi usado para outro parceiro: nosso nro= xxxxxx, conta xx"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360044216733-O-nosso-n%C3%BAmero-gerado-j%C3%A1-foi-usado-para-outro-parceiro-nosso-nro-xxxxxx-conta-xx"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-24T18:36:06Z"
rotulos: ["#RevisadoBraga", "Contas", "Movimentação Financeira", "Boleto", "Financeiro", "Cheque", "ORA-20101", "Procedimento de correção: Baixa Título Boleto", "Erro SQL: ORA-20101 ORA-06512 ORA-04088", "Causa do problema: Pagamento Cheque Nosso Número", "Erro", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# O nosso número gerado já foi usado para outro parceiro: nosso nro= xxxxxx, conta xx

**MENSAGEM:**

General SQL error. [ORA-20101]: O nosso número gerado já foi usado para outro parceiro: nosso nro= xxxxxx, conta xxx [ORA-06512]: em 'SANKHYA.TRG\_INC\_UPD\_TGFFNNH\_TGFFIN', line 74 [ORA-04088]: erro durante a execução do gatilho 'SANKHYA.TRG\_INC\_UPD\_TGFFNNH\_TGFFIN'

**SITUAÇÃO:**

Ao baixar um título pela opção **CMC7**, ao imprimir um boleto ou ao gerar o **Nosso Número** de um boleto, o sistema apresenta a mensagem.

**SOLUÇÃO:**

Para correção, siga os passos abaixo:

**(1)** Acesse: Financeiro » Rotinas » Movimentação Financeira

**(2)** Pesquise pelo título e verifique se o tipo de título é 'Boleto'. Caso seja boleto e o pagamento seja feito com cheque, limpe as informações dos campos:

- **"Nosso Número"**
- **"Linha Dig. Receb"**
- **"Cód. Barras Receb"**

Proceda com a baixa com cheque.

Caso o tipo de título seja Cheque e o pagamento seja feito com cheque, informe os dados do cheque no ato da baixa.

**(3)** Caso seja o Tipo de titulo 'Boleto' e o pagamento Boleto também, verifique no cadastro da Conta Bancaria (Caminho de acesso: Configurações » Cadastros » Bancários » Contas, aba: Intercâmbio Eletrônico de Dados(EDI), se no campo "**Último boleto**" contém o valor do último número de boleto, para que o próximo número esteja disponível e não se repita, **ajuste caso seja necessário.**

![Imagem 1: (3) Caso seja o Tipo de titulo 'Boleto' e o pagamento Boleto também, verifique no cadastro da Conta Bancaria (Caminho…](https://ajuda.sankhya.com.br/hc/article_attachments/42080069612567)

**CAUSA:**

Ocorre quando o tipo de título do registro financeiro é **boleto** e foi gerado Nosso Número, porém o cliente não liquidou o pagamento pelo banco e resolveu pagar com cheque.

Também ocorre quando o campo **"Último boleto"** da conta bancária está com numeração **inferior** à do último boleto já registrado na conta, situação em que o sistema impede a geração de um novo boleto com numeração anterior à já utilizada.
