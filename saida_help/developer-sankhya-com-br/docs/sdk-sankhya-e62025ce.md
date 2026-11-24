---
id: "https://developer.sankhya.com.br/docs/sdk-sankhya"
titulo: "SDK Sankhya"
url: "https://developer.sankhya.com.br/docs/sdk-sankhya"
trilha: "Docs > Sdk Sankhya"
---

# SDK Sankhya

O SDK Sankhya é um conjunto de ferramentas e bibliotecas para desenvolvimento de personalizações e customizações na plataforma Sankhya. Confira a seguir o passo a passo de instalação de configuração do seu ambiente.

![Etapas configuração de ambiente - SDK Sankhya](https://files.readme.io/d4748d5-001.png)

Etapas configuração de ambiente - SDK Sankhya

## Recursos e ferramentas para configuração (TOOLBOX)

- **Wildfly:** Será o nosso servidor de aplicação para desenvolvimento. Os binários já existem representam o sankhya-om versão 4.18b9 que usaremos de base para os desenvolvimentos.
- **DumpOracle:** É uma cópia de um banco aqui chamado de PRODUCAO porém é uma base de teste comuns também na versão 4.18b9 pronta para ser usada no desenvolvimento.
- **Eclipse:** IDE de desenvolvimento usada para desenvolvimento e build dos projetos.
  Já está configurada para o wildfly e build de ants de extensão no wildfly. Baixe a versão mais recente caso não tenha instalado.
- **SankhyaW\_Gerenciador\_Pacotes:** Usado para atualizar e instalar versões e extensão.

[Download Toolbox](https://drive.google.com/file/d/15n6_5pS2Ks-05Myp38txWukvtDqhswMd/view?usp=sharing)

> ❗️
>
> ### Importante
>
> Antes de iniciar a instalação do SDK é necessário recomendamos a instalação do Oracle na sua máquina

## Etapa 1 - Subindo o dump usuário

- Crie uma pasta Sk-Java no disco local a mesma será utilizada em todo o processo.
- Baixe a toolbox
- Descompacte os arquivos da toolbox na pasta **Sk-Java** criada

  - Libs
  - sankhya\_format\_eclipse
  - SkWExtensionTools
  - jdk1.8.0\_121
  - gerenciador de pacotes
- Acesse o CMD em modo administrador
- Conecte no sqlplus como sysdba

```
sqlplus /nolog
conn sys as sysdba
```

- Habilite os scripts no Oracle

```
alter session set “_ORACLE_SCRIPT”=true
```

- Crie o usuário ATACADISTRIB com o comando abaixo:

```
CREATE USER ATACADISTRIBS IDENTIFIED BY tecsis;
GRANT CONNECT, RESOURCE, DBA TO ATACADISTRIBS;
GRANT ALL PRIVILEGES TO ATACADISTRIBS;
GRANT DBA TO ATACADISTRIBS;
GRANT SELECT ON DBA_TRIGGERS TO ATACADISTRIBS;
GRANT SELECT ON DBA_OBJECTS TO ATACADISTRIBS;
GRANT SELECT ON V_$SESSION TO ATACADISTRIBS;
GRANT SELECT ON V_$INSTANCE TO ATACADISTRIBS;
exit sqlplus
```

- importe o **dump da toolbox** utilizando o comando abaixo:

```
imp system/123456 file=C:\oraclexe\app\oracle\admin\XE\dpdump\PRODUCAO.dmp feedback=5000 statistics=none log=import.log fromuser=PRODUCAO touser=ATACADISTRIBS
```

Para a importação utilizamos o usuário system, o local de arquivo de dump, feedback a cada 5 segundos, o log é registrado no arquivo de log e também

- A importação pode levar alguns minutos pois são muitas tabelas. aguarde o fim do procedimento.

### Videoaula Etapa 1 - Subindo o dump usuário

[Vídeo: YouTube video player](https://drive.google.com/file/d/1aS95uZZcz9fHE2hlTCbtpmfmHq4FVwUB/preview)

## Etapa 2 - Preparando o banco de dados

- Instale o Dbeaver e crie uma nova conexão com a base

![Imagem 2: Instale o Dbeaver e crie uma nova conexão com a base](https://files.readme.io/2336740-01_2.png)

**Username** ATACADISTRIBIS
**Password:** Utilize a senha que você criou para o usuário. tecsis

- Execute o comando abaixo para verificar se todas as tabelas do sistema foram criadas. Após a execução do comando em seu SGBD, devem aparecer as tabelas do sistema Sankhya.

  ```
  SELECT* FROM USER_TABLES;
  ```

### Verificação de erros do Dump

- Execute o comando abaixo para verificar se possui erros no banco de dados

  ```
  SELECT* FROM USER_ERRORS;
  ```

> 🚧
>
> ### Verificação de erros:
>
> Verifique se existe algum erro relacionado com alguma tabela que será necessária para o desenvolvimento da sua extensão, caso os erros não possuam dependências, os mesmos podem ser ignorados e corrigidos posteriormente caso seja necessário.

O dump fornecido pode possuir algumas views de uma extensão, selecione as views e faça o drop realizando o comando abaixo:

```
SELECT 'drop view '||name||', ' FROM USER_ERRORS WHERE name like '%MAXIMAS%' GROUP BY name;
```

Caso possua erros, selecione as tabelas do código de erro e verifique quais são os erros, no vídeo a seguir é apresentado como identificar e corrigir possíveis erros caso necessite ajustar algum.

### Videoaula Etapa 2 - Preparando o banco de dados

[Vídeo: YouTube video player](https://drive.google.com/file/d/148v08W0la_dWNaILotytW0MCyxuVPVOL/preview)

## Etapa 3 - Preparando o Eclipse

- Baixe e instale o [Eclipse Java EE](https://www.eclipse.org/downloads/packages/installer) IDE em sua máquina apontando a pasta **SK-Java** como diretório de instalação.
- Baixe o [Loombok](https://projectlombok.org/download) e salve o mesmo na pasta **SK-Java**
- Com o Eclipse instalado, verifique se o Wildfly já está instalado
  **Window > Show View > Servers**
- Clique na aba Servers, para adicionar um novo servidor

![Aba servers Eclipse](https://files.readme.io/0fe2850-01.1.png)

Aba servers Eclipse

- Pesquise por **Wildfly**e faça a instalação do plugin

![Instalação plugin](https://files.readme.io/81a3c17-02.2.png)

Instalação plugin

### Videoaula Etapa 3 - Preparando o Eclipse

[Vídeo: YouTube video player](https://drive.google.com/file/d/1YxkaGRjifYFrsdyEJVCMzkeuqOsMHwCU/preview)

## Etapa 4: Preparando o Wildfly

- No marketplace do Eclipse, pesquise por Jboss e instale o plugin Jboss Tools

![Plugin Jboss Tools](https://files.readme.io/1afbc7d-image15.png)

Plugin Jboss Tools

- Aguarde a instalação e reinicie o Eclipse.
- Na aba servidores clique em novo servidor e pesquise por Wildfly
- Selecione o Wildfly11 e execute as configurações conforme imagem abaixo:

![Configuração Wildfly](https://files.readme.io/03c9eed-image20.png)

Configuração Wildfly

- Agora vamos ajustar algumas configurações, siga o caminho Window > preferences pesquise por **Compiler** e selecione **1.8** versão do java que vamos trabalhar.

![Configuração Wildfly](https://files.readme.io/1f49a5e-image7.png)

Configuração Wildfly

- Agora, ainda no caminho Window > preferences pesquise por JDK e na aba Installed JREs, Clique em Add > next e selecione a pasta **jdk1.8.0\_121** da toolbox presente na pasta **SK-Java**

![Configuração Wildfly](https://files.readme.io/17cbc21-image13.png)

Configuração Wildfly

- Após adicionar o JDK selecione o mesmo como Default

![Configuração Wildfly](https://files.readme.io/0dccbd2-image19.png)

Configuração Wildfly

- Na aba servidor, de dois cliques no servidor criado, em seguida clique em **Runtime Environment**

![Configuração Wildfly](https://files.readme.io/fff0d1e-image3.png)

Configuração Wildfly

- Alterne o JRE selecionando o **JDK 1.8.0\_121**

![Configuração Wildfly](https://files.readme.io/07a8d6e-image5.png)

Configuração Wildfly

- Ainda em overview, agora selecione **Open launch configuration**

![Configuração Wildfly](https://files.readme.io/245e41b-image4.png)

Configuração Wildfly

- Vamos fazer algumas configurações no **VM arguments**, inicialmente, vamos alterar o tamanho mínimo e máximo de memória, altere para **512m** e **2018m** conforme imagem abaixo:

![Configuração Wildfly](https://files.readme.io/01f75c7-image17.png)

Configuração Wildfly

- Agora vamos adicionar alguns **(- d´s )** essenciais para desenvolvimento na plataforma Sankhya), devem ser adicionados no fim do campo VM arguments

```
-Djape.verbose=false
-Djape. ignore.ligacao.inconsistente=true
-Djape.lazy.init=true
-Dhtm15.enable.beta.screens=true
-Dsankhyaw.dicionario.ignorarvalidacao=true
-Dsnk.authorization. layer.enable=true
```

![Configuração Wildfly](https://files.readme.io/c093700-image10.png)

Configuração Wildfly

### Videoaula Etapa 4 - Preparando o Wildfly

[Vídeo: YouTube video player](https://drive.google.com/file/d/1Roh9AwdQBIdCanrP7hedzsiyWyqCty18/preview)

## Etapa 5 - Configurando o banco de dados no servidor

- Abra o arquivo gerenciador de pacotes contido na pasta Sk-java
- Na pasta bin execute o Sankhya package manager

![Configuração Gerenciador de pacotes](https://files.readme.io/cef3313-image6.png)

Configuração Gerenciador de pacotes

- Selecione a opção **[4] registrar servidor**, informe o nome do seu servidor, em seguida o diretório de instalação

![Configuração Gerenciador de pacotes](https://files.readme.io/c27227a-image9.png)

Configuração Gerenciador de pacotes

- Após registrar o servidor, no menu selecione a opção **[2] selecionar servidor**, e selecione o servidor registrado (Wildfly) Utilize o mesmo nome que voce deu ao servidor na etapa 2 deste tutorial.

![Configuração Gerenciador de pacotes](https://files.readme.io/e7daf8a-image18.png)

Configuração Gerenciador de pacotes

- Após selecionar o Wildfly, selecione a opção **[1] Configurar banco de dados**

![Configuração Gerenciador de pacotes](https://files.readme.io/260af22-image12.png)

Configuração Gerenciador de pacotes

- Em seguida, selecione a opção [1 ]novamente, **Editar configuração.**

![Configuração Gerenciador de pacotes](https://files.readme.io/1c7e575-image14.png)

Configuração Gerenciador de pacotes

- Selecione o tipo de banco [oracle], e preencha os campos solicitados: **IP, porta, XE, usuário, senha** e faça o teste.
- Verifique a mensagem "Teste realizado com sucesso" e volte ao Eclipse

![Configuração Gerenciador de pacotes](https://files.readme.io/0ab5a9d-image11.png)

Configuração Gerenciador de pacotes

- No eclipse, na aba servidores, clique com botão direito de start no servidor e aguarde a compilação.

![Imagem 21: No eclipse, na aba servidores, clique com botão direito de start no servidor e aguarde a compilação.](https://files.readme.io/3ae2940-image2.png)

⚠️Ignore alguns erros que aparecem durante a compilação, são dependências de geolocalização ou outros pontos que não vão interferir no seu ambiente.

- Após subir o servidor, teste em seu navegador o endereço **localhost8080/mge/**

⚠️ A porta pode variar de acordo com a configuração feita no inicio do processo, caso sua porta esteja diferente de **8080** veja na videoaula abaixo os mapeamentos e pontos no XML que precisam ser modificados. Se sua porta for 8080 desconsidere esta parte.

![Imagem 22: ⚠️ A porta pode variar de acordo com a configuração feita no inicio do processo, caso sua porta esteja diferente de…](https://files.readme.io/01ad676-07.jpg)

### Videoaula Etapa 5 - Configurando o banco de dados

[Vídeo: YouTube video player](https://drive.google.com/file/d/1StLDyHlHO7OhCCVm6TgFRnzDkdpCvd8N/preview)

**Pronto, seu ambiente está configurado!**

## Como tirar dúvidas?

Deu algum erro na configuração do seu ambiente e precisa tirar alguma dúvida, use a sala [SDK](https://comunidade.sankhya.com.br/c/sdk/5) da comunidade Sankhya Developer.

Updated about 1 year ago

---

Did this page help you?
