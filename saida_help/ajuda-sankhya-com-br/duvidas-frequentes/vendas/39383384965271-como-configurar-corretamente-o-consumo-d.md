---
id: "39383384965271"
titulo: "Como configurar corretamente o consumo de limite de crédito para pagamentos com cartão?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39383384965271-Como-configurar-corretamente-o-consumo-de-limite-de-cr%C3%A9dito-para-pagamentos-com-cart%C3%A3o"
trilha: "Dúvidas Frequentes > Vendas"
atualizado_em: "2026-11-10T18:01:57Z"
rotulos: ["Configuração", "Parceiro", "Crédito", "Financeiro", "Artigo criado KCS", "Financeiro - KCS", "Pagamento com Cartão"]
---

# Como configurar corretamente o consumo de limite de crédito para pagamentos com cartão?

O **Limite de Crédito** define o valor máximo em débitos em aberto que um parceiro pode ter. Vendas pagas com cartão de crédito ou de débito são garantidas pela operadora, então normalmente não deveriam reduzir o crédito disponível do cliente.

Este artigo mostra como configurar o sistema para que essas vendas não consumam o limite.

#### Defina o limite de crédito do parceiro

**(1)** Acesse a tela **Parceiros** (Configurações > Cadastros > Parceiros).

**(2)** Localize o parceiro e acesse a aba **Crédito**.

**(3)** Preencha o campo **Limite de Crédito** com o valor desejado.

**Bom saber:**

- **Campo em branco:** o sistema não valida o limite desse parceiro.
- **Limite 0,00:** o sistema também não valida, a menos que o parâmetro **VALLIMCREDZERO** esteja ativo.

#### Confirme que a validação de limite está ativa

A validação só acontece quando:

- o parâmetro **VALLIMCRED** está configurado para validar o limite de crédito;
- a operação é uma **venda**, um **pedido de venda** ou um **pedido de compra**;
- a TOP atualiza o financeiro, quando a opção escolhida no VALLIMCRED considera títulos a receber.

Quando o valor em aberto do parceiro somado ao da nota ultrapassa o limite, o sistema solicita a **Liberação do evento** (Limite de Crédito) antes de confirmar.

#### Configure o tipo de negociação de cartão (principal configuração)

Para notas e pedidos, quem define se a venda consome ou não o limite é o **tipo de negociação** da nota.

**Passo 1: ajuste o parâmetro**

**(1)** Acesse **Parâmetros** (Configurações > Avançado > Parâmetros).

**(2)** Localize o parâmetro **VALLIMCRETPV** ("Não consumir limite de crédito por Tipo de Negociação").

**(3)** Escolha a opção desejada:

| Opção | O que não consome limite |
| --- | --- |
| Nenhum | Tudo consome limite |
| Apenas crédito (padrão do sistema) | Vendas com subtipo Cartão de Crédito |
| Apenas débito | Vendas com subtipo Cartão de Débito |
| **Ambos (recomendado)** | Vendas com subtipo Cartão de Crédito ou Cartão de Débito |

**Passo 2: revise os tipos de negociação**

**(1)** Acesse **Tipos de Negociação** (Comercial > Arquivo > Cadastros > Tipos de Negociação).

**(2)** Confira se os tipos usados para cartão estão com o **Subtipo** "Cartão de Crédito" ou "Cartão de Débito".

> ⚠️ **Atenção:** se um tipo de negociação usado para cartão estiver com outro subtipo (por exemplo, "A Prazo"), o sistema vai tratar a venda como crédito concedido e ela consumirá o limite.

#### Vendas com várias formas de pagamento

Ao usar a opção **"Parcelar com vários tipos de título"** na aba Financeiro da nota, o que vale para o limite é o **tipo de negociação da nota**, e não o tipo de título de cada parcela.

- **Tipo de negociação com subtipo Cartão** (e o VALLIMCRETPV permitindo): nenhuma parcela da nota consome limite.
- **Tipo de negociação com outro subtipo:** todas as parcelas consomem limite, inclusive as pagas com cartão.

**Dica:** se é comum o cliente pagar parte no cartão e parte a prazo, avalie com a sua equipe qual tipo de negociação usar nesses casos, considerando o impacto no limite.

#### Títulos lançados diretamente no Financeiro

Para títulos incluídos diretamente no Financeiro (sem nota), quem controla o consumo é o **tipo de título**.

**(1)** Acesse **Parâmetros** e localize o parâmetro **VALLIMCRETIT** ("Não consumir limite de crédito por Tipo de Título"). Ele tem as mesmas opções da tabela anterior e o padrão do sistema é **Nenhum**.

**(2)** Acesse **Tipos de Título** (Financeiro > Cadastros > Tipos de Título) e confira se os tipos usados para cartão estão com o **Subtipo** "Cartão de Crédito" ou "Cartão de Débito".

#### E as vendas à vista?

Notas com tipo de negociação de subtipo **"À Vista"** não passam pela validação de limite, então não pedem liberação.

Porém, enquanto os títulos dessas vendas estiverem **em aberto** (não baixados), eles são somados ao valor consumido do parceiro e podem bloquear as próximas vendas a prazo. Por isso, mantenha a baixa desses títulos em dia.

#### Outros parâmetros úteis

- **LIMCREDMATRIZ** (Limite de crédito por matriz): o limite é validado pelo cadastro do parceiro **matriz**, somando os débitos da matriz e das filiais. Se a matriz não tiver limite configurado, não há validação.
- **VALLIMCREDZERO** (Validar limite de crédito com valor zero): parceiros com limite **0,00** passam a ser validados, e qualquer venda a prazo pedirá liberação.

#### Resumo

✅ Configure o **VALLIMCRETPV** como **Ambos**, para vendas e pedidos com cartão.

✅ Configure o **VALLIMCRETIT** como **Ambos**, para títulos lançados direto no Financeiro.

✅ Revise o **subtipo** dos **tipos de negociação** e dos **tipos de título** usados para cartão.

✅ Em vendas com várias formas de pagamento, lembre que vale o **tipo de negociação da nota**.

✅ Mantenha os títulos à vista **baixados** e o **limite de crédito** dos parceiros atualizado.
