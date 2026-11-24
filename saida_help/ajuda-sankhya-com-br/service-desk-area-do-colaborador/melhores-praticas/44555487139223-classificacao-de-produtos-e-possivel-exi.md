---
id: "44555487139223"
titulo: "Classificação de produtos: é possível exibir apenas o último nível?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44555487139223-Classifica%C3%A7%C3%A3o-de-produtos-%C3%A9-poss%C3%ADvel-exibir-apenas-o-%C3%BAltimo-n%C3%ADvel"
trilha: "Service Desk | área do colaborador  > Melhores práticas"
atualizado_em: "2026-10-28T13:12:48Z"
rotulos: ["Artigo criado KCS", "CVE - KCS", "KCS OUT_26"]
---

# Classificação de produtos: é possível exibir apenas o último nível?

É possível exibir somente as classificações do último nível (sem Filhos) ao classificar produtos?

A estrutura de classificadores **não trabalha com os conceitos de nível analítico e sintético**. Por isso, o sistema não oferece um campo nem uma opção nativa para listar apenas as classificações do último nível. Qualquer classificação da estrutura pode ser vinculada a um produto, inclusive uma que tenha outras classificações abaixo dela (itens Filhos).

Para limitar a seleção, é possível criar um **filtro personalizado**, como explicado abaixo.

### Como a estrutura de classificadores funciona

Um produto pode ser ligado a uma classificação principal, intermediária ou do último nível.

Na tela **"Classificadores de Produtos"** (Configurações » Cadastros » Produtos » Classificadores de Produtos), você cadastra as classificações e monta a estrutura com itens Pai e Filhos. Na aba **"Classificação por Produto"** da tela **"Produtos"** (Configurações » Cadastros » Produtos » Produtos), o campo **"Classificação"** lista **todas** as classificações cadastradas. Assim, o sistema **permite vincular o produto a qualquer uma delas**, inclusive a uma classificação que tenha Filhos. Esse é o comportamento esperado.

### Comportamento na Consulta de Produtos

Ao selecionar uma classificação no **"Painel Classificadores"** da tela **"Consulta de Produtos"** (INSERIR CAMINHO DA TELA), o sistema apresenta:

- os produtos vinculados **diretamente** à classificação selecionada;
- os produtos vinculados a **todas as classificações abaixo dela** (Filhos, Netos e assim por diante).

Considere a estrutura **Bebidas**, com os Filhos **Refrigerantes** e **Sucos**. O produto "Kit Festa" está vinculado a Bebidas, o "Refrigerante Cola 2L" a Refrigerantes e o "Suco de Uva 1L" a Sucos.

- Ao selecionar **Bebidas**, o sistema apresenta os três produtos.
- Ao selecionar **Refrigerantes**, o sistema apresenta apenas o "Refrigerante Cola 2L".

### Filtro personalizado na ligação

É possível restringir as classificações exibidas no campo **"Classificação"** criando um **filtro personalizado** na ligação entre as tabelas **"TGFCLP"** (Classificação por Produto) e **"TGFCLA"** (Classificação do Produto), no **"Dicionário de Dados"** (INSERIR CAMINHO DA TELA). Por ser uma personalização, recomendamos que seja feita por quem conhece a estrutura das tabelas do sistema, como o TI da empresa ou o consultor de implantação.

O filtro vale apenas para novas seleções. Produtos já vinculados a classificações com Filhos **mantêm o vínculo**; ajuste-os manualmente, se necessário.
