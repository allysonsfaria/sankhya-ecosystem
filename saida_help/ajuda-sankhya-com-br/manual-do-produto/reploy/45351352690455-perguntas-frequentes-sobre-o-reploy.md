---
id: "45351352690455"
titulo: "Perguntas frequentes sobre o Reploy"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy"
trilha: "Manual do Produto > Inteligência e Análise > Reploy"
atualizado_em: "2026-11-27T17:43:09Z"
---

# Perguntas frequentes sobre o Reploy

Este artigo reúne as perguntas mais comuns sobre o Reploy, separadas por tema. Para conhecer o Reploy, consulte o artigo [Conheça o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352640791); para o passo a passo, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607).

## Sobre o Reploy

**Qual a diferença entre o Reploy e o Deploy Agent?**

O Deploy Agent implanta ambientes novos a partir dos documentos fiscais que a empresa já emite. O Reploy atende quem já usa o Sankhya Om: analisa o ambiente existente e ajuda a revitalizá-lo, sem recriá-lo. Para saber mais, acesse [Conheça o Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/43952524117911).

**O Reploy recria ou migra o meu ambiente?**

Não. O Reploy corrige só os diagnósticos corretivos; os demais ajustes ficam com você, nas telas correspondentes do Sankhya Om.

**Qual a diferença entre diagnóstico corretivo e informativo?**

Os dois tipos principais de diagnóstico são:

- **Corretivo:** você corrige no próprio Reploy, pelo botão **Resolver este evento**.
- **Informativo:** mostra o problema e como resolver nas telas do Sankhya Om.

Hoje, a maioria dos diagnósticos é informativa. O passo a passo da correção está no artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Resolver um evento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#resolver-um-evento).

**Em quais áreas e processos o Reploy organiza os eventos?**

O Reploy organiza os mesmos eventos de duas formas, que você escolhe em **Organizar por**, no painel **Saúde do ambiente**:

- **Impacto por área:** visão técnica, para quem cuida da TI. As áreas são **Compliance**, **Integridade**, **Limpeza**, **Melhores práticas**, **Performance** e **Segurança**.
- **Impacto por processo:** visão de gestão, para quem responde por cada processo de negócio. Os processos são **Faturamento**, **Compras**, **Estocagem**, **Financeiro**, **Precificação** e **Configurações tributárias**. Um mesmo evento aparece em todos os processos que ele afeta.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy#top)

## Acesso e código de autorização

**Onde fica a tela do Reploy?**

No Sankhya Om, siga o caminho **Menu do sistema** › **Configurações** › **Rotinas** › **Reploy**. Você também pode buscar a tela **Reploy** pela barra de pesquisa. O passo a passo está no artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Como acessar**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#como-acessar).

**Preciso de um código para usar o Reploy?**

Depende do acesso do ambiente. Com acesso ilimitado, a análise começa sem código. Com acesso sob demanda, a análise precisa de um código de autorização válido, por período ou por quantidade de execuções; enquanto o código guardado for válido, a análise começa sem pedir o código de novo.

Para saber qual é o acesso do seu ambiente, passe o mouse sobre o indicador de acesso, ao lado de **Analisar meu ambiente**. Para adquirir o código, procure o seu canal Sankhya. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Código de autorização**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#c%C3%B3digo-de-autoriza%C3%A7%C3%A3o).

**Como sei até quando o meu código vale ou quantas execuções restam?**

Passe o mouse sobre o indicador de acesso, ao lado de **Analisar meu ambiente**. A mensagem mostra a situação do ambiente:

| Situação | Mensagem |
| --- | --- |
| Acesso ilimitado | "Acesso ilimitado liberado." |
| Válido por período | "Acesso válido até dd/mm/aaaa." |
| Válido por quantidade | "{n} execuções restantes." ou "1 execução restante." |
| Sem código válido | "É necessário um código de autorização para analisar." |
| Serviço indisponível | "Serviço de liberação indisponível no momento." |
| Verificação em andamento | "Verificando o acesso…" |

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy#top)

## Análise do ambiente

**A análise altera alguma coisa no ambiente?**

Não. A análise só lê o ambiente: durante a execução, a tela **Análise do ambiente** confirma "Nada foi alterado no seu ambiente."

O ambiente só muda quando você aplica uma correção ou, se o parâmetro REPLOYCORAUTO estiver ativo, nas correções automáticas ao fim da análise, que valem para dois diagnósticos corretivos. O parâmetro vem desativado. O passo a passo da correção está no artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Resolver um evento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#resolver-um-evento).

**Quanto tempo leva uma análise?**

Em geral, a análise leva poucos minutos.

**Posso sair da tela durante a análise?**

Sim. A análise continua em segundo plano até o fim. O botão **Cancelar**, na tela **Análise do ambiente**, só fecha a tela: ele não interrompe a análise. Para voltar a acompanhá-la, clique em **Análise do ambiente**, na trilha de navegação de **Saúde do ambiente**. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Acompanhar o andamento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#acompanhar-o-andamento).

**Duas pessoas podem analisar o ambiente ao mesmo tempo? É possível interromper uma análise?**

Não. O ambiente executa uma análise por vez, compartilhada entre as pessoas que usam o Reploy. Quando alguém já iniciou uma análise, clicar em **Analisar meu ambiente** leva ao acompanhamento da análise em andamento. Não existe opção para interromper uma análise iniciada.

**A análise terminou, mas o painel Saúde do ambiente mostra o resultado anterior. Por quê?**

Quando a análise termina sem você acompanhá-la na tela **Análise do ambiente**, o painel **Saúde do ambiente** pode continuar mostrando a análise anterior por até 5 minutos. Para ver o resultado na hora, acompanhe a análise até o fim e clique em **Ver o resultado da análise**.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy#top)

## Placar, níveis e eventos

**Como leio o placar de saúde?**

O cartão **SCORE DA SAÚDE**, no painel **Saúde do ambiente**, mostra o placar da última análise, de 0 a 100, e a faixa correspondente:

| Faixa | Placar |
| --- | --- |
| **Muito baixa** | 0 a 20 |
| **Baixa** | 21 a 40 |
| **Regular** | 41 a 60 |
| **Boa** | 61 a 89 |
| **Excelente** | 90 a 100 |

Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Placar de saúde**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#placar-de-sa%C3%BAde).

**Por que o placar caiu?**

O placar reflete o estado do ambiente no momento da análise. Ele cai quando surgem problemas novos no ambiente, como uma trigger nativa desativada, e quando você reverte uma correção.

**Corrigi os registros, mas o placar não mudou. Por quê?**

O placar só sobe quando todos os registros do diagnóstico são tratados. Com correção parcial, o diagnóstico continua aberto, e a janela de conclusão mostra quanto a correção vale quando os demais registros forem tratados, como em "Vale até +{pts} pts quando os demais forem tratados."

O botão **Reexecutar diagnóstico** só carrega o próximo lote: ele não recalcula o placar. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Resultado da correção**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#resultado-da-corre%C3%A7%C3%A3o).

**O que significam os níveis do evento?**

O nível indica a gravidade potencial do problema: **Nível crítico**, **Nível alto**, **Nível médio** ou **Nível baixo**. Ele vem de três fatores, impacto, alcance e tendência, cada um com grau **Alto**, **Médio** ou **Baixo**, e é fixo para cada diagnóstico.

Para priorizar, comece pelos eventos de **Nível crítico** e **Nível alto**. Para ver o grau e a explicação de cada fator, passe o mouse sobre a etiqueta de nível. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Nível do evento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#n%C3%ADvel-do-evento).

**Por que o evento não tem o botão Resolver este evento?**

Porque o diagnóstico é informativo, ou porque o diagnóstico corretivo já foi corrigido. No informativo, clique em **Ver diagnóstico** e siga os passos de **O que fazer**. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Página do diagnóstico**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#p%C3%A1gina-do-diagn%C3%B3stico).

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy#top)

## Correções, reversão e histórico

**Posso desfazer uma correção?**

Sim. Logo depois de aplicar, clique em **Desfazer** na janela de conclusão. Depois disso, acesse **Correções aplicadas** e clique em **Reverter**: o botão aparece só na correção mais recente de cada diagnóstico. Você pode reverter todos os registros ou só parte deles.

Correções automáticas antigas, sem ponto de restauração, não podem ser revertidas. O passo a passo está no artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Reverter uma correção**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#reverter-uma-corre%C3%A7%C3%A3o).

**O que acontece quando o diagnóstico tem mais de 100 registros?**

A análise carrega no máximo 100 registros por diagnóstico, e a tela de correção mostra a faixa "Mostrando {carregados} de {total} registros". Para tratar os demais, escolha uma opção:

- Aplique a correção no lote atual e clique em **Reexecutar diagnóstico** para carregar os próximos registros.
- Clique em **Corrigir tudo ({total})** e confirme em "Corrigir todos os registros?". O Reploy corrige todos os registros em lotes de 100, com ponto de restauração.

O passo a passo está no artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Lotes de 100 registros**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#lotes-de-100-registros).

**É possível desfazer Está tudo certo aqui ou Me lembre em 60 dias?**

Não. A tela não tem opção para desfazer nenhuma das duas, e elas não pedem confirmação:

- **Está tudo certo aqui** dispensa o diagnóstico: ele deixa de ser executado nas próximas análises.
- **Me lembre em 60 dias** adia o diagnóstico: ele volta a ser executado depois do prazo.

Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Dispensar ou adiar um diagnóstico**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#dispensar-ou-adiar-um-diagn%C3%B3stico).

**O gráfico do Histórico mostra os eventos de cada data?**

Não. O gráfico **Evolução do placar**, na tela **Histórico**, mostra o placar e o total de itens abertos por nível da última análise de cada dia. Para ver os eventos de uma data, clique em **Ver resultado**, na lista **Histórico de análises**. Para saber mais, consulte o artigo [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607), em [**Histórico**](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607#hist%C3%B3rico).

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352690455-Perguntas-frequentes-sobre-o-Reploy#top)

---

#### Saiba mais

- [Conheça o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351352640791): o que é o Reploy, como funcionam a análise, o placar de saúde e os eventos.
- [Como utilizar o Reploy](https://ajuda.sankhya.com.br/hc/pt-br/articles/45351314163607): como acessar a tela, analisar o ambiente, aplicar e reverter correções e acompanhar o histórico.
