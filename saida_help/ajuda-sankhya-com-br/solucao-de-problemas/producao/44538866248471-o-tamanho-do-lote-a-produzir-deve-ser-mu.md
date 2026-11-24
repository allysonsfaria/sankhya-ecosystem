---
id: "44538866248471"
titulo: "O tamanho do lote a produzir deve ser múltiplo de X"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44538866248471-O-tamanho-do-lote-a-produzir-deve-ser-m%C3%BAltiplo-de-X"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T15:18:54Z"
rotulos: ["Produtos", "Configuração", "Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "Artigo criado KCS", "Produção - KCS", "PROD_E00501", "E00501", "lançamento OP"]
---

# O tamanho do lote a produzir deve ser múltiplo de X

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44538866233239) **MENSAGEM:**

O tamanho do lote a produzir deve ser múltiplo de X.  Código: PROD\_E00501

O tamanho do lote a produzir deve ser múltiplo do valor "Múltiplo de Lote".

**![Imagem 2: SOLUÇÃO:](https://ajuda.sankhya.com.br/hc/article_attachments/44538891510551)SOLUÇÃO:**

Acesse a tela **"Composição do Produto"** (Produção » Cadastros » Composição do Produto) com o respectivo Produto Acabado, Processo Produtivo e Versão, verifique se o campo **"Múltiplo Ideal"** está corretamente configurado, pois o sistema não permite lançar OPs com tamanho de lote inferior ao múltiplo definido.

Altere se necessário, senão basta lançar/alterar o tamanho do lote conforme o múltiplo.

![Imagem 3: Acesse a tela "Composição do Produto" (Produção » Cadastros » Composição do Produto) com o respectivo Produto Acabado,…](https://ajuda.sankhya.com.br/hc/article_attachments/44538891511575)

**![Imagem 4: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44538866236311)CAUSA:**

A falha ocorre se o tamanho de lote for diferente do **"Múltiplo Ideal"** configurado.
