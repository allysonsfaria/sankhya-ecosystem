---
id: "44971227078295"
titulo: "Como simular desconto na Consulta de Produtos e aplicá-lo aos itens do pedido"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971227078295-Como-simular-desconto-na-Consulta-de-Produtos-e-aplic%C3%A1-lo-aos-itens-do-pedido"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-11-12T19:20:57Z"
rotulos: ["Artigo criado KCS", "CVE - KCS"]
---

# Como simular desconto na Consulta de Produtos e aplicá-lo aos itens do pedido

Na tela **"Consulta de Produtos"** (Comercial » Consulta » Consulta de Produtos), é possível simular um percentual de desconto sobre os preços dos produtos. Se desejar, esse desconto também pode ser aplicado aos itens incluídos pelo carrinho na **"Central de Vendas"**. O recurso vem desabilitado e precisa ser ligado por parâmetro.

### Como habilitar a simulação de desconto

**(1)** Acesse **Configurações » Avançado » Preferências**.

**(2)** Localize o parâmetro **"Simular desconto na consulta de produto?" ("SIMDESCCONPROD")** e habilite-o.

**(3)** Se quiser que o desconto simulado seja aplicado aos itens do carrinho e da **"Central de Vendas"**, habilite também o parâmetro **"Aplicar desconto simulado no carrinho aos itens?" ("SIMDESCCPITENS")**.

**(4)** Salve as alterações.

**(5)** Feche e abra novamente a **"Consulta de Produtos"** ou a **"Central de Vendas"** para que as alterações tenham efeito.

**Observação:** os parâmetros valem para **todos os usuários**. Não é possível habilitar a simulação apenas para alguns usuários ou vendedores. Para deixar de exibir o campo, desabilite o **"SIMDESCCONPROD"**.

### Como simular o desconto

**(1)** Na **"Consulta de Produtos"**, pesquise os produtos desejados.

**(2)** No campo **"Simular Desconto"**, acima da grade de resultados, informe o percentual de desconto, de 0 a 100.

**(3)** Clique em **"Aplicar"**. Os preços da grade e do painel **"Detalhes de preço"** passam a ser exibidos com o desconto.

**(4)** Inclua os produtos no carrinho normalmente.

O que acontece com o desconto nos itens depende do parâmetro **"SIMDESCCPITENS"**:

**Habilitado:** o desconto simulado é aplicado aos itens do carrinho e da "Central de Vendas". No item, o preço unitário continua o normal e o percentual entra como desconto do item. Ele segue as mesmas regras de um desconto informado manualmente, como o limite de desconto máximo.

**Desabilitado:** o desconto é apenas uma simulação. Na "Central de Vendas", o item é incluído pelo preço normal, sem o desconto.

### Como o desconto é calculado

O percentual é aplicado a todos os produtos da grade, inclusive ao preço promocional, e ao painel "Detalhes de preço".

Se a configuração do painel de resultados tiver tabelas de preço com multiplicador diferente de 1, o desconto é aplicado depois do multiplicador.

O percentual continua valendo nas próximas pesquisas. Para encerrar a simulação, informe 0 e clique em **"Aplicar"**.
