---
id: "https://developer.sankhya.com.br/docs/generator-sankhya"
titulo: "Sankhya Generator"
url: "https://developer.sankhya.com.br/docs/generator-sankhya"
trilha: "Docs > Generator Sankhya"
---

# Sankhya Generator

O Sankhya Generator é um plug-in gerador de código que foi criado com o objetivo de facilitar e padronizar a criação de telas em HTML5, as principais funcionalidades implementadas até o momento são:

- Criação de uma nova tela com dynaform em HTML5, podendo selecionar os interceptors e as operações de CRUD que poderão ser realizadas nessa tela.
- Adicionar interceptors em telas já criadas (apenas telas criadas pelo Sankhya Generator).
- Adicionar abas estáticas no dyanform (apenas telas criadas pelo Sankhya Generator).
- Adicionar popup’s no dynaform (apenas telas criadas pelo Sankhya Generator).

## Instalação do Sankhya Generator

Pré requisitos:

- Node Js version 14.19.1
- [Yeoman](https://yeoman.io/)

Instale o generator-sankhya utilizando npm com os comandos abaixo:

```
npm install -g yo
npm install -g generator-sankhya
```

Em seguida, gere seu novo projeto: yo sankhya

Após esse procedimento é possível começar a utilizar o Sankhya Generator.

## Criando Uma Nova Tela

O usuário deve abrir o prompt de comando na pasta html5 do projeto:

Exemplo: \* MGE-ModelCore/build/html5

Após esse processo deve digitar o comando **yo sankhya**, um assistente para criação da tela deverá ser inicializado, após isso deve ser informado os dados e pressionar a tecla enter para prosseguir com as etapas seguintes.

Ao final de todas as etapas o resultado no prompt deverá ser algo semelhante a figura abaixo:

![Imagem 1: Ao final de todas as etapas o resultado no prompt deverá ser algo semelhante a figura abaixo:](https://files.readme.io/75ccf2e-1.png "1.png")

> ❗️
>
> ### Informação Importante
>
> Nesse passo caso seja informado o nome de uma aplicação já existente na pasta atual, o usuário será questionado se deseja sobrescrever os arquivos que estão diferentes, se confirmada a operação as alterações realizadas nos arquivos anteriores serão todas perdidas.

Dando continuidade ao processo será criado uma pasta com o nome da aplicação informada com a seguinte estrutura:

![Imagem 2: Dando continuidade ao processo será criado uma pasta com o nome da aplicação informada com a seguinte estrutura:](https://files.readme.io/f6010dd-2.png "2.png")

## Editando uma tela criada pelo Sankhya Generator:

Só é possível editar uma tela com o Sankhya Generator se essa foi gerada pelo próprio plugin, para isso basta abrir o prompt na pasta raiz da tela, utilizando o exemplo da tela criada no passo anterior a pasta em questão é MGE-ModelCore/build/html5/HelloGenerator, ao digitar o comando **yo sankhya** já se identifica que ali existe uma tela e são listadas as opções de edição, conforme imagem abaixo:

![Imagem 3: Só é possível editar uma tela com o Sankhya Generator se essa foi gerada pelo próprio plugin, para isso basta abrir o…](https://files.readme.io/38270d1-3.png "3.png")

Neste exemplo utilizaremos a adição de uma nova aba. Após responder toas as perguntas realizadas pelo plug-in será criada uma pasta com a nova aba conforme imagem a seguir:

![Imagem 4: Neste exemplo utilizaremos a adição de uma nova aba. Após responder toas as perguntas realizadas pelo plug-in será…](https://files.readme.io/0cc9b93-4.png "4.png")

Observe que no customTabsLoader do controller principal da tela foi adicionado a nova aba para ser carregada no dynaform e o import do controller da aba também já foi adicionado no .body da tela.

![Imagem 5: Observe que no customTabsLoader do controller principal da tela foi adicionado a nova aba para ser carregada no…](https://files.readme.io/2d01b44-5.png "5.png")

## Fontes Sankhya Generator

Confira no link abaixo o fonte de uma tela exemplo e da tela [Showcase de componentes](https://developer.sankhya.com.br/docs/sankhya-js)

[Fontes Exemplos de tela Sankhya Generator](https://github.com/sankhya-developer/sankhya-exemplos-funcionais/tree/main/HTML5/Sankhya%20Generator)

## Como Tirar dúvidas

Para tirar dúvidas e compartilhar informações, use a sala [HTML5](https://comunidade.sankhya.com.br/c/html5/34) da comunidade Sankhya Developer.

Sankhya Generator Desenvolvido por: Leonardo Gomes Jorge Arbues

Updated about 1 year ago

---

Did this page help you?
