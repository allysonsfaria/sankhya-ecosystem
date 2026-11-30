---
id: "45324660321175"
titulo: "Título em aberto não aparece na Renegociação de Títulos, mas consta na Movimentação Financeira: causa e solução"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324660321175-T%C3%ADtulo-em-aberto-n%C3%A3o-aparece-na-Renegocia%C3%A7%C3%A3o-de-T%C3%ADtulos-mas-consta-na-Movimenta%C3%A7%C3%A3o-Financeira-causa-e-solu%C3%A7%C3%A3o"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:54:11Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Título em aberto não aparece na Renegociação de Títulos, mas consta na Movimentação Financeira: causa e solução

Por que um título em aberto não aparece na tela de Renegociação de Títulos?

Um título pode constar em aberto na tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira) e não ser exibido na grade de títulos da tela **"Renegociação de Títulos"** (Financeiro » Rotinas » Renegociação de Títulos). Isso ocorre quando o título já participou de uma renegociação, como a pendência gerada após a baixa parcial de uma parcela renegociada.

### Por que o título não é exibido na grade

**Títulos vinculados a uma renegociação ficam ocultos por padrão.**

Por padrão, a tela "Renegociação de Títulos" não lista os títulos que já fazem parte de uma renegociação, inclusive a pendência gerada por uma baixa parcial. Eles continuam em aberto, mas só aparecem na grade quando o filtro **"Mostrar renegociados?"** está ativo.

### Como resolver

**Alternativa 1: exibir os títulos renegociados na grade**

Use esta opção para renegociar o título com o saldo que está em aberto:

**(1)** Na tela **"Renegociação de Títulos"** (Financeiro » Rotinas » Renegociação de Títulos), em **Filtros rápidos**, ative a opção **"Mostrar renegociados?"**.

**(2)** Clique em **"Aplicar"**. O título passa a ser exibido na grade com o saldo em aberto e pode ser renegociado normalmente.

![Prévia da imagem](https://ajuda.sankhya.com.br/hc/article_attachments/45411604866071)

**Alternativa 2: desfazer a renegociação anterior e renegociar novamente**

Use esta opção quando quiser refazer toda a operação, incluindo o valor da entrada:

**(1)** Acesse a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira), localize o título e identifique o **número da renegociação** a que ele está vinculado. Se algum título gerado pela renegociação tiver baixa, estorne essa baixa antes de continuar; caso contrário, o sistema exibirá a mensagem ["Existe baixa para esta renegociação. Estorne-a primeiro!"](https://sankhya.zendesk.com/hc/pt-br/articles/9904320643607).

**(2)** Na tela **"Renegociação de Títulos"** (Financeiro » Rotinas » Renegociação de Títulos), informe o número da renegociação e clique em **"Desfazer"**.

**(3)**  Realize uma nova renegociação do título, contemplando o valor da entrada na própria operação.

### Como evitar o problema

**Inclua a entrada na própria renegociação.**

Ao incluir o valor da entrada na renegociação, toda a operação é concluída de uma só vez, sem necessidade de baixas parciais posteriores. Se precisar localizar um título que já foi renegociado, lembre-se de ativar o filtro **"Mostrar renegociados?",** para visualização na Movimentação Financeira.
