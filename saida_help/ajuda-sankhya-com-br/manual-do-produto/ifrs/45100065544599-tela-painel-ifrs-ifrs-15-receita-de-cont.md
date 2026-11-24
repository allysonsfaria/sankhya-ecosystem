---
id: "45100065544599"
titulo: "Tela Painel IFRS — IFRS 15 (Receita de Contratos)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos"
trilha: "Manual do Produto > Fiscal e Contábil > Contábil > IFRS"
atualizado_em: "2026-11-17T18:13:01Z"
---

# Tela Painel IFRS — IFRS 15 (Receita de Contratos)

**Módulo:** Contabilidade
**Caminho de acesso:** Contabilidade › Rotinas › IFRS › Painel IFRS › aba IFRS 15
**Versão mínima:** Módulo Contábil 5.29.0

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#oque)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#antes)
- [Sub-aba Cadastros](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#cadastros)
- [Sub-aba Configurar contrato](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#configurar)
- [Sub-aba Contabilizar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#contabilizar)
- [Sub-abas Contratos e Parcelas](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#contratos)
- [Mensagens, bloqueios e como resolver](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#mensagens)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#atencao)

## O que é e para que serve

A aba **IFRS 15** do **Painel IFRS** reúne tudo o que o painel faz para a receita de contratos com clientes: do cadastro do reconhecimento à contabilização, alteração de valor e estorno. O valor do contrato entra como receita diferida e vai sendo reconhecido como receita, parcela a parcela. A aba **não cria contratos**: ela configura o tratamento contábil de contratos que já existem no ERP.

A aba tem cinco sub-abas: **Contratos**, **Parcelas**, **Cadastros**, **Configurar contrato** e **Contabilizar**. O botão **Novo IFRS 15** abre a configuração de um contrato novo. Para as demais abas do painel (visão geral, vínculo financeiro, relatórios e agendamentos), veja [Tela Painel IFRS](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100049291415).

![Sub-aba Contratos da aba IFRS 15, com os filtros e a barra de ações sobre os contratos](https://ajuda.sankhya.com.br/hc/article_attachments/45100522953367)

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Antes de começar

O contrato precisa estar cadastrado na tela **Contratos** e o plano de contas da empresa precisa ter as contas necessárias, todas analíticas e ativas (veja os pré-requisitos em [Tela Painel IFRS](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100049291415#antes)). Depois, siga esta ordem:

1. Cadastre o **reconhecimento**: método de reconhecimento e as seis contas (receita, contrapartida da receita, receita diferida, contrapartida da receita diferida, ativo de contrato e contrapartida do ativo de contrato).
2. Cadastre a **obrigação de desempenho**, apontando para um reconhecimento.
3. **Configure o contrato**: escolha contrato e obrigação, informe valor e início do reconhecimento, confira a prévia do cronograma e salve.
4. **Inicie a contabilização**: o painel lança o valor total do contrato na receita diferida.
5. **Contabilize** as parcelas de cada mês, manualmente ou pelo agendador.

Contabilizar, alterar valor e estornar só ficam disponíveis depois do passo 4. Sem ele, a receita diferida não foi registrada e a parcela reconheceria receita contra um saldo inexistente.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Sub-aba Cadastros

A sub-aba **Cadastros** reúne as duas bases que a configuração de contrato consome, na ordem em que precisam ser preenchidas: primeiro o **reconhecimento** (método e contas), depois a **obrigação de desempenho**, que aponta para um reconhecimento. A sub-aba traz duas grades, com a barra padrão do ERP (atualizar, configurar colunas) e o botão **Editar**. Se nenhum registro estiver selecionado ao editar, aparece "Selecione um registro na lista".

![Sub-aba Cadastros da aba IFRS 15, com a área Reconhecimentos e o botão Novo reconhecimento](https://ajuda.sankhya.com.br/hc/article_attachments/45100492267927)

### Reconhecimento

O reconhecimento define como a receita de um contrato será distribuída no tempo e em quais contas ela será lançada. Para criar:

1. Em **Cadastros**, na grade **Reconhecimentos**, clique em **Novo reconhecimento**.
2. Informe o **Nome**. É obrigatório.
3. Escolha o **Tipo de reconhecimento** (métodos abaixo). Os parâmetros da tela mudam conforme o tipo.
4. Preencha as seis contas contábeis: **Receita**, **Contrapartida receita**, **Receita diferida**, **Contrapartida receita diferida**, **Ativo de contrato** e **Contrapartida ativo de contrato**. As seis são obrigatórias na tela.
5. Clique em **Salvar reconhecimento**. Aparece "Reconhecimento salvo com sucesso".

Ao salvar, o painel confere: nome preenchido; seis contas informadas; nenhum par com a mesma conta no débito e no crédito; e, conforme o tipo, etapas ou marcos informados e fechando em 100%.

![Formulário Novo reconhecimento, com Nome, Tipo de reconhecimento, os parâmetros do tipo Linear e as seis contas…](https://ajuda.sankhya.com.br/hc/article_attachments/45100492350871)

#### Métodos de reconhecimento

| Método | Como a receita é distribuída | Parâmetros |
| --- | --- | --- |
| **Linear** | Em parcelas regulares ao longo do prazo | Quantidade de parcelas, periodicidade (mensal, quinzenal ou semanal), dia do reconhecimento e distribuição (igual, incremento ou decremento) |
| **Percentual de execução** | Em etapas, cada uma com um percentual do contrato | Lista de etapas com meses após o início e percentual. A soma precisa fechar em 100% |
| **Marco de contrato** | Quando cada marco é atingido | Lista de marcos com sequência, descrição, meses após o início, tipo (percentual fixo ou valor do contrato) e valor ou percentual |
| **Evento único** | 100% do valor em uma única data | Descrição e data do evento |
| **Consumo / unidade** | Conforme o consumo apurado por período | Unidade e valor por unidade. Não gera parcelas automaticamente; a tela avisa que o método está em construção |

#### Regras do método Linear

- **Igual:** o valor do contrato é dividido em partes iguais. Qualquer centavo de arredondamento vai para a última parcela, de modo que a soma fecha o valor do contrato ao centavo.
- **Incremento:** a primeira parcela recebe o percentual inicial e cada parcela seguinte soma o incremento informado. Quando o acumulado atinge ou passa de 100%, a parcela corrente leva só o que falta e o cronograma termina ali, mesmo com parcelas restantes. Percentual inicial e incremento precisam ser maiores que zero.
- **Decremento:** a primeira parcela recebe o percentual inicial e cada parcela seguinte subtrai o decremento informado. Só é aceito se os percentuais fecharem 100% dentro da quantidade de parcelas; senão, o sistema recusa e informa quanto falta ("Os percentuais do parcelamento decrescente somam X%: faltam Y% para fechar o valor do contrato"). A última parcela leva o centavo que sobrar.
- O percentual inicial nunca pode ser 100% ou mais.
- **Datas:** a primeira parcela cai na data de início do reconhecimento. As seguintes caem a cada mês, 15 dias ou 7 dias, conforme a periodicidade. Na periodicidade mensal, se o mês de destino é mais curto, o dia é ajustado (31/08 mais um mês resulta em 30/09).

#### Regras de Percentual de execução e Marco de contrato

- Cada etapa ou marco precisa ter percentual ou valor. Sem nenhum dos dois, o sistema recusa citando o número da etapa.
- A soma das etapas precisa igualar o valor do contrato, com tolerância de R$ 0,01. Se não fechar, o sistema recusa mostrando a soma e o valor do contrato.
- A última etapa leva o que sobrar, para o total fechar exato. A coluna **A reconhecer** de cada parcela é o saldo após ela.
- Valores calculados por percentual são truncados na segunda casa decimal antes do ajuste da última etapa.
- No modo valor do contrato do marco, a coluna **Valor / %** recebe o valor em reais.

### Obrigação de desempenho

A obrigação é o compromisso de entrega que gera a receita. Cada obrigação aponta para um reconhecimento, e é ela que se escolhe ao configurar um contrato.

1. Em **Cadastros**, na grade **Obrigações de desempenho**, clique em **Nova obrigação**.
2. Informe o **Nome** (obrigatório: "Informe o nome da obrigação").
3. Escolha o **Reconhecimento vinculado** (obrigatório: "Vincule um reconhecimento à obrigação").
4. Clique em **Salvar obrigação**.

Para alterar um cadastro existente, selecione a linha e use o botão **Editar** da barra da grade.

![Grade de reconhecimentos cadastrados e formulário da obrigação de desempenho, com Nome e Reconhecimento vinculado](https://ajuda.sankhya.com.br/hc/article_attachments/45100516055831)

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Sub-aba Configurar contrato

A sub-aba **Configurar contrato** liga um contrato já cadastrado no ERP a uma obrigação de desempenho, informa o valor e a data de início do reconhecimento e gera o cronograma de parcelas. É a etapa que transforma o contrato em algo que o painel consegue contabilizar. Antes de começar, o contrato precisa existir na tela **Contratos**, e o reconhecimento e a obrigação de desempenho precisam estar cadastrados (veja [Sub-aba Cadastros](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#cadastros)).

1. Na sub-aba **Contratos**, localize o contrato e use **Configurar** (ou dê um duplo clique na linha). Também é possível abrir pela sub-aba **Configurar contrato**.
2. Em **Dados do contrato**, escolha o **Contrato** e a **Obrigação**. Se a obrigação desejada não existe, o link **Cadastrar →** leva ao cadastro.
3. Informe o **Valor do contrato** e o **Início do reconhecimento**. A data de início determina a primeira parcela do cronograma.
4. Ao escolher a obrigação, a tela carrega o reconhecimento vinculado e exibe as **Contas contábeis herdadas** (somente leitura). Para trocar uma conta, edite o reconhecimento em **Cadastros**.
5. Confira a **Prévia do cronograma**: para cada parcela aparecem **Data prevista**, **A reconhecer**, **Acumulado** e **Saldo**.
6. Use **Salvar configuração**. O sistema grava a configuração e gera as parcelas, todas com status **A contabilizar**.
7. Quando o cronograma estiver correto, use **Iniciar contabilização** (veja [Iniciar contabilização](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#iniciar)).

Regras da configuração:

- Cada contrato aceita uma única configuração nesta versão. Se o contrato já tem configuração, o painel avisa ("Contrato já configurado") e oferece **Abrir existente**.
- A tela exige as seis contas contábeis do reconhecimento. Na gravação, o sistema confere que as contas de receita, receita diferida e ativo de contrato (com suas contrapartidas) estão preenchidas.
- A empresa, o projeto e o centro de resultado usados nos lançamentos vêm do próprio contrato.
- O cronograma é gerado conforme o método do reconhecimento: **Linear**, **Percentual de execução** (por etapas), **Marco de contrato** ou **Evento único**. O método **Consumo / unidade** não gera cronograma: a tela avisa que o reconhecimento depende do consumo apurado por período (em construção).
- Se houver qualquer parcela já contabilizada, a configuração de parcelas não pode ser editada: o sistema recusa com a mensagem "Não é possível editar a configuração de parcelas, pois já existem parcelas contabilizadas." Para mudar o valor depois disso, use **Alterar valor** (veja [Alterar valor do contrato](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#alterarvalor)).
- Se o cronograma não tem parcelas a prever com os parâmetros atuais, a tela informa "Não há parcelas a prever com os parâmetros atuais do reconhecimento."

![Sub-aba Configurar contrato, com Dados do contrato, Contas contábeis herdadas e Prévia do cronograma](https://ajuda.sankhya.com.br/hc/article_attachments/45100523330583)

### Iniciar contabilização

É a etapa que registra a **receita diferida**: o valor total do contrato é lançado uma vez, antes de qualquer parcela ser reconhecida.

1. Com a configuração salva, use **Iniciar contabilização**. Abre a janela **Lançar contrato de receita**.
2. Informe o **Lote** e a **Referência** (mês) em que o lançamento deve entrar.
3. Confirme. O sistema lança o valor total do contrato e marca o contrato como contabilização iniciada.

O lançamento é um débito na contrapartida da receita diferida e um crédito na receita diferida, pelo valor total do contrato, no lote e na referência informados. Ele fica no cronograma como a linha âncora **Contrato** (parcela zero, já contabilizada).

- Só pode ser feito uma vez por contrato ("A contabilização deste contrato já foi iniciada — não é possível iniciá-la novamente.").
- Contrato estornado não pode ser contabilizado de novo.
- Sem este passo, o painel não deixa contabilizar, renegociar nem estornar: a mensagem é "Este contrato ainda não teve a etapa 'Iniciar contabilização', que registra a receita diferida."
- O lote precisa existir para a empresa do contrato na referência informada; caso contrário, o painel informa que o lote não existe e orienta a verificar o número ou criar o lote na contabilidade.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Sub-aba Contabilizar

A sub-aba **Contabilizar** reúne as três operações do dia a dia sobre um contrato já iniciado, em três segmentos: **Contabilizar**, **Alterar valor** e **Estornar**.

### Contabilizar parcelas

1. Escolha os filtros da fila: **Empresa**, **Reconhecimento**, **Contrato** (ou **Todos**) e o **Mês de referência**. A opção **Todas as parcelas do mês** inclui parcelas de todos os contratos que vencem no mês.
2. A fila mostra as parcelas com status **A contabilizar**. Marque as que deseja lançar.
3. Informe o **Lote** e a **Referência** do lançamento (sem eles, a tela pede "Informe o lote e a referência antes de continuar.").
4. Use **Contabilizar selecionadas**. O painel mostra uma confirmação do tipo "Serão contabilizadas X parcela(s) de Y contrato(s), em Z empresa(s). Cada parcela é lançada com a empresa e as contas do próprio contrato."
5. Confirme. O resultado informa quantas parcelas foram contabilizadas e lista as recusadas, cada uma com o contrato e o motivo.

O que o sistema faz:

- Agrupa as parcelas por contrato e processa cada contrato com a sua própria configuração: empresa, contas, centro de resultado e projeto.
- Para cada parcela, cria um lançamento com débito na contrapartida da receita e crédito na receita, pelo valor reconhecido da parcela, e muda o status da parcela para **Contabilizado**.
- Cada parcela recebe um número de lançamento novo na empresa, em sequência, dentro do lote informado. Contratos diferentes da mesma empresa no mesmo lote seguem a mesma numeração.
- Se houver exatamente um título financeiro compatível com a parcela, o lançamento é vinculado a ele automaticamente (veja a aba Vínculo financeiro em [Tela Painel IFRS](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100049291415#vinculo)). A ausência de título ou uma ambiguidade nunca impede a contabilização; o que não vincular na hora fica para a varredura periódica.

Uma parcela é recusada, sem barrar as demais, quando o contrato está estornado, o contrato está sem contabilização iniciada, há contas contábeis obrigatórias sem preenchimento, o lote não existe para a empresa na referência ou a parcela não está com status **A contabilizar**.

Exemplo: contrato de 120.000, linear em 12 parcelas de 10.000, contabilização iniciada em janeiro. Em fevereiro, o usuário contabiliza a parcela 2: débito de 10.000 na contrapartida da receita e crédito de 10.000 na receita. A parcela 2 vira **Contabilizado** e o saldo a reconhecer cai para 100.000.

![Segmento Contabilizar da aba IFRS 15, com os filtros da fila, lote, referência e as parcelas a contabilizar](https://ajuda.sankhya.com.br/hc/article_attachments/45100516235415)

### Alterar valor do contrato (remensuração e renegociação)

O segmento **Alterar valor** muda o valor do que ainda falta reconhecer quando o contrato muda de valor.

- Só funciona em contrato com contabilização iniciada e não estornado ("Contrato estornado: não aceita renegociação.").
- Somente parcelas não contabilizadas são alteradas. Parcela já contabilizada nunca é editada ("Não é possível editar uma parcela que já foi contabilizada!").
- A diferença é lançada como um ajuste no lote e na referência informados, e gravada no cronograma como uma linha âncora **Ajuste**, com o tipo do evento que a originou.
- O painel mostra o **Total atual**, o **Total após o evento** e a **Diferença** antes de aplicar.
- Há duas famílias de evento, porque a norma trata cada uma de forma diferente: **Remensuração** (o contrato não mudou; o preço variou por algo que já estava previsto) e **Renegociação** (as partes mudaram o acordo).

| Evento | Quando usar | Efeito |
| --- | --- | --- |
| **Mudança no preço da transação** (remensuração) | Uma cláusula já existente alterou o preço | A parte que cabe ao que já foi reconhecido vai à receita do período; o restante ajusta a receita diferida |
| **Modificação prospectiva** (renegociação) | O que falta entregar é distinto do que já foi entregue | Só o que falta é realocado; nada vai ao resultado |
| **Modificação catch-up cumulativo** (renegociação) | O que falta não é distinto do que já foi entregue | Mesmo cálculo da mudança de preço: o acerto do que já foi entregue vai à receita do período |

O aumento de escopo a preço de venda isolado não aparece na lista de eventos: a norma o trata como contrato separado, e o caminho é cadastrar um novo contrato para o escopo adicional.

Quem decide entre prospectiva e catch-up é o usuário, ao escolher o tipo do evento; o painel não tem cadastro que permita decidir isso sozinho. A tela pede o **Tipo do evento** antes de continuar ("Escolha o tipo do evento antes de continuar.").

O valor novo de cada parcela pendente não é digitado: o servidor reescala todas as pendentes pelo mesmo fator, preservando a forma do cronograma original (um cronograma de marcos continua de marcos; um linear continua linear). A última parcela absorve o resíduo de arredondamento para a soma fechar. A prévia na tela usa o mesmo cálculo que será gravado.

![Segmento Alterar valor da aba IFRS 15, com as opções Remensuração e Renegociação](https://ajuda.sankhya.com.br/hc/article_attachments/45100500467351)

![Segmento Alterar valor com um contrato selecionado: a grade lista as parcelas com data prevista, valor atual e novo…](https://ajuda.sankhya.com.br/hc/article_attachments/45100523641623)

#### Mudança de preço e catch-up

- Progresso = reconhecido ÷ preço antigo.
- Receita devida = novo preço × progresso.
- Ajuste no resultado = receita devida − reconhecido.
- Ajuste na receita diferida = (novo preço − preço antigo) − ajuste no resultado.

Exemplo: 24 parcelas de 10.000, 12 já contabilizadas, preço passa de 240.000 para 252.000. Progresso de 50%; receita devida de 126.000; já reconhecidos 120.000. Assim, 6.000 vão ao resultado e 6.000 à receita diferida, e as parcelas 13 a 24 passam a 10.500.

#### Modificação prospectiva

- Restante = soma das parcelas pendentes + valor da modificação. O que já foi reconhecido não é tocado.
- O ajuste no resultado é sempre zero; o valor da modificação vai inteiro à receita diferida.
- O valor da modificação pode ser negativo (redução prospectiva), mas não pode ser maior que o saldo diferido.
- Exige parcela pendente: contrato todo reconhecido não aceita esta modalidade.

Exemplo: 24 parcelas de 10.000, 12 reconhecidas, modificação de +24.000. A receita diferida vai de 120.000 a 144.000, as parcelas 13 a 24 passam a 12.000 e nada vai ao resultado.

#### Lançamento do ajuste

Em mudança de preço e catch-up, com aumento de preço: débito na contrapartida da receita diferida pela variação total; crédito na receita pelo ajuste no resultado; crédito na receita diferida pelo restante. Com redução, os sentidos se invertem. Em ajuste por parcelas manuais (valor digitado), a diferença vai inteira contra a receita diferida: com sinal positivo, débito na contrapartida da receita diferida e crédito na receita diferida; com sinal negativo, o inverso.

Mensagens relacionadas:

- "Nada a alocar: o preço da transação continua o mesmo."
- "Informe o valor da modificação: sem ele não há o que alocar."
- "Novo preço da transação inválido."
- "Contrato sem parcelas: não há base de alocação."
- "As parcelas pendentes somam mais que o preço da transação: o cronograma e o valor do contrato estão divergentes."

### Estornar o restante do contrato

O segmento **Estornar** encerra o reconhecimento do que ainda não foi contabilizado, revertendo a receita diferida das parcelas pendentes e marcando o contrato como estornado.

1. Na sub-aba **Contabilizar**, escolha **Estornar** e selecione o contrato.
2. A tela lista as parcelas com a situação **Será estornada** (as pendentes).
3. Com o **Lote** e a **Referência** do estorno informados, use **Estornar restante** e confirme em **Estornar parcelas pendentes**. O aviso informa que todas as parcelas pendentes serão estornadas e o contrato será marcado como estornado.

O que o sistema faz:

- Para cada parcela pendente, lança débito na receita diferida e crédito na contrapartida da receita diferida (o inverso do lançamento inicial) e muda o status para **Estornado**.
- Marca o contrato como estornado. A partir daí, o contrato não aceita contabilizar, renegociar ou estornar de novo.
- As parcelas já contabilizadas permanecem como estão.

O estorno é bloqueado quando o contrato está sem contabilização iniciada; quando já está estornado ("Este contrato já está estornado — não há parcelas pendentes para estornar."); quando não há parcela pendente ("Não há parcelas pendentes para estornar."); quando há contas obrigatórias não preenchidas; e quando a data de referência ou o lote não foram informados.

| **🚨 Risco operacional**  O estorno é irreversível: todas as parcelas pendentes são estornadas e o contrato passa a não aceitar nenhuma nova operação no painel. |
| --- |

![Segmento Estornar da aba IFRS 15, com o aviso de ação irreversível, contrato, lote e referência](https://ajuda.sankhya.com.br/hc/article_attachments/45100523749143)

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Sub-abas Contratos e Parcelas

A sub-aba **Contratos** é a porta de entrada das ações sobre o contrato; **Parcelas** é de leitura, sem lançamento.

- **Contratos** — lista de contratos com os filtros **Período de inclusão**, **Obrigação de desempenho**, **Contrato**, **Parceiro** e **Empresa**. A barra de ações da grade traz **Configurar**, **Iniciar contabilização**, **Ver parcelas**, **Contabilização**, **Reajustes** e **Estornos**. Um duplo clique abre as parcelas do contrato. Para cada contrato aparecem situação comercial (Ativo, Cancelado ou Finalizado), competência e o título financeiro vinculado; com mais de um título, aparece a contagem ("N títulos"), e **Abrir na Movimentação Financeira** leva ao título.
- **Parcelas** — informe a empresa e a competência para carregar as parcelas. Cada linha é uma parcela, com o contrato e o parceiro ao lado; **Ver contrato** abre o detalhe.
- **Detalhe do contrato** — mostra valor total, saldo, dados do contrato, contas contábeis herdadas, progresso (reconhecido) e o cronograma completo (parcela, data, valor e status).

Os status das parcelas são **A contabilizar**, **Contabilizado**, **Estornado** e **Encerrado** (veja Status da parcela em [Tela Painel IFRS](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100049291415#conceitos)).

![Sub-aba Parcelas da aba IFRS 15, que pede empresa e competência para carregar as parcelas](https://ajuda.sankhya.com.br/hc/article_attachments/45100508000023)

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Mensagens, bloqueios e como resolver

A tabela reúne as mensagens mais comuns da aba IFRS 15, o que significam e o caminho para resolver.

| Mensagem | Significado | Como resolver |
| --- | --- | --- |
| Este contrato ainda não teve a etapa "Iniciar contabilização" | IFRS 15 sem a receita diferida registrada | Execute **Iniciar contabilização** (veja [Iniciar contabilização](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#iniciar)) |
| Não é possível editar a configuração de parcelas, pois já existem parcelas contabilizadas | Reconfigurar com parcela contabilizada é recusado | Use **Alterar valor** para mudar o valor do que falta |
| Não é possível editar uma parcela que já foi contabilizada | A renegociação só altera parcelas não contabilizadas | Altere o valor somente em parcelas **A contabilizar** |
| Informe as seis contas contábeis do reconhecimento | Reconhecimento incompleto | Preencha as seis contas |
| A soma dos percentuais das etapas precisa fechar em 100% | Reconhecimento por percentual de execução | Ajuste as etapas |
| Nada a alocar: o preço da transação continua o mesmo | Renegociação sem variação de preço | Informe um preço diferente |
| A norma trata este caso como contrato separado | Aumento de escopo a preço de venda isolado | Cadastre um novo contrato para o escopo adicional |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45100065544599-Tela-Painel-IFRS-IFRS-15-Receita-de-Contratos#sumario)

## Pontos de atenção

- O método **Consumo / unidade** não gera cronograma; o reconhecimento depende do consumo apurado por período, e a tela informa que o método está em construção.
- O aumento de escopo a preço de venda isolado é recusado; o escopo adicional deve ser cadastrado como novo contrato.
- A modificação mista não está disponível nesta versão.
- Cada contrato aceita uma única configuração, e contrato estornado não aceita novas operações.
