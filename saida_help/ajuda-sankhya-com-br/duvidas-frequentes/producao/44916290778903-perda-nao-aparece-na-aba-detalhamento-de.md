---
id: "44916290778903"
titulo: "Perda não aparece na aba Detalhamento de Perdas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44916290778903-Perda-n%C3%A3o-aparece-na-aba-Detalhamento-de-Perdas"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T15:42:24Z"
rotulos: ["Perda", "Motivos de Perda", "Produção", "Artigo criado KCS", "Produção - KCS"]
---

# Perda não aparece na aba Detalhamento de Perdas

Essa aba só é preenchida quando o detalhamento da perda é informado no pop-up **Detalhamento de Perdas**. E o pop-up só abre quando a **Qtd. de Motivos de Perda** é **maior que 1**.

Se for informado apenas **um** motivo de perda, o pop-up não abre. Sem o detalhamento, nada é apresentado na aba.

#### Como fazer a perda aparecer na aba?

**(1)** No apontamento, na sub-aba **Itens**, informe a quantidade na coluna "**Qtd. Total de Perda"**.

**(2)** Na coluna "**Qtd. de Motivos de Perda"**, informe **no mínimo 2**.

**(3)** O pop-up "**Detalhamento de Perdas"** abrirá automaticamente. Se precisar reabri-lo, use o botão "**Detalhar Perdas"**, que fica habilitado.

![Imagem 1: (3) O pop-up " Detalhamento de Perdas" abrirá automaticamente. Se precisar reabri-lo, use o botão " Detalhar Perdas" ,…](https://ajuda.sankhya.com.br/hc/article_attachments/44916539329047)

**(4)** Informe o volume de perda de cada motivo e salve.

**(5)** Confirme o apontamento. A aba "**Detalhamento de Perdas"** da tela "**Ordens de Produção - Nova"** (Produção » Rotinas » Ordens de Produção - Nova) será preenchida automaticamente.

#### Onde as perdas aparecem na tela Ordens de Produção - Nova?

Nas grades **Detalhamento Perda PA** e **Detalhamento Perda MP**. Elas exibem as perdas apontadas nas telas [Operações de Produção](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044611274-Opera%C3%A7%C3%B5es-de-Produ%C3%A7%C3%A3o) e [Apontamento de Produção](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045118973-Apontamento-de-Produ%C3%A7%C3%A3o).

[GIF animado: Imagem 2: Nas grades Detalhamento Perda PA e Detalhamento Perda MP . Elas exibem as perdas apontadas nas telas Operações de…](https://ajuda.sankhya.com.br/hc/article_attachments/44916539330071)

####

#### E a perda de matéria-prima (MP)?

O procedimento é o mesmo, na sub-aba **Materiais**. Para isso, o parâmetro **HABPERDAMPPROD** (Habilita perda de Matéria Prima na produção) precisa estar habilitado. Assim, o sistema exibe as colunas **Qtd. Total de Perda**, **Qtd. de Motivos de Perda** e **Motivo(s) de Perda**. Havendo mais de um motivo para a mesma MP, o botão **Detalhar Perdas** é habilitado.

**Recebi uma mensagem ao salvar o detalhamento. O que significa?**

- “Total de motivos de perda detalhado é diferente do valor X informado no campo Qtd. de Motivos de Perda...”: a quantidade de motivos no pop-up difere da informada no campo. Revise os motivos e salve novamente.
- “Total de perda confirmado é diferente do valor X informado no campo Qtd. Total de perda...”: a soma dos volumes no pop-up difere da **Qtd. Total de Perda**. Revise os volumes e salve novamente.

[GIF animado: Imagem 3: “Total de perda confirmado é diferente do valor X informado no campo Qtd. Total de perda...” : a soma dos volumes no…](https://ajuda.sankhya.com.br/hc/article_attachments/44916583548055)

**Dica:** se o parâmetro **OBRGMOTPERDAMP** estiver ativado, é obrigatório selecionar um motivo sempre que houver quantidade de perda. Para perda de MP, o equivalente é o parâmetro **OBRGMOTPERDAMP**.
