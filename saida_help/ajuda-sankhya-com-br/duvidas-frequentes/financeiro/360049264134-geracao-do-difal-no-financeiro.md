---
id: "360049264134"
titulo: "Geração do DIFAL no Financeiro"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360049264134-Gera%C3%A7%C3%A3o-do-DIFAL-no-Financeiro"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-11T14:04:17Z"
rotulos: ["Configuração", "DIFAL", "Portal de Vendas", "Impostos", "Financeiro", "Geração DIFAL financeiro", "Lançamento vendas portal", "Processo FCP similar", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# Geração do DIFAL no Financeiro

![Imagem 1: A geração do DIFAL no financeiro é feita através do Tipo de Negociação, incluindo uma parcela no título com a fórmula…](https://ajuda.sankhya.com.br/hc/article_attachments/15936750722455) A geração do DIFAL no financeiro é feita através do Tipo de Negociação, incluindo uma parcela no título com a fórmula **VLRICMSDIFALDEST**:

- Tela 'Tipos de Negociação' (Comercial » Arquivo » Cadastros) >> Aba 'Parcelas':

![Imagem 2: Tela 'Tipos de Negociação' (Comercial » Arquivo » Cadastros) >> Aba 'Parcelas':](https://ajuda.sankhya.com.br/hc/article_attachments/14472523212439)

Conforme demonstrado abaixo, esse campo refere-se ao 'Valor DIFAL UF Destino' da tabela de Nota/Pedido [TGFCAB]:

![Imagem 3: Conforme demonstrado abaixo, esse campo refere-se ao 'Valor DIFAL UF Destino' da tabela de Nota/Pedido (TGFCAB):](https://ajuda.sankhya.com.br/hc/article_attachments/14472528481047)

![Imagem 4: No portal de vendas, ao efetuar um lançamento de venda, o valor do DIFAL é lido da TGFCAB e depois lançado no…](https://ajuda.sankhya.com.br/hc/article_attachments/15936750723991) No portal de vendas, ao efetuar um lançamento de venda, o valor do DIFAL é lido da TGFCAB e depois lançado no financeiro com o valor do VLRICMSDIFALDEST:

![Imagem 5: No portal de vendas, ao efetuar um lançamento de venda, o valor do DIFAL é lido da TGFCAB e depois lançado no…](https://ajuda.sankhya.com.br/hc/article_attachments/14472566040471)
![Imagem 6: No portal de vendas, ao efetuar um lançamento de venda, o valor do DIFAL é lido da TGFCAB e depois lançado no…](https://ajuda.sankhya.com.br/hc/article_attachments/14472568560663)

**![Atenção](https://ajuda.sankhya.com.br/hc/article_attachments/15936750725911) Importante:**

Para **'Fundo de Combate a Pobreza'** servirá o mesmo processo, mas a fórmula será **VLRICMSFCP** na parcela do tipo de negociação.

**![Imagem 8: Observação:](https://ajuda.sankhya.com.br/hc/article_attachments/15936738404375)Observação:**

Se houver uma compensação financeira no lançamento da Nota Fiscal feita com DIFAL, o sistema a reconhecerá como um título. Sendo assim, o valor da referida Nota Fiscal será afetado, logo é necessário realizar esse lançamento através de um projeto adaptativo."

**Parcela do DIFAL não gerada no financeiro da nota (venda para consumidor não contribuinte):**

Se o imposto é calculado corretamente, mas a parcela do DIFAL não aparece no financeiro da nota fiscal gerada a partir de um pedido de venda, verifique o parâmetro **"Reproc. financ. se existir conf. parc independ. (PERREPFINPARIN)"**.

- Quando o parâmetro **"PERREPFINPARIN"** está **habilitado** e existe uma fórmula de parcela independente configurada para a UF do parceiro (**"Fórmulas p/ Parcelas Independentes"** — INSERIR CAMINHO DA TELA), o sistema **reprocessa o financeiro durante o faturamento do pedido de venda**. Ele desconsidera os títulos gerados originalmente no pedido e os recalcula conforme as configurações aplicáveis à nota fiscal, o que permite a geração da parcela do DIFAL.
- Quando o parâmetro está **desabilitado**, o financeiro do pedido é mantido no faturamento. Se o pedido não tiver a parcela do DIFAL, a nota fiscal também não a terá.

Para corrigir, **habilite o parâmetro "PERREPFINPARIN"** e acompanhe os próximos faturamentos de pedidos de venda para confirmar que a parcela do DIFAL é gerada na nota fiscal. Se o comportamento persistir, abra um ticket e anexe o arquivo **server.log** da data da ocorrência.
