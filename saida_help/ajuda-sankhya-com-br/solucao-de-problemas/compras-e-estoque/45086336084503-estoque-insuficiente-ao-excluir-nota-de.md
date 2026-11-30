---
id: "45086336084503"
titulo: "Estoque insuficiente ao excluir nota de transferência entre locais"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45086336084503-Estoque-insuficiente-ao-excluir-nota-de-transfer%C3%AAncia-entre-locais"
trilha: "Solução de Problemas > Compras e Estoque"
atualizado_em: "2026-11-24T23:35:54Z"
rotulos: ["Transferência", "Estoque Insuficiente", "Artigo criado KCS", "CVE - KCS", "transferência entre locais", "local destino"]
---

# Estoque insuficiente ao excluir nota de transferência entre locais

**Mensagem**

Erro: [código do produto] - Estoque: 0 Empresa: [código da empresa] Produto: [código do produto] Local: [código do local] Controle:

**Situação**

Ao tentar **excluir uma nota de transferência entre locais**, o sistema apresenta a mensagem de estoque insuficiente e **bloqueia a exclusão**. Isso acontece porque não há estoque próprio do produto no local de destino da transferência.

**Solução**

**(1)** Consulte o **saldo de estoque próprio** do produto no local de destino da transferência e confirme se existe quantidade disponível.

**(2)** Acesse o cadastro do produto na tela **"Produtos"** (Configurações » Cadastros » Produtos » Produtos) aba medidas e estoque sub aba estoque e verifique se a opção **"Usa local"** está habilitada.

**(3)** Se a opção **"Usa local"** não estiver habilitada e a empresa quiser controlar o produto por local, lance uma **nota de ajuste de estoque (saída)** para retirar do **local "0"** as quantidades existentes.

**(4)** Volte ao cadastro do produto e **habilite a opção "Usa local"**.

**(5)** Realize as movimentações necessárias, **incluindo ou transferindo os saldos entre os locais**, para que o estoque fique distribuído corretamente.

Execute os passos 3 a 5 somente se a empresa quiser que o produto passe a ter controle de estoque por local.

**Causa**

Ao excluir a nota de transferência, o sistema realiza o **movimento inverso**: retira a quantidade do local de destino e a devolve ao local de origem. Caso o local destino não possua estoque, o sistema não permite a exclusão.

**Nota**: Se os produtos foram movimentados com a opção **"Usa local"** desabilitada no cadastro, o sistema não permite informar o local nas movimentações e registra o saldo no **local "0"**.
