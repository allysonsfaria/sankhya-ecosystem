---
id: "43548139116311"
titulo: "Subordem de PI gerada na OP do PA mesmo com estoque disponível"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548139116311-Subordem-de-PI-gerada-na-OP-do-PA-mesmo-com-estoque-dispon%C3%ADvel"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-10T12:13:09Z"
rotulos: ["Artigo criado KCS", "Produção - KCS"]
---

# Subordem de PI gerada na OP do PA mesmo com estoque disponível

A geração de subordem de Produto Intermediário (PI) ao lançar uma Ordem de Produção (OP) de Produto Acabado (PA) depende de como o vínculo entre PI e PA está configurado. Dependendo dessa configuração, o sistema pode gerar a subordem do PI mesmo havendo saldo em estoque, o que causa produção desnecessária e inconsistências no controle de produção.

Para evitar isso, revise as configurações do vínculo PI x PA, em especial os campos “Tipo do PI”, “Tipo de sub-ordem” e a marcação “Considerar quantidade em estoque”.

### Configuração correta do vínculo PI x PA

Acesse a tela "**Composição do Produto"** (Produção » Cadastros » Composição do Produto), selecione o PA e vá até a aba "**Matérias-Primas"**. No botão "**Outras Opções..."**, clique em "**Configurações do PI"**. Nesse pop-up ficam os campos que definem a relação entre o PI e o PA.

#### Tipo do PI

Define se, para fabricar o PA, o PI será buscado do estoque ou produzido por sub-ordem.

- **Estoque:** o PI é tratado como as demais matérias-primas, ou seja, o sistema entende que sempre haverá estoque disponível. Nesse caso, em nenhuma circunstância será lançada sub-ordem para o PI, seja no lançamento manual da OP ou no cálculo de demanda indireta do Planejamento de Produção / MRP I.
- **Sub-ordem:** o sistema lança uma OP para o PI vinculada à OP do PA. Nesse caso, o campo “Tipo de sub-ordem” define o comportamento.

#### Tipo de sub-ordem

Só é relevante quando o “Tipo do PI” é “Sub-ordem”.

- **Sempre iniciar uma nova:** sempre que o sistema inicia uma ordem principal, lança uma sub-ordem para os PIs.
- **Iniciar quando não existir em aberto:**
  - No rascunho do lançamento da OP, o sistema verifica se já existe sub-ordem do PI no rascunho. Se existir, aproveita essa sub-ordem para atender à demanda dos PAs que usam o PI.
  - Ao lançar a OP, antes de criar a sub-ordem, o sistema verifica se existe uma ordem em aberto para o PI. Se não existir, lança uma nova.
- **Sempre usar uma em aberto:**
  - No rascunho, o sistema aproveita a sub-ordem do PI já existente no rascunho, se houver.
  - Ao lançar a OP, gera uma dependência com uma OP do PI aberta anteriormente, desde que ela tenha quantidade suficiente para a demanda dos PAs da ordem principal. Caso contrário, as OPs não podem ser lançadas.

#### Considerar quantidade em estoque

Esta marcação é o que faz o sistema levar em conta o saldo do PI antes de lançar a sub-ordem. Com ela ativa, o tamanho do lote da OP do PI será a quantidade necessária menos a quantidade em estoque, arredondada conforme a configuração de lote (lote mínimo e múltiplo ideal).

Ela só fica habilitada quando o “Tipo do PI” é “Sub-ordem”. Sem essa marcação, o sistema não desconta o estoque ao dimensionar a sub-ordem.

**Resumo para o cenário de subordem gerada com saldo disponível**

- Se a intenção é consumir sempre do estoque, configure o “Tipo do PI” como **Estoque**.
- Se a intenção é usar sub-ordem, mas descontando o saldo existente, mantenha **Sub-ordem** e marque **Considerar quantidade em estoque**.
- Verifique também o “Tipo de sub-ordem”: com “Sempre iniciar uma nova”, o sistema lança sub-ordem a cada ordem principal.

### Impacto do saldo em estoque do PI

Quando o PI está configurado para ser consumido do estoque, o sistema verifica o saldo disponível no momento do lançamento da OP do PA. Se houver saldo suficiente, não será gerada subordem de PI. Caso contrário, será necessário produzir o PI antes de iniciar a produção do PA.

Se o PI estiver configurado como **"Sub-ordem"** e o **"Tipo de sub-ordem"** for **"Sempre iniciar uma nova"**, o sistema irá gerar a subordem mesmo que exista saldo em estoque, o que pode resultar em produção desnecessária. Por isso, é fundamental alinhar a configuração ao processo real da empresa.

### Boas práticas para evitar inconsistências

**(1)**  Revise periodicamente as configurações de **"Tipo do PI"** e **"Tipo de sub-ordem"** no processo produtivo, garantindo que estejam de acordo com a política de estoque e produção da empresa.

**(2)** Utilize relatórios de saldo e movimentação para identificar possíveis excessos de produção ou estoques ociosos.

**(3)** Treine os usuários responsáveis pelo lançamento de OPs para que compreendam o impacto das configurações e do saldo em estoque.

Seguindo essas orientações, é possível evitar a geração indevida de subordens de PI, otimizando o processo produtivo e garantindo maior controle sobre o estoque e a produção.
