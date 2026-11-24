---
id: "45121780290071"
titulo: "Não Foi Encontrado Endereço de Checkout Disponível Compatível com a Área de Conferência"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45121780290071-N%C3%A3o-Foi-Encontrado-Endere%C3%A7o-de-Checkout-Dispon%C3%ADvel-Compat%C3%ADvel-com-a-%C3%81rea-de-Confer%C3%AAncia"
trilha: "Solução de Problemas > WMS"
atualizado_em: "2026-11-18T14:05:09Z"
rotulos: ["WMS - KCS"]
---

# Não Foi Encontrado Endereço de Checkout Disponível Compatível com a Área de Conferência

**MENSAGEM**

Não Foi Encontrado Endereço de Checkout Disponível Compatível com a Área de Conferência

**SITUAÇÃO**

A situação ocorre ao concluir a tarefa de separação de um pedido no Coletor WMS, momento em que o sistema não encontra um endereço de checkout disponível compatível com a área de conferência do pedido/tarefa.

**SOLUÇÃO**

**(1)** Verifique se existe um endereço de checkout cadastrado e vinculado à área de conferência do pedido.

**(2)** Confira se os checkouts compatíveis estão ocupados por outras tarefas de separação. Se estiverem, aguarde a liberação ou finalize as separações pendentes.

**(3)** Caso não exista um checkout vinculado à área de conferência, realize o cadastro e a associação de um endereço compatível.

**(4)** Após os ajustes, tente concluir a separação novamente.

**CAUSA**

Durante a conclusão da separação, o sistema busca um endereço de checkout disponível que esteja vinculado à mesma área de conferência da tarefa.

O erro ocorre quando não existe nenhum endereço de checkout cadastrado para essa área ou quando todos os endereços compatíveis estão ocupados por outras tarefas de separação.

Esse comportamento impede que o pedido seja concluído sem um endereço definido para aguardar a conferência.
