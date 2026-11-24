---
id: "https://developer.sankhya.com.br/docs/instalacao-e-configuracao-ireport"
titulo: "Instalação e Configuração iReport"
url: "https://developer.sankhya.com.br/docs/instalacao-e-configuracao-ireport"
trilha: "Docs > Instalacao E Configuracao Ireport"
---

# Instalação e Configuração iReport

## Download do iReport

A Sankhya disponibiliza o iReport Portable na versão 4.0.1 (única funcional com o Sankhya) na Central de Downloads, confira no botão abaixo:

![Imagem 1: A Sankhya disponibiliza o iReport Portable na versão 4.0.1 (única funcional com o Sankhya) na Central de Downloads,…](https://files.readme.io/68d365b-central_dowloads.jpg "central dowloads.jpg")

[Download do iReport](http://downloads.sankhya.com.br/downloads?app=i-Report&c=1)

Após baixar a ferramenta iReport, descompacte-a em: C:/ ou um diretório de sua preferência. Após descompactar o caminho ficará assim: “**C:\iReport-4.0.1”**;

Acesse a pasta que foi descompacta o iReport “C:\iReport-4.0.1” e crie um atalho do arquivo “ireport.exe” na área de trabalho ou fixe em sua barra de tarefa, conforme preferir;

## Configurando o JRE7

Caso você não tenha o Java JRE7 instalado em sua máquina, será necessário instalar para que o iReport funcione e/ou abra sem erro. Para isso baixe o JRE7 no link abaixo e instale em seu computador:

[Download JRE7](https://drive.google.com/file/d/1sWC0XuWw912x0Bt56GiZ9JYt8wfnJHUj/view?usp=sharing)

Após instalar o JRE 7 abra o arquivo **“ireport.conf”,** localizado no diretório: **“C:\iReport-4.0.1\etc”** com NotePad ou NotePad++ e edite o caminho da “jdkhome” para o local onde está instalado o JRE 7, Observe exemplo abaixo:

![Imagem 2: Após instalar o JRE 7 abra o arquivo “ireport.conf”, localizado no diretório: “C:\iReport-4.0.1\etc” com NotePad ou…](https://files.readme.io/5dc2169-img1.jpg "img1.jpg")

Altere toda a linha 11 para o caminho da instalação do seu JDK e apague o **#** do início:
**jdkhome="C:/Program Files/Java/jdk1.7.0\_65"**

![Imagem 3: Altere toda a linha 11 para o caminho da instalação do seu JDK e apague o # do início: jdkhome="C:/Program…](https://files.readme.io/d0c0c3b-image33.png "image33.png")
> ❗️
>
> ### Importante:
>
> O aplicativo iReport 4.0 aceita as funcionalidades do JAVA 8, porém precisa que esteja instalado a JRE 7.
> Ocorre em computadores que atualizaram o JAVA para o 8 ou superior. A Instalação da JRE 7 em nada influenciará em outras funcionalidades do JAVA no Computador.
>
> Deve ser efetuado em computadores que utilizam o iReport 4.0 **(Única versão homologada pela Sankhya),** para criação/manutenção de relatórios/modelos \*.jrxml, utilizado pelo SankhyaW.

Após salvar a alteração realizada no **"Ireport.conf"**, ao tentar abrir novamente o iReport o mesmo executará com sucesso.

## Configurando a variável de ambiente

Também será necessário configurar uma “Variável do sistema” como nome **“JAVA\_HOME”**, apontando para a pasta **“bin”** do JRE7 “**C:\Program Files\Java\jdk1.7.0\_65\bin**”. Observe o exemplo abaixo:

![Imagem 4: Também será necessário configurar uma “Variável do sistema” como nome “JAVA_HOME” , apontando para a pasta “bin” do…](https://files.readme.io/c242004-image35.png "image35.png")
![Imagem 5: Também será necessário configurar uma “Variável do sistema” como nome “JAVA_HOME” , apontando para a pasta “bin” do…](https://files.readme.io/3b9909b-image34.png "image34.png")

## Configurando o classpath

Agora será necessário configurar os “classpath” necessários para que conectar ao banco de dados Oracle ou SQL Server via iReport. Para tanto, baixe os arquivos ojdbc11g.jar para servidor Oracle e sqljdbc4.jar para servidor SQL Server abaixo:

**Oracle**:

[Download ojdbc11g.jar](https://drive.google.com/file/d/1Wf9AWEfsxJXJR2OUkML665B_HLKdHBSp/view?usp=sharing)

**SQL Server**:

[Download sqljdbc4.jar](https://drive.google.com/file/d/11pMu_MooK-TeAl9YTKzLCayrsO7_MX7f/view?usp=sharing)

Salve-os no diretório “modules” na pasta do iReport. Exemplo: “C:\iReport-4.0.1\ireport\modules”;

Abra o aplicativo no iReport e vá em **“Ferramentas » Opções » Classpath”** e adicione as variáveis **.jar** através do botão **“Add JAR”** e após clique em **“OK”** para salvar. No exemplo, a versão **“ojdbc6.jar”** para ORACLE também funciona:

![Imagem 6: Abra o aplicativo no iReport e vá em “Ferramentas » Opções » Classpath” e adicione as variáveis .jar através do botão…](https://files.readme.io/7713775-img01.jpg "img01.jpg")

## Configurando o banco de dados

Após adicionar a variável .jar necessária para configurar o acesso ao Banco de Dados, será necessário configurar uma nova conexão:

Clique no botão “Connection / Datasources” e ao abrir a janela, clique no botão “New”:

![Imagem 7: Clique no botão “Connection / Datasources” e ao abrir a janela, clique no botão “New”:](https://files.readme.io/a39eaa4-img02.jpg "img02.jpg")

Ao abrir a janela de “Datasouce”, escolha a opção **“Database JDBC connection”**e clique em **“Next”:**

![Imagem 8: Ao abrir a janela de “Datasouce”, escolha a opção “Database JDBC connection” e clique em “Next”:](https://files.readme.io/1b5893c-img04.jpg "img04.jpg")

- Escolha um nome para sua conexão, no nosso exemplo colocamos ILSA;
- No campo “JDBC Driver” escolha “Oracle”, pois o banco de dados utilizado é **Oracle** e, observe que fica em cor **preta** somente as conexões que possuem .jar configurado (conforme item anterior):

![Imagem 9: No campo “JDBC Driver” escolha “Oracle”, pois o banco de dados utilizado é Oracle e, observe que fica em cor preta…](https://files.readme.io/2504b71-img05.jpg "img05.jpg")

- No campo “Server Address” digite o IP do servidor Oracle, no caso do nosso exemplo ILSA é: “10.140.6.51”
- No campo “Database” digite o nome da base de dados do Oracle, que no caso do nosso exemplo ILSA é “SNKDBPRD”
- Clique no botão “Wizard”. Esta ação fará com que seja criada uma JDBC URL com endereço + porta + database, que no exemplo vai ficar conforme imagem abaixo:

![Imagem 10: Clique no botão “Wizard”. Esta ação fará com que seja criada uma JDBC URL com endereço + porta + database, que no…](https://files.readme.io/e1c3849-img06.jpg "img06.jpg")

Observe que na segunda imagem, o campo “JDBC URL” foi alterado conforme **“IP + Database”** e a porta, o Wizard sempre usa a padrão que é **1521** , porém se for outra porta, pode ser alterado manualmente:

![Imagem 11: Observe que na segunda imagem, o campo “JDBC URL” foi alterado conforme “IP + Database” e a porta, o Wizard sempre usa…](https://files.readme.io/8b989a4-img07.jpg "img07.jpg")

- Após configurar a JDBC URL para conexão, configure com o usuário e senha da base de dados que deseja conectar.
- Sugerimos sempre deixar o usuário padrão do ambiente de Produção, no caso **“SANKHYA”**, mas pode ser utilizado “TESTE” ou “TREINA” se preferir.
- Efetue o teste da conexão para validar configuração e salve em seguida, clicando em **“Save”**.
  Se preferir, pode salvar a senha, marcando a opção “Save password”. Observe exemplo abaixo:

![Imagem 12: Efetue o teste da conexão para validar configuração e salve em seguida, clicando em “Save” . Se preferir, pode salvar a…](https://files.readme.io/64723f0-img08.jpg "img08.jpg")
> 📘
>
> ### Observação
>
> Em certos casos para conexão tanto com o Banco de Dados quanto com a conexão ao iReport pode ser necessário a utilização de uma VPN caso utilize um Banco de Dados para outros sistemas.

## Como tirar dúvidas?

Para tirar dúvidas e compartilhar informações, use a sala [Relatórios Formatados](https://comunidade.sankhya.com.br/c/personalizacoes/relatorios-formatados/22) da comunidade Sankhya Developer.

**Contribuição:** Hiária Oliveira

Updated about 1 year ago

---

Did this page help you?
