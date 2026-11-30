---
id: "26822579441175"
titulo: "Veja como manter a data de vencimento das parcelas ao faturar um pedido"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/26822579441175-Veja-como-manter-a-data-de-vencimento-das-parcelas-ao-faturar-um-pedido"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-25T17:51:47Z"
rotulos: ["Configuração", "Pedido", "TOP", "Financeiro", "Passos para resolver", "Razão do erro", "Detalhe do erro", "manter a data de vencimento das parcelas ao faturar um pedido", "faturamento", "mesma data de vencimento", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# Veja como manter a data de vencimento das parcelas ao faturar um pedido

**(1)** Este artigo tem o objetivo de realizar as devidas configurações para que seja enviado para o faturamento a mesma data de vencimento que foi gerada no pedido (provisão).

#### Manter o vencimento do pedido no faturamento

**(1)** Verifique, na tela Preferências (Configurações » Avançado » Preferências), o parâmetro **"HABTIPALTDTVENC - Usa Tipo de alteração da Data de Vencimento (TOP)"**. Caso esteja habilitado, acesse a TOP da nota gerada no faturamento (e não a TOP do pedido) na tela **"Tipo de Operação - TOP" (Comercial » Tipo de Operação - TOP)**, aba **"Financeiro"**, e configure o campo **"Tipo de Alteração da Data de Vencimento"** como Manter. Com o parâmetro desabilitado (padrão), o sistema ignora esse campo e já assume o comportamento de manter a data. Não utilize a opção Perguntar, pois ela não é suportada no faturamento.

**(2)** Ainda na tela Preferências (Configurações » Avançado » Preferências), verifique o parâmetro **"MTDTVENAPRZO - Manter venc. na cópia financeiros do faturamento?"**, responsável por evitar que o vencimento copiado do pedido seja deslocado no faturamento

- **Lista:** selecione **Venda**, **Compra** ou **Ambos**, conforme o faturamento em que o vencimento deve ser mantido. A opção **Nenhum** (padrão) não mantém o vencimento em nenhum faturamento.

**(3)** Nas operações de compra, confira também o parâmetro **"FORCDTFATCOMPRA - Força Dt. Fat. c/ Base p/ Cálculo Venc. na compra?"**. Ele vem habilitado por padrão e faz com que o sistema utilize a data de faturamento como base sempre que precisar recalcular as parcelas. Desabilite-o caso o cálculo deva seguir a data definida no parâmetro **"DTCALCVENC"**.

**(4)** Localize, na tela **Preferências**, o parâmetro **"Tipo alteração da Data Vencimento(TOP) na Central - TIPALTDTVENCCEN"** e habilite-o para os casos em que houver alterações realizadas manualmente no financeiro da nota.

**OBSERVAÇÃO:**

Quando existem dois pedidos para o mesmo parceiro, mesmo que tenham data de vencimento e tipo de negociação idênticos, ao faturar agrupando em uma só nota, o sistema segue o cálculo normal da data de vencimento conforme configuração do tipo de negociação, ou seja, é um comportamento do sistema não manter a data do vencimento nesse caso.
