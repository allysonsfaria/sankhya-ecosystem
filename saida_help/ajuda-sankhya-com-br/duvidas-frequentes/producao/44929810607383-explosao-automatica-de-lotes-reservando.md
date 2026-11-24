---
id: "44929810607383"
titulo: "Explosão automática de lotes reservando lote de outro local. Como resolver?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44929810607383-Explos%C3%A3o-autom%C3%A1tica-de-lotes-reservando-lote-de-outro-local-Como-resolver"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T21:12:59Z"
rotulos: ["Artigo criado KCS", "Produção - KCS"]
---

# Explosão automática de lotes reservando lote de outro local. Como resolver?

Ao realizar a explosão automática de lotes, o sistema gera a reserva com um lote que está em outro local de estoque, diferente do local esperado no processo (por exemplo, um local de divergência de inventário ou avarias). O lote selecionado é sempre o de menor data de validade.

####

#### Por que a explosão traz um lote de outro local?

**(1)** Com a opção **“Agrupar local na validação de estoque”** (Configurações » Cadastros » Produtos » Grupos de Produtos/Serviços), **aba Estoque** habilitada, a validação considera a empresa e todos os locais que não são independentes. Essa configuração também impacta as transferências da explosão automática de lotes.

Assim, se o lote de validade mais próxima estiver em outro local que participa da validação, ele é o escolhido.

**(2)** Confirmar se **“Agrupar local na validação de estoque”** deve estar habilitado no grupo do produto ou não.

**(3)** Avaliar se o local de divergência ou avaria pode ser configurado como **independente**, já que locais independentes são validados à parte. Esse ponto deve ser testado em homologação.

**(4)** Revisar o saldo de lotes mantido nesses locais para o mesmo produto e empresa.

**Observação:** Apenas para a **reserva**. Na baixa, o sistema não analisa o estoque agrupando locais, pois o saldo poderia ficar negativo se o local utilizado não tivesse estoque suficiente.
