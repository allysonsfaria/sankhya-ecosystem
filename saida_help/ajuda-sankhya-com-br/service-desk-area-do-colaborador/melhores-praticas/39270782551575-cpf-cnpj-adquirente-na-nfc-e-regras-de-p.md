---
id: "39270782551575"
titulo: "CPF/CNPJ Adquirente na NFC-e: regras de preenchimento e consulta no Portal de Vendas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39270782551575-CPF-CNPJ-Adquirente-na-NFC-e-regras-de-preenchimento-e-consulta-no-Portal-de-Vendas"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-10-29T01:26:08Z"
rotulos: ["Configuração", "Parceiro", "Portal de Vendas", "NFC-e", "Artigo criado KCS", "CVE - KCS"]
---

# CPF/CNPJ Adquirente na NFC-e: regras de preenchimento e consulta no Portal de Vendas

Este artigo explica como consultar a informação de **"CPF/CNPJ Adquirente"** no **"Portal de Vendas"** (Comercial » Consulta » Portal de Vendas) do sistema Sankhya, permitindo melhor identificação e controle dos dados dos clientes nas vendas com **"NFC-e"**.

### Campo CPF/CNPJ do Adquirente

O campo **"CPF/CNPJ Adquirente"** (CPFCNPJADQUIRENTE) está disponível nativamente no sistema e foi criado especificamente para **"NFC-e"**. Este campo permite informar o CPF ou CNPJ do consumidor quando a venda é feita para o **"Parceiro padrão da NFC-e"**, ou seja, para o cliente que não possui cadastro próprio.

Quando uma venda é realizada no **"Checkout"** e o cliente solicita o preenchimento do CPF ou CNPJ na nota, essa informação é gravada na própria nota e fica disponível no **"Portal de Vendas"**. Para visualizá-la, inclua a coluna **"CPF/CNPJ Adquirente"** na grade do portal (opção **"Configurar grade"**). O campo também pode ser utilizado nos filtros personalizados para identificar o adquirente nas operações.

**Importante:** Este campo é específico para operações de **"NFC-e"** onde há a captura do documento do consumidor final.

### Regras de preenchimento

Ao confirmar a NFC-e, o sistema valida o campo conforme as regras abaixo:

- O campo só deve ser preenchido quando o parceiro da nota é o **"Parceiro padrão da NFC-e"**, definido na tela **"Empresa"** (Comercial » Preferências » Empresa), aba **"Documentos Fiscais Eletrônicos » NFC-e"**. Para os demais parceiros, a NFC-e utiliza o CPF/CNPJ do cadastro do parceiro, e o preenchimento do campo é bloqueado na confirmação (CORE\_E02537).
- Para NFC-e do parceiro padrão com valor acima de R$ 10.000,00, o preenchimento é obrigatório (CORE\_E02538).
- Se o campo **"Nome Adquirente"** for informado, o **"CPF/CNPJ Adquirente"** também passa a ser obrigatório (CORE\_E02539).
- O CPF ou CNPJ informado precisa ser válido (CORE\_E02540).
- Sem o CPF/CNPJ, a NFC-e é emitida sem identificação do consumidor.

### Considerações Importantes

- O campo **"CPF/CNPJ Adquirente"** funciona nativamente apenas para operações com **"NFC-e"**.
- O campo pode ser exibido na grade e utilizado nos filtros do **"Portal de Vendas"**.
- A informação fica gravada na nota, e não no cadastro do **"Parceiro"**. Para clientes cadastrados, a NFC-e utiliza o CPF/CNPJ do próprio cadastro do parceiro.
