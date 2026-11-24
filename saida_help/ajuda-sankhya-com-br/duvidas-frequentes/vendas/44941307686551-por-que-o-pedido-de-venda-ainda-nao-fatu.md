---
id: "44941307686551"
titulo: "Por que o pedido de venda ainda não faturado solicita liberação de limite de crédito?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941307686551-Por-que-o-pedido-de-venda-ainda-n%C3%A3o-faturado-solicita-libera%C3%A7%C3%A3o-de-limite-de-cr%C3%A9dito"
trilha: "Dúvidas Frequentes > Vendas"
atualizado_em: "2026-11-16T14:53:56Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o pedido de venda ainda não faturado solicita liberação de limite de crédito?

Ao confirmar um pedido de venda, o sistema pode solicitar a liberação do **evento 3 - Limite de Crédito**, mesmo que o pedido ainda não tenha sido faturado. Na ficha do parceiro, o pedido também pode aparecer como um título em aberto e, depois do vencimento, como título vencido.

**Exemplo:** parceiro com limite de crédito de R$ 1.000,00 e pedido de venda de R$ 1.500,00. Ao confirmar o pedido, o sistema exibe a mensagem "Limite Crédito: 1.000,00 Financeiro pendente mais esta nota: [valor]. Há liberação pendente" e abre a tela de liberações solicitadas.

### Por que acontece

Quando a TOP do pedido está configurada para gerar o financeiro como **provisão**, o título é criado já na inclusão do pedido, antes do faturamento. Esse título provisionado aparece na ficha do parceiro com o vencimento calculado pelo tipo de negociação.

A solicitação de liberação depende da opção configurada no parâmetro **"Valida limite de crédito? - VALLIMCRED"**. Com a opção **"Valida TUDO p/TOP c/Financeiro com provisão"**, o sistema soma todos os financeiros pendentes do parceiro, reais e provisões, incluindo a provisão do próprio pedido. Se o total ultrapassar o limite de crédito do parceiro, a liberação é solicitada.

Com a opção **"Valida TUDO p/TOP c/Financeiro"**, o mesmo pedido é confirmado sem solicitar liberação, desde que os financeiros **reais** do parceiro não ultrapassem o limite. Nesse caso, a validação passa a acontecer no faturamento, quando a nota gera o financeiro real.

A descrição completa de cada opção do parâmetro está no artigo [Evento 3 - Limite de Crédito](https://ajuda.sankhya.com.br/hc/pt-br/articles/360046855933).

### Como evitar a solicitação de liberação no pedido

Se a empresa não quer considerar as provisões dos pedidos na análise de crédito, altere a opção do parâmetro:

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências) e localize o parâmetro **"Valida limite de crédito? - VALLIMCRED"**.

**(2)** Selecione a opção que atende ao processo da empresa. Para que a provisão do pedido não seja considerada, utilize **"Valida TUDO p/TOP c/Financeiro"**.

**(3)** Salve a alteração.

**(4)** Lance um novo pedido e confirme. A liberação do limite de crédito passa a ser solicitada apenas quando os financeiros reais do parceiro ultrapassarem o limite.

- **Importante:** o parâmetro vale para todos os parceiros e operações. Antes de alterar, avalie com o responsável pela análise de crédito, pois as provisões dos pedidos deixarão de compor o valor validado.
- Pedidos que já estão com liberação pendente continuam aguardando a liberação na tela "Liberação de Limites".

### Como tratar o título provisionado na ficha do parceiro

**(1)** Confira se a geração da provisão é desejada no processo. Acesse a tela **"Tipos de Operação - TOP"** (Comercial » Arquivo » Cadastros » Tipos de Operação - TOP), localize a TOP do pedido e verifique o campo **"Atualização do financeiro"**, na aba **"Financeiro"**. É esse campo que define se o pedido gera provisão.

**(2)** Se a provisão for necessária e o título estiver vencido, ajuste a data de vencimento do título provisionado na tela **"Movimentação Financeira"** (Financeiro » Consultas » Movimentação Financeira).

- O título provisionado não impede o faturamento do pedido, mas é considerado na análise de crédito quando o parâmetro VALLIMCRED está com uma opção que valida provisões.

### Artigos relacionados

- [Evento 3 - Limite de Crédito](https://ajuda.sankhya.com.br/hc/pt-br/articles/360046855933)
- [Controle e Liberação de Limites de Crédito](https://ajuda.sankhya.com.br/hc/pt-br/articles/32482896112279)
- [Tipos de Operação - TOP](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044603114)
