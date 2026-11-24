---
id: "44617413808535"
titulo: "Por que o tipo de negociação é copiado ao duplicar um pedido e o parceiro bloqueado é faturado?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617413808535-Por-que-o-tipo-de-negocia%C3%A7%C3%A3o-%C3%A9-copiado-ao-duplicar-um-pedido-e-o-parceiro-bloqueado-%C3%A9-faturado"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-19T18:02:07Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o tipo de negociação é copiado ao duplicar um pedido e o parceiro bloqueado é faturado?

Ao duplicar um pedido de venda, inclusive pelo **"Portal de Vendas"**, o novo pedido é gerado com o mesmo **tipo de negociação** do pedido original. Se o pedido original era à vista, o novo pedido é faturado sem passar pelo bloqueio de venda a prazo nem pela validação de limite de crédito, mesmo que o parceiro esteja bloqueado ou tenha títulos vencidos.

### Por que acontece

Copiar o tipo de negociação na duplicação é o comportamento padrão do sistema, e não há configuração para que o campo venha em branco. A janela **"Duplicar/Copiar Documento"** permite informar apenas a TOP, a série, a data de saída e se o preço deve ser atualizado.

![Imagem 1: Copiar o tipo de negociação na duplicação é o comportamento padrão do sistema, e não há configuração para que o campo…](https://ajuda.sankhya.com.br/hc/article_attachments/45036465164311)

No teste, o pedido 182, com tipo de negociação **"A VISTA"**, foi duplicado e o novo pedido já veio com o tipo de negociação **11 - A VISTA** preenchido.

![Imagem 2: No teste, o pedido 182, com tipo de negociação "A VISTA" , foi duplicado e o novo pedido já veio com o tipo de…](https://ajuda.sankhya.com.br/hc/article_attachments/45036434881943)

O bloqueio de venda a prazo e a validação de limite de crédito atuam sobre vendas a prazo. Quando o pedido duplicado mantém um tipo de negociação à vista, essas validações não são aplicadas.

### Como evitar o faturamento sem validação

1. Depois de duplicar, abra o novo pedido e revise o campo **"Tipo Negociação"** antes de confirmar. Ajuste para a condição correta da nova venda.
2. Para restringir quais parceiros podem usar cada tipo de negociação, use o campo **"Grupo de autorização"**, na aba **"Características"** de **Comercial » Arquivo » Cadastros » Tipos de Negociação**.
3. Para bloquear vendas a prazo de um parceiro, acesse **Configurações » Cadastros » Parceiros**, aba **"Crédito"**, marque **"Bloquear venda a prazo"**, informe o motivo e salve.

### Observações

- A duplicação agiliza o lançamento, mas não substitui a conferência das condições comerciais do novo pedido.
- Outros campos têm comportamento próprio na duplicação, como a transportadora e o desconto promocional. Veja os artigos relacionados.

### Artigos relacionados

- [Tipos de Negociação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173)
- [Evento 3 - Limite de Crédito](https://ajuda.sankhya.com.br/hc/pt-br/articles/360046855933)
- [Transportadora não é mantida ao duplicar Pedido, Orçamento ou Nota](https://ajuda.sankhya.com.br/hc/pt-br/articles/37341632615191)
- [Duplicação de pedido antigo mantém desconto promocional expirado](https://ajuda.sankhya.com.br/hc/pt-br/articles/37308310375703)
