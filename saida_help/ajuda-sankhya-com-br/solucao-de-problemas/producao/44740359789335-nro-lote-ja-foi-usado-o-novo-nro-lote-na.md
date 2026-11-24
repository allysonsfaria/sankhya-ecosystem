---
id: "44740359789335"
titulo: "Nro. Lote já foi usado. O novo Nro. Lote não pode ter sido utilizado antes (PROD_E00183)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44740359789335-Nro-Lote-j%C3%A1-foi-usado-O-novo-Nro-Lote-n%C3%A3o-pode-ter-sido-utilizado-antes-PROD-E00183"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T15:31:47Z"
rotulos: ["Produtos", "Configuração", "Fiscal", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Documentos Eletrônicos", "editar lote", "lote curinga", "PROD_E00183"]
---

# Nro. Lote já foi usado. O novo Nro. Lote não pode ter sido utilizado antes (PROD_E00183)

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44740335461655) **MENSAGEM:**

[PROD\_E00183] Nro. Lote já foi usado. O novo Nro. Lote não pode ter sido utilizado antes.

**SITUAÇÃO:** Ao confirmar o pop-up **Editar Lote** na tela **Ordens de Produção - Nova** (Produção » Rotinas » Ordens de Produção - Nova), botão outras opções, para substituir o lote curinga por um lote real, informando no campo **Nro. Lote** o próprio lote curinga, o sistema exibe a mensagem acima.

**![Imagem 2: SOLUÇÃO: Informe um número de lote real que ainda não tenha sido utilizado:](https://ajuda.sankhya.com.br/hc/article_attachments/44740335463575)SOLUÇÃO:**
Informe um número de lote real que ainda não tenha sido utilizado:

**(1)** Acesse **Produção » Rotinas » Ordens de Produção - Nova** e localize a OP.

**(2)** Botão outras opções, acione o botão **Editar Lote**.

**(3)** No campo **Nro. Lote**, informe um número de lote **Real**, e preencha a **Quantidade** (e as datas de fabricação/validade, quando solicitadas).

**(4)** Clique em **Confirmar**.

![Imagem 3: (4) Clique em Confirmar .](https://ajuda.sankhya.com.br/hc/article_attachments/44740489454359)

**Observação:** Caso seja necessário corrigir o lote curinga, será preciso versionar o processo produtivo para que a alteração seja aplicada às novas OPs.

**![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44740359777687)CAUSA:**

O erro ocorre quando o **Nro. Lote** informado é o próprio **Lote Curinga** definido no processo produtivo.
