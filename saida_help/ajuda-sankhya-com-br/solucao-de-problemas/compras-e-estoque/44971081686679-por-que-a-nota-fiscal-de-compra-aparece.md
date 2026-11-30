---
id: "44971081686679"
titulo: "Por que a nota fiscal de compra aparece sem movimentação de estoque na aba \"Movimentos\" da Gerência de Produtos?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971081686679-Por-que-a-nota-fiscal-de-compra-aparece-sem-movimenta%C3%A7%C3%A3o-de-estoque-na-aba-Movimentos-da-Ger%C3%AAncia-de-Produtos"
trilha: "Solução de Problemas > Compras e Estoque"
atualizado_em: "2026-11-30T00:22:03Z"
rotulos: ["Artigo criado KCS", "CVE - KCS"]
---

# Por que a nota fiscal de compra aparece sem movimentação de estoque na aba "Movimentos" da Gerência de Produtos?

A nota de compra não movimentou o estoque, mesmo com a TOP configurada para dar entrada no produto?

Nem sempre a nota deixou de movimentar o estoque. Em alguns casos, a movimentação existe e não aparece na aba **"Movimentos"** da tela **"Gerência de Produtos"** (Comercial » Gerente » Gerência de Produtos), porque o **filtro de grupo de TOP** não está marcado de acordo com a configuração da operação. Antes de alterar a TOP ou reprocessar a nota, confira se a entrada de estoque está registrada no **"Extrato"** do produto e ajuste o filtro da aba **"Movimentos"**.

### Como confirmar se o estoque foi movimentado

Consulte a aba **"Extrato"** para verificar se a nota gerou entrada de estoque.

**(1)** Acesse a tela **"Gerência de Produtos"** (Comercial » Gerente » Gerência de Produtos) e localize os produtos da nota fiscal de compra.

**(2)** Abra a aba **"Extrato"** e verifique se existem movimentações de entrada referentes à nota.

**(3)** Se o **"Extrato"** exibir as movimentações, o estoque **foi atualizado** e o problema está apenas na exibição da aba **"Movimentos"**. Siga para a orientação do próximo tópico.

### Como exibir as movimentações na aba "Movimentos"

Marque no filtro o grupo de TOP correspondente à configuração da operação.

**(1)** Na tela **"Gerência de Produtos"**, acesse a aba **"Movimentos"**.

**(2)** Confira os filtros de **grupo de TOP** e marque aquele que corresponde à configuração da TOP usada na nota. 

![Imagem 1: (2) Confira os filtros de grupo de TOP e marque aquele que corresponde à configuração da TOP usada na nota.](https://ajuda.sankhya.com.br/hc/article_attachments/45399415736983)

**(3)** Confirme se as movimentações da nota passaram a ser exibidas.

### Se o Extrato também não mostrar a movimentação

Nesse cenário, o saldo pode estar inconsistente e a **"Verificação de Saldo de Estoque"** pode corrigi-lo.

**(1)** Acesse a tela **"**[**Verificação de Saldo de Estoque**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044612054-Verifica%C3%A7%C3%A3o-de-Saldo-de-Estoque)**"** (Configurações » Avançado » Verificação de Saldo de Estoque).

**(2)** Informe a **empresa**, o **período** que contempla a data da nota e os **produtos** da nota, e execute a verificação.

**(3)** Se aparecerem linhas com inconsistências, utilize o botão **"Corrigir"** para ajustar o saldo conforme os lançamentos registrados.

**Nota**: Utilize essa opção de correção com cautela, pois a operação não poderá ser revertida. O sistema realizará o ajuste do estoque dos produtos com base nas movimentações registradas nas centrais. Portanto, antes de executar a correção, alinhe internamente com os responsáveis e valide quais são os saldos de estoque corretos dos produtos. Quando clicar em 'Corrigir', o sistema corrige todas as linhas apresentadas na tela, portanto filtre os dados corretamente.

**(4)** Consulte novamente a **"Gerência de Produtos"** e verifique se a movimentação passou a constar no **"Extrato"**.
