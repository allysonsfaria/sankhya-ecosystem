---
id: "43548808101271"
titulo: "Como ajustar o tamanho do lote de sub-ordens conforme múltiplo ideal no MRP?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548808101271-Como-ajustar-o-tamanho-do-lote-de-sub-ordens-conforme-m%C3%BAltiplo-ideal-no-MRP"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T20:29:14Z"
rotulos: ["Múltiplo Ideal", "Artigo criado KCS", "Produção - KCS", "MRP", "PI"]
---

# Como ajustar o tamanho do lote de sub-ordens conforme múltiplo ideal no MRP?

No cálculo do MRP I, as sub-ordens dos produtos intermediários (PI) seguem o Múltiplo Ideal e a Qtd. Mínima configurados no cadastro. Este artigo mostra onde configurar esses campos, como o sistema os aplica na geração das sub-ordens e quais outras configurações influenciam o tamanho do lote.

O campo **Múltiplo Ideal** define que a quantidade produzida por ordem seja sempre múltipla do valor informado. Exemplo: com múltiplo igual a 250, é possível produzir 250, 500, 750 ou 1000, mas não 1200.

### Configuração correta na composição do produto

#### **(1)** Defina o múltiplo ideal e a quantidade mínima do PI

Acesse a tela **Composição do Produto** (Produção » Cadastros » Composição do Produto), localize o PI e, na aba **Geral**, seção **Lote**, preencha:

- **Múltiplo Ideal:** o múltiplo desejado para as ordens do PI.
- **Qtd. Mínima:** deve ser maior ou igual ao Múltiplo Ideal e múltipla dele.
- **Tamanho de Lote Padrão:** não pode ser menor que o lote mínimo.

Todos respeitam a configuração de **“Decimais para quantidade”** do cadastro do produto (Configurações » Cadastros » Produtos » Produtos) aba Medidas e Estoque, seção Medidas.

> **Atenção:** se o processo já tiver Ordens de Produção lançadas, a edição só é permitida após criar uma nova versão pelo botão **Versionar**.

#### **(2)** Configure o vínculo do PI com o PA

Na Composição do Produto do PA, aba **Matérias-Primas**, acesse **Outras Opções... > Configurações do PI** e confira:

- **Tipo do PI:** deve ser **Sub-ordem**. Com a opção **Estoque**, nunca é lançada sub-ordem para o PI.
- **Considerar quantidade em estoque:** quando marcada, o lote da sub-ordem passa a ser a quantidade necessária do PI menos o estoque, arredondada conforme o lote mínimo e o múltiplo ideal.
- **Tipo de sub-ordem:** define se a sub-ordem é sempre nova ou se uma ordem em aberto é reaproveitada. Esse campo controla o agrupamento das sub-ordens, e não o arredondamento pelo múltiplo.

#### **(3)** Salve e reprocesse o MPS

Salve as alterações (publicando a nova versão, se tiver versionado) e execute novamente o cálculo do MRP I.

####

### Como o MRP I aplica o lote

No MRP I, o valor **À Produzir Liq.** (= À Produzir Calc. − Pedido de Compra + À Produzir Ad.) é arredondado pelo **tamanho mínimo e pelo múltiplo do lote**. Para o PI, a necessidade vem da **Demanda Indireta**, ou seja, da quantidade necessária para atender as ordens dos PAs que o utilizam.
