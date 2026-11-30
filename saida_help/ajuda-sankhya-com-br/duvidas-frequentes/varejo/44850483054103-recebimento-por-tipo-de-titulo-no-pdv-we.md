---
id: "44850483054103"
titulo: "Recebimento por Tipo de Título no PDV Web: entenda como o banco e a conta são definidos."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850483054103-Recebimento-por-Tipo-de-T%C3%ADtulo-no-PDV-Web-entenda-como-o-banco-e-a-conta-s%C3%A3o-definidos"
trilha: "Dúvidas Frequentes > Varejo"
atualizado_em: "2026-11-24T18:11:13Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Varejo - KCS"]
---

# Recebimento por Tipo de Título no PDV Web: entenda como o banco e a conta são definidos.

O PDV Web utiliza a conta do operador de caixa nos recebimentos realizados pelo botão **"Tipo de Título"**, pois essa modalidade desconsidera o Tipo de Negociação informado no cabeçalho da venda.

O comportamento varia conforme a opção utilizada no recebimento:

- **Tipo de Negociação:** o sistema considera o banco e a conta configurados nas parcelas do Tipo de Negociação informado no cabeçalho.
- **Tipo de Título:** o financeiro é gerado no momento do recebimento, conforme a forma de pagamento escolhida pelo consumidor (dinheiro, crédito ou débito via TEF/POS). Como o Tipo de Título não possui banco e conta vinculados, o sistema utiliza a conta do operador de caixa logado para gerar a movimentação financeira.

Esse comportamento é esperado e não indica erro de configuração no Tipo de Negociação. Portanto, mesmo que o banco seja alterado nas parcelas do Tipo de Negociação, a movimentação financeira continuará utilizando a conta do operador caso o recebimento seja realizado pelo botão **"Tipo de Título"**.

**Importante:** nos recebimentos por Tipo de Título realizados com cartão, a definição do banco e da conta ocorre posteriormente, durante a conciliação de cartões, etapa em que são realizadas a conferência com a adquirente e a baixa dos movimentos financeiros.

#### **(1)** Recebimentos via Pix TEF

Nos recebimentos realizados via **Pix TEF**, o sistema considera o **banco e a conta** configurados nas **Preferências da Empresa** (Comercial » Preferências » Empresa), na aba **Pix**, no campo **Conta para Recebimento PIX TEF**.

Nesse cenário, o sistema não considera os dados bancários configurados no Tipo de Negociação.

Para alterar o banco e a conta utilizados nos recebimentos via Pix TEF, acesse as Preferências da Empresa e ajuste a informação no campo **Conta para Recebimento PIX TEF**.
