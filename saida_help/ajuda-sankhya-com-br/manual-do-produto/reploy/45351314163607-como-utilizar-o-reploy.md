---
id: "45351314163607"
titulo: "Como utilizar o Reploy"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy"
trilha: "Manual do Produto > Inteligência e Análise > Reploy"
atualizado_em: "2026-11-27T17:43:05Z"
---

# Como utilizar o Reploy

O Reploy funciona em ciclo: você analisa o ambiente, confere o placar de saúde e os eventos encontrados, resolve os eventos começando pelos mais graves e analisa de novo para medir o resultado. Para saber mais sobre o funcionamento do Reploy, consulte o artigo [Conheça o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352640791).

## Antes de começar

Confira os requisitos para utilizar a funcionalidade:

- Acesso ao Sankhya Om
- Acesso do seu usuário à tela Reploy
- Código de autorização, apenas em ambientes que usam o Reploy sob demanda

| **ℹ️ Nota**  Para saber se o seu ambiente precisa de código, passe o mouse sobre o indicador de acesso, ao lado do botão **Analisar meu ambiente**. Para mais detalhes, acesse [Código de autorização](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#c%C3%B3digo-de-autoriza%C3%A7%C3%A3o). |
| --- |

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Como acessar

1. Acesse o **Sankhya Om**.
2. Siga o caminho **Menu do sistema** › **Configurações** › **Rotinas** › **Reploy**. Você também pode buscar a tela **Reploy** pela barra de pesquisa.
3. Clique em **Analisar meu ambiente** e acompanhe a execução em [Análise do ambiente](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#an%C3%A1lise-do-ambiente).
4. Confira o resultado em [Saúde do ambiente](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#sa%C3%BAde-do-ambiente): o placar, as correções automáticas e o mapa de eventos.
5. Abra os eventos em [Tudo que encontramos](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#tudo-que-encontramos) e comece pelos de maior nível.
6. Resolva cada evento: nos corretivos, clique em **Resolver este evento** para abrir a tela de correção, descrita em [Resolver um evento](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#resolver-um-evento); nos informativos, clique em **Ver diagnóstico** para ver o que ajustar.
7. Confira o que foi aplicado em [Correções aplicadas](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#corre%C3%A7%C3%B5es-aplicadas) e acompanhe a evolução do placar em [Histórico](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#hist%C3%B3rico).

Cada diagnóstico é uma verificação do ambiente; na tela, o resultado de cada diagnóstico aparece como um evento. Para voltar de qualquer tela, use a trilha de navegação abaixo do título.

| **ℹ️ Nota**  No primeiro acesso, enquanto o ambiente ainda não tem nenhuma análise, a tela mostra a apresentação "Vamos ver como está a saúde do seu ERP", três cartões sobre como o Reploy funciona e o botão **Analisar meu ambiente**. O painel **Saúde do ambiente** e as demais telas ficam disponíveis depois da primeira análise. |
| --- |

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Saúde do ambiente

O painel **Saúde do ambiente** é a tela inicial do Reploy depois da primeira análise. Ele resume a última análise: o placar, o que foi corrigido automaticamente e onde estão os eventos que pedem atenção.

### Cabeçalho e ações

- **Correções aplicadas** — abre [Correções aplicadas](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#corre%C3%A7%C3%B5es-aplicadas). O contador soma as correções manuais e automáticas.
- **Analisar meu ambiente** — inicia uma nova análise. Para saber mais, acesse [Iniciar uma análise](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#iniciar-uma-an%C3%A1lise).
- Indicador de acesso — ícone ao lado de **Analisar meu ambiente**; ao passar o mouse, mostra a situação da liberação do ambiente.
- **Sobre a versão** — ícone de ajuda no subtítulo; mostra a versão do Reploy, a data de compilação e, quando disponível, o botão **Notas da versão**.
- Tipo do ambiente — etiqueta "Ambiente de Produção", "Ambiente de Teste", "Ambiente de Treinamento" ou "Ambiente não identificado", seguida da idade da medição, como "medido há 3 dias".

![Cabeçalho do painel Saúde do ambiente, com os botões Correções aplicadas e Analisar meu ambiente, o ícone do indicador…](https://ajuda.sankhya.com.br/hc/article_attachments/45351477055767)
Figura 1: Cabeçalho do painel Saúde do ambiente, com as ações para conferir as correções aplicadas e iniciar uma análise.

### Placar de saúde

O cartão **SCORE DA SAÚDE** mostra o placar da última análise, de 0 a 100, a faixa correspondente e a data e hora da análise.

| Faixa | Placar |
| --- | --- |
| **Muito baixa** | 0 a 20 |
| **Baixa** | 21 a 40 |
| **Regular** | 41 a 60 |
| **Boa** | 61 a 89 |
| **Excelente** | 90 a 100 |

- Quando o placar sobe em relação à análise anterior, o cartão mostra o ganho em pontos seguido de "neste mês", como "+5 pts neste mês". O ganho é sempre contado a partir da análise anterior.
- **Ver histórico de saúde** — aparece quando há análises em pelo menos dois dias diferentes e abre o [Histórico](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#hist%C3%B3rico).

### Correções automáticas

O cartão **ENQUANTO EU ANALISAVA**, ao lado do cartão **SCORE DA SAÚDE**, lista as correções que o Reploy aplicou sozinho em todas as análises, com o nome do diagnóstico, a data e a área, e os pontos que elas somaram ao placar. Clique em **Ver o que eu fiz** para abrir [Correções aplicadas](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#corre%C3%A7%C3%B5es-aplicadas).

| **ℹ️ Nota**  O cartão só aparece quando há correções automáticas registradas, mesmo que o parâmetro REPLOYCORAUTO esteja desativado hoje. Novas correções automáticas dependem desse parâmetro, que vem desativado. |
| --- |

### Mapa de eventos

Abaixo do cartão **SCORE DA SAÚDE**, o mapa mostra cada evento como um quadrinho colorido pelo nível, **Crítico**, **Alto**, **Médio** ou **Baixo**, conforme a legenda. Os quadrinhos **Resolvido** marcam eventos que saíram da fila porque estão conformes ou foram corrigidos: **Resolvido** não é um nível. O cabeçalho do mapa mostra **Áreas** ou **Impacto por processo**, conforme a visão escolhida.

1. Em **Organizar por**, selecione **Impacto por área**, a visão técnica, para quem cuida da TI, ou **Impacto por processo**, a visão de gestão, para quem responde por cada processo. Por processo, um mesmo evento aparece em cada processo que ele afeta.
2. Leia cada linha: nome e descrição da área ou do processo, os quadrinhos dos eventos abertos, os quadrinhos **Resolvido** e a contagem de eventos. Na visão por área, o anel à direita mostra o placar da área.
3. Passe o mouse sobre um quadrinho para ver o nome do evento.
4. Para abrir os eventos, escolha uma opção:
   - Clique no nome da linha para abrir [Tudo que encontramos](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#tudo-que-encontramos) filtrado por aquela área ou processo.
   - Clique num quadrinho para abrir a mesma lista já posicionada no evento.
   - Clique em **Ver os {N} eventos**, no cabeçalho do mapa, para abrir todos os eventos da análise.

Quando nenhum evento pede atenção, a tela mostra "Tudo em ordem por aqui" acima do mapa.

![Mapa de eventos organizado por Impacto por área, com uma linha por área e um quadrinho por evento e, no cabeçalho, a…](https://ajuda.sankhya.com.br/hc/article_attachments/45351477164695)
Figura 2: Mapa de eventos na visão por área, voltada para quem cuida da TI.

![Mapa de eventos organizado por Impacto por processo, com uma linha por processo de negócio e um quadrinho por evento e,…](https://ajuda.sankhya.com.br/hc/article_attachments/45351456616855)
Figura 3: Mapa de eventos na visão por processo, voltada para quem responde por cada processo de negócio.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Análise do ambiente

A tela **Análise do ambiente** executa os diagnósticos e mostra o andamento em tempo real. Em geral, a análise leva poucos minutos; em bases com muitos dados, pode levar mais. Ela só lê o ambiente: o cartão de andamento confirma "Nada foi alterado no seu ambiente."

### Iniciar uma análise

1. Clique em **Analisar meu ambiente**, em **Saúde do ambiente**, ou em **Analisar agora**, no **Histórico**.
2. Aguarde a verificação de acesso: "Verificando a liberação do seu ambiente…".
3. Se a janela "Informe o código de autorização" abrir, preencha o **Código de autorização** e clique em **Executar análise**.
4. Acompanhe a execução na tela **Análise do ambiente**, que abre em seguida.

![Animação do início de uma análise: o clique em Analisar meu ambiente, a tela Análise do ambiente com o andamento da…](https://ajuda.sankhya.com.br/hc/article_attachments/45351468136343)
Figura 4: Início de uma análise, do botão Analisar meu ambiente até o Resultado da análise.

Se outra análise já estiver em andamento, você passa a acompanhá-la, em vez de iniciar uma nova.

#### Código de autorização

**O que faz**
Libera a execução da análise em ambientes que usam o Reploy sob demanda.

**Quando usar**
Use quando a janela "Informe o código de autorização" abrir ao iniciar uma análise.

**Como funciona**
Em ambientes com acesso ilimitado, ou que já têm um código válido guardado, a análise começa sem pedir código. Sem código válido, a janela pede o código. A validade do código é por período ou por quantidade de execuções. Se o código não for aceito, a janela exibe "Código de autorização inválido. Verifique e tente novamente."; se o serviço de liberação estiver fora do ar, exibe "Serviço de liberação indisponível. Tente novamente em instantes." e o botão **Tentar novamente**. Se a conexão com o serviço falhar, a janela exibe "Não foi possível falar com o serviço de liberação. Tente novamente em instantes." Enquanto a liberação não é confirmada, a análise não começa.

O indicador de acesso mostra a situação ao passar o mouse:

| Situação | Mensagem |
| --- | --- |
| Acesso ilimitado | "Acesso ilimitado liberado." |
| Válido por período | "Acesso válido até dd/mm/aaaa." |
| Válido por quantidade | "{n} execuções restantes." ou "1 execução restante." |
| Sem código válido | "É necessário um código de autorização para analisar." |
| Serviço indisponível | "Serviço de liberação indisponível no momento." |
| Verificação em andamento | "Verificando o acesso…" |

**Configurações relacionadas**

| Necessidade | Onde configurar |
| --- | --- |
| Adquirir um código de autorização | Canal Sankhya |

### Acompanhar o andamento

1. Acompanhe o cartão de andamento: a fase atual, como "Calculando nível de saúde" ou "Preparando recomendações", o percentual em **Acompanhamento da análise** e o tempo decorrido, em "Analisando há {tempo}".
2. Observe os cartões por subárea, que surgem conforme a análise encontra eventos. Ao fim de cada subárea, os selos mostram quantos diagnósticos estão críticos e quantos estão em atenção, como "{n} diagnósticos críticos em {área}" e "{n} diagnósticos em atenção em {área}".
3. Quando a análise termina, leia o resumo em **Resultado da análise**: o número de eventos que precisam da sua atenção, ou "Nada precisa da sua atenção agora".
4. Clique em **Ver o resultado da análise** para abrir [Saúde do ambiente](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#sa%C3%BAde-do-ambiente).

Se a análise falhar, a tela exibe "Não foi possível concluir a análise". O botão **Tentar novamente** recarrega a tela; para executar uma análise nova, clique em **Analisar meu ambiente**.

| **ℹ️ Nota**  **Cancelar** só fecha a tela: a análise continua em segundo plano até o fim. Para voltar a acompanhá-la, clique em **Análise do ambiente**, na trilha de navegação de **Saúde do ambiente**. |
| --- |

### O que a análise verifica

Os diagnósticos se organizam em seis áreas, cada uma com suas subáreas:

| Área | O que verifica | Subáreas |
| --- | --- | --- |
| **Compliance** | Conformidade técnica de acessos, Interface de Programação de Aplicações (API) e integrações | Volume de uso de API · Identidade das integrações · Autorização de API |
| **Integridade** | Consistência entre cadastros, movimentações e saldos | Notas e documentos · Cadastros e parâmetros · Financeiro e contábil · Estoque e custo · Regras de negócio |
| **Limpeza** | Cadastros e operações parados ou sem uso | Operações repetidas ou sem uso · Condições de pagamento · Produtos |
| **Melhores práticas** | Configurações e hábitos de uso recomendados pela Sankhya | Controle de transação · Chamadas para fora do ambiente · Recursos nativos alterados |
| **Performance** | Tempo de resposta de telas, painéis e rotinas | Banco de dados · Telas e campos calculados · Infraestrutura · Relatórios e painéis |
| **Segurança** | Acessos, permissões e exposição de dados sensíveis | Login e senhas · Permissões · Dados sensíveis |

Na visão por processo, os eventos se agrupam pelos processos de negócio que afetam: **Faturamento**, **Compras**, **Estocagem**, **Financeiro**, **Precificação** e **Configurações tributárias**.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Tudo que encontramos

A tela **Tudo que encontramos** lista todos os eventos da última análise ou, quando aberta pelo Histórico, da análise escolhida, agrupados por área (ou por processo), depois por subárea. O título acompanha o recorte aberto: **Tudo que encontramos**, **Impacto por processo** ou o nome da área, do processo ou da subárea.

### Filtrar os eventos

- **Todos · Corretivos · Informativos**: filtra pelo tipo de diagnóstico. Corretivos têm correção pelo Reploy; informativos só apontam o que ajustar. Os diagnósticos com IA aparecem só em **Todos**.
- **Filtro por nível:** clique num cartão para ver só os eventos daquele nível; clique de novo, ou em **Todos**, para voltar a ver todos.
- **Buscar diagnósticos**: procura no nome, no identificador e na mensagem do evento, sem diferenciar acentos nem maiúsculas.
- **Ver todas as áreas** / **Ver todos os processos**: sai do recorte atual. Com uma subárea aberta, **Voltar para {Área}** volta para a área inteira.

| Cartão | Prioridade sugerida |
| --- | --- |
| **Nível crítico** | "Resolver primeiro" |
| **Nível alto** | "Resolver nesta semana" |
| **Nível médio** | "Programar com o time" |
| **Nível baixo** | "Quando sobrar tempo" |

![Tela Tudo que encontramos, com o filtro por tipo Todos, Corretivos e Informativos, os cartões de nível com a prioridade…](https://ajuda.sankhya.com.br/hc/article_attachments/45351477505175)
Figura 5: Filtros da tela Tudo que encontramos, por tipo de diagnóstico, por nível e por busca.

### Grupos de eventos

1. Clique na faixa de uma área ou processo para expandir as subáreas; clique na subárea para ver os eventos.
2. Confira, no fim da lista, os grupos fixos:
   - **Corrigidos automaticamente** — eventos que o Reploy corrigiu sem intervenção.
   - **Eventos conforme** — diagnósticos que não encontraram problema.
   - **Não foi possível analisar** — diagnósticos que não conseguiram rodar neste ambiente.
3. Na visão por processo, os eventos que não afetam um processo específico ficam em **Sem processo mapeado**.

### Detalhe do evento

1. Clique no nome do evento para abrir o detalhe.
2. Leia **O QUE ENCONTRAMOS**: a mensagem do diagnóstico, às vezes com tabela.
3. Para entender o critério, clique em **Como medimos isso**.
4. Siga para a ação disponível:
   - **Resolver este evento** — aparece nos eventos corretivos e abre a tela de correção, descrita em [Resolver um evento](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#resolver-um-evento).
   - **Ver diagnóstico** — aparece quando o evento tem detalhamento e não tem correção pendente, como nos informativos e nos corretivos já corrigidos, e abre a [Página do diagnóstico](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#p%C3%A1gina-do-diagn%C3%B3stico).

A etiqueta **Corrigido**, ao lado do nome, indica que há uma correção aplicada e não revertida para aquele diagnóstico.

#### Nível do evento

**O que faz**
Indica a gravidade potencial do diagnóstico, para você decidir por onde começar.

**Quando usar**
Use para priorizar: comece pelos eventos de **Nível crítico** e **Nível alto**.

**Como funciona**
O nível vem de três fatores: impacto, alcance e tendência, cada um com grau **Alto**, **Médio** ou **Baixo**. Passe o mouse sobre a etiqueta de nível para abrir "Por que é nível {nível}", com o grau e a explicação de cada fator. O nível é o mesmo em qualquer ambiente; o que muda a cada análise é o status do evento: **Saudável**, **Atenção**, **Crítico**, **Erro** ou **Corrigido automaticamente**. Só eventos com status **Crítico** ou **Atenção** contam como pendência. Em análises antigas, sem classificação, a etiqueta não aparece e a tela informa que a classificação por nível aparece na próxima análise.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Página do diagnóstico

A página do diagnóstico detalha um evento: o que foi medido, o que foi encontrado e o que fazer. Para abri-la, clique em **Ver diagnóstico**, no detalhe do evento.

Os blocos variam conforme o diagnóstico:

- **Cabeçalho** — área, status, etiqueta de nível e os indicadores principais.
- **Como ler isso** — explica como interpretar os números.
- **Onde está** — a tabela de registros do diagnóstico. Rankings, parâmetros e gráficos aparecem em blocos com título próprio de cada diagnóstico; nos parâmetros, as colunas são **Parâmetro**, **Atual**, **Recomendado** e, quando houver, **Onde afeta**. Nos rankings, clique em **Ver todas as {N}** para expandir a lista além dos 5 maiores.
- **O que encontramos** — a mensagem do diagnóstico e, quando disponível, o link **Saiba mais sobre este diagnóstico**.
- **O que fazer** — os passos recomendados, com o responsável sugerido e o ganho esperado.
- **Como medimos isso** — o método e os parâmetros usados na medição.

| **ℹ️ Nota**  Quando um passo de **O que fazer** ou uma linha de parâmetro aponta para uma tela, clique nele para abrir a tela do Sankhya Om já filtrada nos registros do diagnóstico. |
| --- |

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Resolver um evento

Nos eventos corretivos, você escolhe os registros e aplica a correção na tela de correção. Para abri-la, clique em **Resolver este evento**, no detalhe do evento. A tela mostra o título do diagnóstico e a trilha de navegação até ele, com a área e a subárea. No topo, ficam o botão **Reexecutar diagnóstico**, a etiqueta de nível, a navegação entre os eventos, como "3 de 4", e o passo atual, como "Passo 1 de 1". Antes de alterar qualquer registro, o Reploy guarda um ponto de restauração, e por isso as correções aplicadas nessa tela podem ser revertidas.

### Corrigir os registros

Conforme o diagnóstico, a tela de correção mostra um plano **O QUE SUGERIMOS** ou uma grade de registros:

- **O QUE SUGERIMOS** — separa os registros em grupos. Nos grupos de ação, todos os registros vêm marcados; nos grupos de revisão, os registros são só para consulta e nunca são alterados. Registros com a indicação **Não vamos mexer** ficam fora da correção.
- Grade de registros — nenhum registro vem marcado: você marca o que quer corrigir.

1. Revise os registros. No plano **O QUE SUGERIMOS**, desmarque o que deve continuar como está; na grade, marque o que quer corrigir.
2. Para buscar um registro ou ver todos os registros carregados, clique em **Abrir lista completa** ou **Ver a lista completa**. Para saber mais, acesse [Lista completa](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#lista-completa).
3. Clique no botão de aplicar. O rótulo mostra a ação e a quantidade selecionada, como **Desativar os {N} selecionados**.
4. Confira o resultado na janela de conclusão. Para saber mais, acesse [Resultado da correção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#resultado-da-corre%C3%A7%C3%A3o).

![Animação da correção de registros: na tela de correção, o plano O QUE SUGERIMOS com os registros marcados, o clique em…](https://ajuda.sankhya.com.br/hc/article_attachments/45351456922775)
Figura 6: Correção de registros pelo plano O QUE SUGERIMOS, até a janela de conclusão.

Quando o diagnóstico já tem uma correção não revertida, a faixa "Este diagnóstico já foi corrigido" aparece com o botão **Reverter**, e o botão de aplicar fica indisponível até você reverter ou carregar um novo lote de registros. Quando não sobra nada a corrigir, a tela exibe "Nenhum registro pendente neste diagnóstico" com os botões **Ir para o próximo** e **Ver todos os diagnósticos**.

| **⚠️ Atenção**  O botão de aplicar não abre janela de confirmação: o Reploy aplica a correção assim que você clica. Revise as marcações antes. |
| --- |

### Lotes de 100 registros

A análise carrega no máximo 100 registros por diagnóstico. Quando há mais, a faixa "Mostrando {carregados} de {total} registros" aparece no topo da tela de correção. Para tratar os demais, escolha uma opção:

- Aplique a correção no lote atual e clique em **Reexecutar diagnóstico** para carregar os próximos registros.
- Clique em **Corrigir tudo ({total})**, que aparece quando o diagnóstico tem mais de 100 registros, e confirme em "Corrigir todos os registros?". O Reploy corrige todos os registros em lotes de 100, com ponto de restauração. Ao terminar, a tela de correção recarrega, sem a janela de conclusão.

### Dispensar ou adiar um diagnóstico

No plano **O QUE SUGERIMOS**, você também pode decidir não corrigir agora:

- **Está tudo certo aqui** — dispensa o diagnóstico: ele deixa de ser executado nas próximas análises.
- **Me lembre em 60 dias** — adia o diagnóstico: ele volta a ser executado depois do prazo.
- **Decidir depois** — não registra nada e leva ao próximo diagnóstico corrigível.

| **⚠️ Atenção**  **Está tudo certo aqui** e **Me lembre em 60 dias** não pedem confirmação, e o diagnóstico só sai das listas na próxima análise. A tela não tem opção para desfazer uma dispensa. |
| --- |

### Lista completa

A **Lista completa** mostra os registros carregados do diagnóstico, em páginas de 50 linhas, para você buscar, selecionar e exportar.

1. Preencha **Buscar por código ou descrição** para filtrar os registros. Mudar a busca limpa a seleção.
2. Marque os registros na grade, ou clique em **Selecionar tudo** para marcar todas as linhas filtradas. Para desmarcar, clique em **Limpar seleção**.
3. Para exportar, clique em **Baixar em planilha**. O arquivo lista-completa-{diagnóstico}.csv traz as linhas filtradas.
4. Clique em **Confirmar {N} selecionados** para aplicar a correção.

A coluna **Motivo**, quando presente, explica por que cada registro está na lista. O botão de confirmar fica indisponível enquanto o diagnóstico tiver qualquer correção não revertida. Para voltar à tela de correção, clique no nome do diagnóstico, na trilha de navegação.

### Resultado da correção

Depois de aplicar, a janela "Boa. O ambiente ficou mais leve." mostra o que a correção vale:

- Quando todos os registros do diagnóstico foram tratados, o placar antes e depois da correção e os pontos ganhos.
- Quando a correção foi parcial, "Vale até +{pts} pts quando os demais forem tratados."
- **PRÓXIMO DIAGNÓSTICO SUGERIDO** — clique no cartão para resolver o próximo diagnóstico.
- "Ainda restam {N} registros deste diagnóstico" — clique em **Reexecutar e corrigir os próximos** para carregar o próximo lote.

Para sair, clique em **Continuar**, que leva ao próximo diagnóstico, ou em **Voltar ao início**. Para reverter na hora toda a correção que acabou de aplicar, clique em **Desfazer**. A janela só fecha pelos botões.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Correções aplicadas

A tela **Correções aplicadas** registra tudo o que foi corrigido, manual ou automaticamente, agrupado por área, e dá acesso à reversão. Para abri-la, clique em **Correções aplicadas** ou em **Ver o que eu fiz**, em **Saúde do ambiente**.

### Conferir as correções

1. Em **Todas · Manuais · Automáticas**, selecione a origem das correções.
2. Leia o cartão de cada diagnóstico: a data da correção, os pontos que ela soma ao placar e, em **O QUE FOI FEITO**, cada correção com o resumo do que mudou, a quantidade de registros e a data.
3. Para desfazer uma correção, clique em **Reverter** na linha dela. O botão aparece só na correção mais recente de cada diagnóstico. Para saber mais, acesse [Reverter uma correção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#reverter-uma-corre%C3%A7%C3%A3o).

- A etiqueta **Aplicado automaticamente** indica uma correção feita ao fim da análise.
- "Revertidos depois" indica que parte dos registros da correção já foi revertida.
- Quando a correção é revertida por inteiro, o botão **Reverter** some e os pontos dela deixam de contar.

| **ℹ️ Nota**  Correções automáticas antigas, com a indicação "Resolvido durante a análise, sem você pedir", não têm ponto de restauração e não podem ser revertidas. |
| --- |

### Reverter uma correção

Use este fluxo para devolver registros ao valor anterior à correção.

1. Clique em **Reverter**: em **Correções aplicadas**, na faixa "Este diagnóstico já foi corrigido" da tela de correção ou na tabela do [Histórico](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#hist%C3%B3rico).
2. Na tela "O que você quer trazer de volta?", confira os registros. Todos vêm marcados, com a indicação "Vai voltar a como era antes" e a quantidade de campos alterados.
3. Desmarque os registros que devem continuar corrigidos. Eles passam a indicar "Continua como está agora".
4. Clique em **Reverter tudo** ou, na reversão parcial, em **Reverter {N} item**. Para sair sem alterar nada, clique em **Manter como está**.

![Animação da reversão parcial de uma correção: na tela O que você quer trazer de volta?, parte dos registros é…](https://ajuda.sankhya.com.br/hc/article_attachments/45351456970647)
Figura 7: Reversão parcial de uma correção, em que os registros desmarcados continuam corrigidos.

**Reverter tudo** devolve o diagnóstico para a lista de pendentes. Na reversão parcial, o que ficou desmarcado continua aplicado e o diagnóstico segue resolvido em parte. Registros já revertidos antes aparecem com a etiqueta **Já revertido** e não podem ser marcados.

| **⚠️ Atenção**  O Reploy reverte os registros assim que você clica no botão, sem janela de confirmação. |
| --- |

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Histórico

O **Histórico** mostra a evolução do placar e cada análise executada. Para abri-lo, clique em **Ver histórico de saúde**, no cartão **SCORE DA SAÚDE**.

### Evolução do placar

1. Leia os indicadores: **PLACAR ATUAL**, **NO PERÍODO** (variação nas análises exibidas), **MELHOR MARCA** e **ITENS IDENTIFICADOS** na análise mais recente.
2. Analise o gráfico **Evolução do placar**. Ele mostra a última análise de cada dia, em até 90 dias com análise: a linha mostra o placar sobre as faixas de saúde, as barras mostram os itens abertos por nível e as linhas tracejadas marcam os dias em que você aplicou correções.
3. Passe o mouse sobre um ponto para ver a data, o placar, a faixa e a quebra por nível.

![Tela Histórico, com os indicadores PLACAR ATUAL, NO PERÍODO, MELHOR MARCA e ITENS IDENTIFICADOS e, abaixo deles, o…](https://ajuda.sankhya.com.br/hc/article_attachments/45351484879639)
Figura 8: Indicadores e gráfico Evolução do placar, que mostram como o placar mudou ao longo das análises.

### Histórico de análises

- Cada linha mostra a última análise do dia, com **DATA DA ANÁLISE**, **ÍNDICE** e **VARIAÇÃO** em relação à análise anterior. Clique em **Ver resultado** para abrir **Tudo que encontramos** com os eventos daquela análise. Nesse caso, a tela mostra o placar da data e o botão de voltar para o Histórico.
- As linhas "OTIMIZAÇÃO · {diagnóstico}" marcam correções aplicadas; clique em **Reverter** para desfazer. As linhas "Revertido · {diagnóstico}" marcam correções já revertidas.
- Clique em **Analisar agora**, no topo, para executar uma nova análise.

![Lista Histórico de análises, com as colunas DATA DA ANÁLISE, ÍNDICE e VARIAÇÃO, o botão Ver resultado em cada análise e…](https://ajuda.sankhya.com.br/hc/article_attachments/45351485022359)
Figura 9: Lista Histórico de análises, para abrir o resultado de uma análise anterior ou reverter uma correção.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

## Pontos de atenção

### Uma análise por vez

O ambiente executa uma análise por vez, compartilhada entre as pessoas que usam o Reploy. Quando alguém já iniciou uma análise, clicar em **Analisar meu ambiente** leva ao acompanhamento da análise em andamento. Não existe opção para interromper uma análise iniciada.

### Placar depois das correções

O placar sobe na hora quando você corrige todos os registros de um diagnóstico. Com correção parcial, o diagnóstico continua aberto e o placar não muda até os demais registros serem tratados. **Reexecutar diagnóstico** só carrega o próximo lote: ele não recalcula o placar.

### Resultado da análise em Saúde do ambiente

Quando a análise termina sem você acompanhá-la na tela **Análise do ambiente**, o painel **Saúde do ambiente** pode continuar mostrando a análise anterior por até 5 minutos. Para ver o resultado na hora, acompanhe a análise até o fim e clique em **Ver o resultado da análise**.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607-Como-utilizar-o-Reploy#top)

---

#### Saiba mais

- [Perguntas frequentes sobre o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455): respostas curtas às dúvidas mais comuns, separadas por tema.
