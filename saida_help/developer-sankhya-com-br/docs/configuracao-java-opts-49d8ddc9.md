---
id: "https://developer.sankhya.com.br/docs/configura%C3%A7%C3%A3o-java_opts"
titulo: "Configuração JAVA_OPTS"
url: "https://developer.sankhya.com.br/docs/configura%C3%A7%C3%A3o-java_opts"
trilha: "Docs > Configuração Java_Opts"
---

# Configuração JAVA\_OPTS

O objetivo principal deste artigo é servir como referência para orientações de configuração.

**JAVA\_OPTS** são recursos da JVM através dos quais você configura atributos da sua aplicação Java, tais como: memória, conexão JMX (JConsole), debug, etc.

Segue abaixo algumas orientações sobre o arquivo correto e onde devem ser configuradas, o termo **MINHA\_PROPRIEDADE** deve ser entendido como a propriedade que o usuário quer incluir ou alterar.

## 1 - JBoss 4.0.5 - Inicialização via sh

Inclua no final do arquivo [JBOSS\_HOME]/bin/run.conf a seguinte linha:

```
JAVA_OPTS=“$JAVA_OPTS MINHA_PROPRIEDADE”
```

A linha acima define que o JAVA\_OPTS será o valor que ele já tem, concatenado com **“MINHA\_PROPRIEDADE”**

## 2 - JBoss 4.0.5 – Inicialização via serviço Windows

O serviço do JBoss é criado usando o Java Wrapper (API para criação de serviços Windows) e as configurações da VM ficam no arquivo:

**[JBOSS\_HOME]\conf\wrapper.conf**

Dentro desse arquivo o usuário deve procurar a lista de parâmetros adicionais para o Java, conforme listado abaixo:

```
# Java Additional Parameters
wrapper.java.additional.1=-Dprogram.name=run.bat
wrapper.java.additional.2=-Xms512m
wrapper.java.additional.3=-Xmx512m
wrapper.java.additional.4=-XX:MaxPermSize=128m
```

Observação: Linhas iniciadas por **“#”** são comentários e não possuem validade (apenas informações)

O exemplo acima mostra uma lista numerada com quatro itens e que estes novos itens devem obedecer a uma sequência. Portanto, o usuário deve acrescentar abaixo de “wrapper.java.additional.4=-XX:MaxPermSize=128m” a seguinte linha:

**wrapper.java.additional.5=MINHA\_PROPRIEDADE**

> 🚧
>
> ### Atenção
>
> O usuário deve sempre se atentar a sequência de numeração.

## 3 - JBoss 4.0.5 – Inicialização via serviço run.bat

O usuário deve incluir no final do arquivo **[JBOSS\_HOME]/bin/sankhya-w\_load\_JAVAOPTS.bat**
a seguinte linha:

```
set JAVA_OPTS=”%JAVA_OPTS% MINHA_PROPRIEDADE”
```

A linha acima define que o JAVA\_OPTS será o valor que já está presente, concatenado com **“MINHA\_PROPRIEDADE”**

## 4 - Wildfly Linux

Considerando o arquivo [WILDFLY\_HOME]\bin\standalone.conf o usuário deve seguir as orientações do tópico 1 presente neste artigo [**JBoss 4.0.5 – Inicialização via sh**](https://developer.sankhya.com.br/docs/configura%C3%A7%C3%A3o-java_opts#1---jboss-405---inicializa%C3%A7%C3%A3o-via-sh).

## 4.1 - Wildfly Windows

Considerando o arquivo [WILDFLY\_HOME]\bin\standalone.conf.bat (não é o standalone.bat) o usuário deve seguir as a orientação do tópico 2 presente neste artigo [**JBoss 4.0.5 – Inicialização via serviço Windows**](https://developer.sankhya.com.br/docs/configura%C3%A7%C3%A3o-java_opts#2---jboss-405--inicializa%C3%A7%C3%A3o-via-servi%C3%A7o-windows).

## 5 - Executável criado pelo Install4j

O usuário irá passar para o arquivo .exe o seguinte argumento **-J[MINHA\_PROPRIEDADE]**, portanto o exemplo de aplicação ficaria da seguinte maneira:

**-J-Dminha.propriedade=true -J-Xmx1024m -J-Xms512m, ….**

Recomenda-se a criação de um atalho e colocar tais argumentos.
A imagem abaixo ilustra esta operação alterando as configurações de memória inicial (Xms) e máxima (Xmx).

![Imagem 1: Recomenda-se a criação de um atalho e colocar tais argumentos. A imagem abaixo ilustra esta operação alterando as…](https://files.readme.io/373dd57-2.1_-_java_opts.png "2.1 - java opts.png")

Updated about 1 year ago

---

Did this page help you?
