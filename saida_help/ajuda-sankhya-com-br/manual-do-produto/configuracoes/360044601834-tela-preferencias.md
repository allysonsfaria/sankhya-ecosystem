---
id: "360044601834"
titulo: "Tela Preferências"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360044601834-Tela-Prefer%C3%AAncias"
trilha: "Manual do Produto > Configurações e Cadastros > Configurações"
atualizado_em: "2026-10-23T10:04:54Z"
rotulos: ["manual", "Configuração", "Parceiro", "Parâmetros", "Preferências", "br.com.sankhya.core.cfg.preferencias", "Preferências manual", "Configuração de Parâmetros de Sistema", "Sistema"]
---

# Tela Preferências

Módulo: Configurações › Avançado

## O que é e para que serve

Na tela **Preferências**, você configura os parâmetros do Sankhya Om conforme as necessidades dos processos da sua empresa. Os parâmetros já vêm pré-estabelecidos: alguns você só liga ou desliga, e outros você pode personalizar.

![Tela Preferências com a árvore de parâmetros à esquerda e as informações do parâmetro selecionado à direita](https://ajuda.sankhya.com.br/hc/article_attachments/10486745599511)

## Pesquisa de parâmetros

No painel esquerdo, o campo de pesquisa consulta os parâmetros cadastrados, que aparecem em árvore hierárquica. Digite a chave ou um trecho da descrição do parâmetro e tecle **Enter**, ou clique em **Pesquisa** (ícone ![Ícone Pesquisa](https://ajuda.sankhya.com.br/hc/article_attachments/9485757571735)).

![Campo de pesquisa de parâmetros no painel esquerdo da tela Preferências](https://ajuda.sankhya.com.br/hc/article_attachments/10486628793879)

Além da pesquisa pela chave ou pela descrição, a tela **Preferências** tem duas formas de pesquisa: por partes, com `%`, e com `@`.

### Pesquisa por partes com %

Use o `%` quando você não tem a chave nem a descrição completa do parâmetro. Por exemplo: para encontrar o parâmetro `GRUPOSERVSOFT` ("Grupo de Serviços para Lançamento de OS p/ Pedido"), pesquise `GRU%SER`. O Sankhya Om exibe todos os parâmetros que começam com o termo "GRUPO" e que têm o termo "SER" em qualquer parte do restante do texto.

![Resultado da pesquisa GRU%SER na árvore de parâmetros](https://ajuda.sankhya.com.br/hc/article_attachments/10486927069335)

### Pesquisa com @

O `@` tem três usos:

- `modulo@chave` — pesquisa a chave do parâmetro no módulo informado.
- `modulo@` — pesquisa os parâmetros do módulo informado.
- `@chave` — pesquisa a chave do parâmetro.

Exemplo de pesquisa com `modulo@chave`:

![Resultado de uma pesquisa no formato modulo@chave na árvore de parâmetros](https://ajuda.sankhya.com.br/hc/article_attachments/10487607616663)

### Expandir e retrair a árvore

No painel esquerdo, além do campo **Pesquisa**, há duas opções para visualizar a árvore hierárquica:

- ![Ícone Expandir Todos](https://ajuda.sankhya.com.br/hc/article_attachments/11170181945751) **Expandir Todos** — expande toda a hierarquia de uma vez.
- ![Ícone Retrair Todos](https://ajuda.sankhya.com.br/hc/article_attachments/11170181945239) **Retrair Todos** — oculta todas as hierarquias expandidas de uma vez.

## Painel do parâmetro

No painel direito ficam as informações do parâmetro selecionado na árvore hierárquica. Nesse painel, você altera alguns campos do parâmetro, liga ou desliga o parâmetro, exclui parâmetros e cria novos.

### Excluir um parâmetro

1. Selecione o parâmetro na árvore hierárquica do painel esquerdo.
2. Clique em **Remover** (ícone ![Ícone Remover](https://ajuda.sankhya.com.br/hc/article_attachments/16702182385047)).

### Criar um parâmetro

1. No painel direito, clique em **Novo** (ícone ![Ícone Novo](https://ajuda.sankhya.com.br/hc/article_attachments/16702178187287)).
2. Preencha os campos do parâmetro. Os campos **Chave** e **Descrição** são obrigatórios.
3. Informe o **Módulo do Sistema** e o **Menu** de que o novo parâmetro fará parte.
4. Se quiser organizar a árvore hierárquica, crie uma **Aba**.
5. Selecione o **Tipo** do parâmetro. Cada tipo tem valores diferentes.
6. Clique em ![Ícone Salvar](https://ajuda.sankhya.com.br/hc/article_attachments/16702178191895) **Salvar**.

#### Exemplo: mensagem do Cupom Fiscal

Na hierarquia **Comercial › Diversas › ECF** fica o parâmetro "Mensagem Padrão para o Cupom Fiscal", do **Tipo** texto e do **Módulo do Sistema** Comercial. No campo **Texto**, você configura a mensagem impressa no Cupom Fiscal, como `Obrigado! Volte Sempre!`.

![Parâmetro Mensagem Padrão para o Cupom Fiscal com a mensagem preenchida no campo Texto](https://ajuda.sankhya.com.br/hc/article_attachments/11170031244695)

## Observações sobre parâmetros

### Parâmetros de controle de custos

Ao alterar os parâmetros `CUSTOPOREMP` ("Custo por empresa ?"), `CUSTOPORLOC` ("Controla Custos por Local ?") ou `CUSTOPORCONT` ("Controla Custos por Controle ?"), o Sankhya Om exibe a mensagem:

"Esta alteração impacta em rotinas/informações críticas do sistema, tais como: Inventário, Kardex, Fechamento contábil, Margem de contribuição, Análise de giro, entre outras. Tem certeza que deseja continuar?"

A mensagem avisa que a alteração desses parâmetros impacta outras rotinas do Sankhya Om.

### Parâmetros no formato APRES.[Nome da Tabela]

Os parâmetros no formato `APRES.[Nome da Tabela]` incluem um campo da tabela escolhida na tela correspondente. Por exemplo: ao criar o parâmetro `APRES.TGFPAR` e informar `RAZAOSOCIAL` no campo **Texto**, o campo **Razão Social** passa a aparecer na grade do **Cadastro de Parceiros**.

**⚠️ Atenção**

Depois de criar o parâmetro, reinicie o servidor para que as novas inclusões sejam incorporadas ao Sankhya Om.

### Histórico de alterações de parâmetros

Quando você altera o valor de um parâmetro, a tabela `TSIPARLGT` guarda o valor antigo, o novo valor, a data e a hora da alteração e o usuário logado.

### Parâmetro HABPLAVERNET

O parâmetro `HABPLAVERNET` ("Utiliza Planilha de Calculo de Precos e Custos") controla a exibição das telas de preço e custo da Vernet: **Cálculo de Preços e Custos**, **Configurações Cálculo de Preços e Custos** e **Importação de Tabela de Preços**. Ele fica no módulo Comercial, aba **Diversas**, é do tipo lógico e vem desligado.

Com o parâmetro desligado, essas telas não aparecem no menu nem na busca, mesmo que o usuário, inclusive o SUP, tenha acesso em **Controle de Acessos**. Para exibir as telas:

1. Ligue o parâmetro `HABPLAVERNET`.
2. Feche e reabra o Sankhya Om.
3. Se as telas ainda não aparecerem, limpe o cache de parâmetros e saia e entre de novo no Sankhya Om.

### Parâmetro ATIVAMULTIABAS

Ao ligar o parâmetro `ATIVAMULTIABAS` ("Habilitar múltiplas abas no navegador?"), o Sankhya Om passa a abrir as telas em abas independentes do navegador. Com o parâmetro ligado:

- **Navegação entre layouts:** você não consegue alternar entre os layouts (por exemplo, de Design System para HTML5) pelos botões de convite ou de troca de interface dentro da tela.
- **Layout de abertura:** a tela abre sempre no último layout acessado, Design System ou HTML5.

**💡 Dica**

O parâmetro `ATIVAMULTIABAS` não foi projetado para a navegação entre layouts ao mesmo tempo. Se você precisa alternar com frequência entre as interfaces (por exemplo, voltar à interface anterior na **Movimentação Financeira**), mantenha o parâmetro **desligado**.

Para voltar ao layout anterior com o parâmetro ligado, numa tela que usa o BFF (Backend for Frontend), como a **Movimentação Financeira**:

1. Desligue o parâmetro `ATIVAMULTIABAS`.
2. Troque o layout na tela desejada.
3. Se necessário, ligue o parâmetro de novo.

[[Voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044601834-Tela-Prefer%C3%AAncias#top)
