---
id: "43548565373079"
titulo: "O tamanho do lote a produzir não pode ser menor que o lote mínimo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548565373079-O-tamanho-do-lote-a-produzir-n%C3%A3o-pode-ser-menor-que-o-lote-m%C3%ADnimo"
trilha: "Manual do Produto > Produção > Produção/W"
atualizado_em: "2026-10-26T13:29:23Z"
rotulos: ["Artigo criado KCS", "Produção - KCS"]
---

# O tamanho do lote a produzir não pode ser menor que o lote mínimo

**MENSAGEM**

[PROD\_E00500] O tamanho do lote a produzir não pode ser menor que o lote mínimo.

O tamanho do lote a produzir não pode ser menor que o X

**SITUAÇÃO**

A mensagem ocorre ao tentar editar o **"Tamanho do Lote"** durante a geração de uma **Ordem de Produção (OP)** no rascunho de lançamentos de Ordens de Produção ou ao redimensionar as OPs.

**SOLUÇÃO**

**(1)** Acesse a tela **"Composição do Produto"** (Produção » Cadastros » Composição do Produto) e verifique se o campo **"Qtd. Mínima"** está corretamente configurado, pois o sistema não permite lançar OPs com tamanho de lote inferior ao mínimo definido.

![Imagem 1: (1) Acesse a tela "Composição do Produto" (Produção » Cadastros » Composição do Produto) e verifique se o campo "Qtd.…](https://ajuda.sankhya.com.br/hc/article_attachments/44527279304215)

Observação: Caso a OP já esteja em andamento, verifique se não existem atividades concluídas ou apontamentos de quantidade superior ao novo tamanho de lote desejado. Se houver, exclua os apontamentos, finalize as atividades ou cancele a OP, conforme necessário antes de tentar o redimensionamento.

**CAUSA**

A falha ocorre se o novo tamanho de lote for inferior à **"Qtd. Mínima"** configurada, ou se houver restrições de atividades já concluídas ou apontamentos incompatíveis com o novo valor.
