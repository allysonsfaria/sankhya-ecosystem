---
id: "360044606274"
titulo: "Autorização de Pagamentos"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos"
trilha: "Manual do Produto > Financeiro e Patrimônio > Financeiro geral"
atualizado_em: "2026-10-29T17:33:07Z"
rotulos: ["AJUDA DO SKW", "manual", "Configuração", "Parceiro", "Financeiro", "Pagamento", "Autorização de Pagamentos", "Liberação de limites", "Solicitação de liberação", "br.com.sankhya.fin.cad.autorizacaopagamentos", "Autorização de Pagamentos manual", "Configurar filtros e parâmetros", "Gerenciar autorizações de pagamentos", "Autorizar ou reprovar pagamentos", "Autorização de Pagamento"]
---

# Autorização de Pagamentos

|  |
| --- |
| `Módulo 36x36 FINAL.png Módulo: Financeiro > Avançado` |

---

Por meio dessa tela, você como gerente poderá analisar todos os títulos do financeiro para autorizar o pagamento destes. Entende-se que essa é uma rotina de ordem de pagamento e não simplesmente de liberação de limites, uma vez que são apresentados aqui todos os títulos de despesa, inclusive os que não necessitam de liberação, para que seja determinado o pagamento de acordo com as regras de negócio da empresa.

Eventualmente essa tela poderá ser utilizada para liberar limites de títulos de despesa, sem que seja necessário acessar a tela de Liberação de Limites. Essas duas telas funcionam em integração e sempre que um título for liberado em uma delas, será automaticamente liberado na outra.

Na grade superior serão apresentadas as solicitações de liberações de pagamentos, de acordo com os filtros configurados. Já na grade inferior, você poderá incluir as contas para apresentação dos saldos e movimentações. As contas informadas ficarão salvas por usuário liberador.

Abaixo poderemos acessar as configurações acerca dessa tela.

|  |  |  |
| --- | --- | --- |
| [Configurações](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#configura%C3%A7%C3%B5es) |  | [Filtros](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#filtros) |
| [Botões no topo da tela](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#bot%C3%B5esnotopodatela) |  | [Botão Outras Opções...](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#bot%C3%A3ooutrasop%C3%A7%C3%B5es...) |

![Imagem 1: Botão Outras Opções...](https://ajuda.sankhya.com.br/hc/article_attachments/6060525966743)

---

## Configurações

Para utilização dessa funcionalidade, é necessário que você realize as configurações abaixo:

- O parâmetro **"Usa liberação de limites por alçada? - USALIBLIM"** deve estar habilitado;
- Cadastrar o evento [24 - Autorização de Pagamento](https://ajuda.sankhya.com.br/hc/pt-br/articles/360049307294-Tipos-de-Libera%C3%A7%C3%A3o-de-Limites#24autorizaodepagamento) nos limites para liberação por alçada ([Cadastro de Usuários](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044597874), botão **"Outras Opções..."**, opção **"Limites para Liberação"**), para que o mesmo seja empregado na liberação de pagamentos no momento da baixa do título.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#top)

## Filtros

No quadrante **"Filtros"**, você encontra os campos que ajudam a localizar os títulos. Para começar, informe o usuário que fará a liberação dos pagamentos e a senha dele.

![Imagem 2: No quadrante "Filtros" , você encontra os campos que ajudam a localizar os títulos. Para começar, informe o usuário que…](https://ajuda.sankhya.com.br/hc/article_attachments/6060880240279)

No campo **"Status"**, você pode filtrar os títulos pelo status atual, com as seguintes opções:

- Autorizados
- Não autorizados
- Pendentes
- Sem solicitação

Você pode filtrar os títulos pelo **"Período de solicitação de liberação"**, informando entre quais datas a solicitação foi feita.

**Importante:** Para que este filtro funcione, é necessário um período fechado que seja igual ou maior que o mês desejado. **Não recomendamos** usar este filtro com o Status **"Sem solicitação"** marcado, e ele ficará **indisponível** para edição se somente esse status for selecionado.

Você também pode filtrar os títulos pelo **"Período de vencimento"**.

**Importante:** Este campo só é habilitado quando o Status **"Sem solicitação"** é escolhido. Se você selecionar qualquer outro status (**"Autorizados"**, **"Não autorizados"** ou **"Pendentes"**), este campo ficará **indisponível**.

Para refinar a busca, você pode filtrar os títulos pelo **"Nro Único"** do financeiro. Além disso, é possível encontrar títulos relacionados a um **"Parceiro"** específico.

Por fim, a seção **"Filtro de solicitantes"** permite que você filtre os solicitantes responsáveis pelas liberações.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#top)

## Botões no topo da tela

Os botões ![Imagem 3: Os botões realizam a remoção dos itens Selecionados e Não selecionados na tela, respectivamente. Vejamos o…](https://ajuda.sankhya.com.br/hc/article_attachments/16106547366935)![Imagem 4: Os botões realizam a remoção dos itens Selecionados e Não selecionados na tela, respectivamente. Vejamos o…](https://ajuda.sankhya.com.br/hc/article_attachments/16106547363735) realizam a remoção dos itens Selecionados e Não selecionados na tela, respectivamente. Vejamos o comportamento dos demais botões:

O botão ![Imagem 5: O botão "Mostra os detalhes do item selecionado" ficará habilitado quando o título selecionado na grade for uma nota.…](https://ajuda.sankhya.com.br/hc/article_attachments/16106684573463) **"Mostra os detalhes do item selecionado"** ficará habilitado quando o título selecionado na grade for uma nota. Ao clicar neste botão, tem-se a exibição de um pop-up com os detalhes da mesma.

Esse recurso possibilitará o acesso às informações da nota, facilitando assim uma análise para a tomada decisão de pagamento.

Através do botão ![Imagem 6: Através do botão "Autoriza todos os itens presentes na grade" , pode-se aprovar a liberação de todos os registros…](https://ajuda.sankhya.com.br/hc/article_attachments/16106611227415) **"Autoriza todos os itens presentes na grade"**, pode-se aprovar a liberação de todos os registros contidos da grade.

O valor atual e o total solicitado para liberação, será o valor líquido do título e não o valor do desdobramento.

**Observação:** quando o parâmetro **"Exige Autoriz.Pagto p/remessa de Despesa? - EXIGAUTREMDESP"** estiver desligado, ao selecionar no campo **"Tipo"** das configurações da [Geração Arquivo de Remessa](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606914-Gera%C3%A7%C3%A3o-Arquivo-de-Remessa-Configura%C3%A7%C3%B5es#filtros), a opção **"Despesas"**, **"Receitas"** ou **"Ambos"**, o sistema deverá gerar o arquivo remessa normalmente, independente do status da autorização. Já quando estiver ligado, teremos os seguintes comportamentos:

- Ao selecionar o Tipo Despesas, o sistema deverá filtrar na tela de Geração Arquivo de Remessa somente os títulos de Despesa com o campo Autorizado igual a Sim, para gerar a remessa.
- Ao filtrar o Tipo Receitas, serão exibidas todas as receitas para a geração da remessa, independente se estão autorizadas ou não.
- E por fim, se o filtro for feito para Ambos, será apresentada a mensagem abaixo:

**"Com o parâmetro "Exige Autoriz.Pagto p/remessa de Despesa?" ligado, não é possível gerar a remessa de receitas junto com despesas".**

**Nota:** esse comportamento referente ao parâmetro EXIGAUTREMDESP só está disponível para o layout HTML5.

**Observação:** caso queira autorizar determinados pagamentos em conjunto que constam nesta tela, deve-se remover os outros pagamentos indesejados por meio dos botões **"Remover os itens selecionados na grade"** ou **"Remove os itens que não estão selecionados na grade"**. Em seguida, deve-se acionar o botão **"Autoriza todos os itens presentes nesta grade"** e incluir o valor limite que deverá ser liberado para o pagamento.

O botão ![Imagem 7: O botão "Reprova todos os itens presentes na grade" irá recusar a liberação de todos os registros contidos da grade.](https://ajuda.sankhya.com.br/hc/article_attachments/16106665255191) **"Reprova todos os itens presentes na grade"** irá recusar a liberação de todos os registros contidos da grade.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#top)

## Botão Outras Opções...

O botão ![Imagem 8: O botão **"Outras Opções..."**está localizado na parte superior direita da tela e possui as seguintes opções:](https://ajuda.sankhya.com.br/hc/article_attachments/16090751013655)\*\*"Outras Opções..."\*\*está localizado na parte superior direita da tela e possui as seguintes opções:

- **Alterar Conta Bancária...**

Por meio dessa opção, é possível alterar a conta bancário dos títulos selecionados.

- **Exibir Rateio**

Ao acionar essa opção, será exibido o pop-up **"Rateio de Receitas e Despesas"** que permite a visualização do rateio.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044606274-Autoriza%C3%A7%C3%A3o-de-Pagamentos#top)
