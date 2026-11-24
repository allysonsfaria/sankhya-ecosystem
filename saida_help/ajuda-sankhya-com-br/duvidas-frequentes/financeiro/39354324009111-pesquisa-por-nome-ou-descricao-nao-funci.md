---
id: "39354324009111"
titulo: "Pesquisa por nome ou descrição não funciona nos filtros da tela Movimentação Financeira (HTML5 e Design System)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39354324009111-Pesquisa-por-nome-ou-descri%C3%A7%C3%A3o-n%C3%A3o-funciona-nos-filtros-da-tela-Movimenta%C3%A7%C3%A3o-Financeira-HTML5-e-Design-System"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-08T19:09:13Z"
rotulos: ["Configuração", "Movimentação Financeira", "Centro de Resultado", "Financeiro", "Artigo criado KCS", "Financeiro - KCS"]
---

# Pesquisa por nome ou descrição não funciona nos filtros da tela Movimentação Financeira (HTML5 e Design System)

**Mensagem**

Na tela **"Movimentação Financeira"**, não consigo pesquisar o Centro de Resultado pelo nome. A busca só funciona pelo código, o que atrasa os lançamentos.

**Situação**

Na tela **"Movimentação Financeira"**, ao adicionar um filtro no painel lateral esquerdo, a janela **"Procurando por"** não traz resultados quando se digita o nome ou a descrição do registro. A pesquisa só funciona pelo código.

Isso pode acontecer em qualquer filtro do painel: **Empresas**, **Naturezas**, **Centros de Resultado**, **Contas Bancárias**, **Bancos** e **Projetos**. O comportamento aparece tanto no layout **Interface 2016 (HTML5)** quanto na **Nova interface (Design System)**.

**Solução**

Configure os campos de pesquisa do filtro para incluir outras informações além do código:

**(1)** Acesse a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira). Se estiver usando a **Nova interface (Design System)**, troque o layout para **Interface 2016 (HTML5)**.

![Imagem 1: (1) Acesse a tela "Movimentação Financeira" (Financeiro » Rotinas » Movimentação Financeira). Se estiver usando a Nova…](https://ajuda.sankhya.com.br/hc/article_attachments/44550225157911)

**(2)** No painel lateral esquerdo, abra o filtro que apresenta o problema (por exemplo, **Centros de Resultado**) e clique em **Adicionar**.

![Imagem 2: (2) No painel lateral esquerdo, abra o filtro que apresenta o problema (por exemplo, Centros de Resultado ) e clique em…](https://ajuda.sankhya.com.br/hc/article_attachments/44550225158935)

**(3)** Na janela **"Procurando por"**, clique no ícone de **funil com engrenagem**, ao lado da lupa.

![Imagem 3: (3) Na janela "Procurando por" , clique no ícone de funil com engrenagem , ao lado da lupa.](https://ajuda.sankhya.com.br/hc/article_attachments/44550239538455)

**(4)** Na aba **Campos**, verifique se apenas **Código** está marcado.

![Imagem 4: (4) Na aba Campos , verifique se apenas Código está marcado.](https://ajuda.sankhya.com.br/hc/article_attachments/44550239539223)

**(5)** Marque a caixa ao lado de **Pesquisar** para selecionar todos os campos, ou marque apenas os que deseja usar na busca, como **Descrição**. Em seguida, clique em **Salvar**.

![Imagem 5: (5) Marque a caixa ao lado de Pesquisar para selecionar todos os campos, ou marque apenas os que deseja usar na busca,…](https://ajuda.sankhya.com.br/hc/article_attachments/44550225159447)

**(6)** Repita o procedimento nos demais filtros que precisarem de pesquisa por nome ou descrição: **Empresas**, **Naturezas**, **Contas Bancárias**, **Bancos** e **Projetos**.

**Empresas:**

![Imagem 6: Empresas:](https://ajuda.sankhya.com.br/hc/article_attachments/44550225159831)

**Naturezas:**

![Imagem 7: Naturezas:](https://ajuda.sankhya.com.br/hc/article_attachments/44550239539863)

**Contas Bancárias:**

![Imagem 8: Contas Bancárias:](https://ajuda.sankhya.com.br/hc/article_attachments/44550225160343)

**Bancos:**

![Imagem 9: Bancos:](https://ajuda.sankhya.com.br/hc/article_attachments/44550225160983)

**Projetos:**

![Imagem 10: Projetos:](https://ajuda.sankhya.com.br/hc/article_attachments/44550225161367)

Depois disso, a pesquisa por nome ou descrição passa a funcionar nos dois layouts.

**Observação:** para voltar à configuração padrão dos campos, use o botão **Restaurar** na mesma janela.

**Causa**

Os campos de pesquisa do filtro estavam configurados para buscar somente pelo **Código**. Com isso, a busca não considera outras informações, como descrição, nome fantasia ou razão social. Como essa configuração vale para os dois layouts, o problema aparece tanto no HTML5 quanto no Design System.
