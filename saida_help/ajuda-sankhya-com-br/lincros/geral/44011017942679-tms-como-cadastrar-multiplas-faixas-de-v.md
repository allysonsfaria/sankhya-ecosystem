---
id: "44011017942679"
titulo: "[TMS] - Como cadastrar múltiplas faixas de valores para o componente TDA na tabela de fretes"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44011017942679--TMS-Como-cadastrar-m%C3%BAltiplas-faixas-de-valores-para-o-componente-TDA-na-tabela-de-fretes"
trilha: "Lincros > Geral"
atualizado_em: "2026-11-11T15:43:47Z"
rotulos: ["sync_hc", "lincros", "sync_hash_219f1257daff", "lincros_14431915"]
---

# [TMS] - Como cadastrar múltiplas faixas de valores para o componente TDA na tabela de fretes

**Menu**: Cadastros Gerais > Transportadoras > Negociações > Tabelas de Frete

**Objetivo**: Esclarecer como configurar múltiplas faixas de valores para o componente TDA (Taxa de Dificuldade de Acesso) na tabela de fretes do TMS Lincros.

## Considerações:

- Possuir a tabela de fretes cadastrada no TMS com data de vigência informada;
- O componente TDA deve estar cadastrado em: Cadastros Gerais > Configurações da Empresa > Componentes de Frete;

## Como funciona o componente TDA na tabela de fretes?

O componente TDA é cadastrado **uma única vez** por tabela de fretes. Não é necessário — e nem correto — duplicar o componente para ter valores diferentes por faixa.

As múltiplas faixas de valor (por exemplo, 4 faixas diferentes de TDA para uma transportadora) são configuradas diretamente nas **linhas/faixas da própria tabela de fretes**, dentro desse mesmo componente. Cada faixa pode ter um valor distinto conforme os critérios definidos (peso, valor da NF, distância, etc.).

## Passo a passo para configurar as faixas do TDA:

1. Acesse o menu: **Cadastros Gerais > Transportadoras > Negociações > Tabelas de Frete**;
2. Localize e abra a tabela de fretes da transportadora desejada;
3. Acesse a aba **'Componentes por Rota'**;
4. Selecione a rota desejada;
5. Selecione o tipo de faixa de cálculo que será utilizado (ex: Peso Nominal, Valor da Mercadoria, Distância, etc.);
6. Verifique se o componente **TDA** já está adicionado na faixa. Caso não esteja, clique em **'Adicionar Componente'**, localize o TDA na coluna 'Disponíveis' e mova-o para 'Existentes';
7. Com o TDA adicionado, preencha o valor correspondente para **cada linha/faixa** de cálculo (ex: faixa de 0 a 100kg = R$ 10,00; de 101 a 300kg = R$ 15,00; e assim por diante);
8. Após preencher todos os valores das faixas, clique em **'Salvar'**.

## Ponto de atenção:

Caso o componente TDA não apareça como disponível para seleção, verifique se ele está habilitado para utilização em rotas. Acesse: **Cadastros Gerais > Configurações da Empresa > Componentes de Frete**, localize o TDA e confirme que a opção **'Utilizar em Rotas'** está marcada, bem como os tipos de faixa correspondentes.

"Em atenção ao cumprimento de nossas políticas de segurança da informação e privacidade, alguns dados serão ocultados e protegidos."
