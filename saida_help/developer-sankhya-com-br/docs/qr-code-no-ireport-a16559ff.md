---
id: "https://developer.sankhya.com.br/docs/qr-code-no-ireport"
titulo: "QRCode no iReport"
url: "https://developer.sankhya.com.br/docs/qr-code-no-ireport"
trilha: "Docs > Qr Code No Ireport"
---

# QRCode no iReport

Embora seja possível criar uma etiqueta que contenha **“QRCODE**” no iReport, será necessário adicionar “Variáveis” para que a inserção de “QRCODE” fique disponível no Layout.

## Instalando as extensões

Baixar as extensões nos links abaixo e salve os arquivos no caminho abaixo:
**C:\iReport-4.0.1\ide10\modules**

[Download javase-2.2.jar](https://drive.google.com/file/d/1wicce9w-GOUIby-iv38cK2mJcmXXBFWp/view?usp=sharing)

[Download core-2.2.jar](https://drive.google.com/file/d/1H4nt4pM-9jsgzIbfR_w7wJuLgTyKIDrR/view?usp=sharing)

## Configurando as variáveis para "QRCODE"

Abra o aplicativo iReport e vá em “Ferramentas » Opções » Classpath” e adicione os arquivos através do botão **“Add JAR”** e clique em **“OK”** para salvar:

![Imagem 1: Abra o aplicativo iReport e vá em “Ferramentas » Opções » Classpath” e adicione os arquivos através do botão “Add JAR”…](https://files.readme.io/5f93e05-img1.jpg "img1.jpg")

## Criando um relatório simples

Crie um relatório e delete todas as bandas, deixando somente a band “Detail 1”:

![Imagem 2: Crie um relatório e delete todas as bandas, deixando somente a band “Detail 1”:](https://files.readme.io/a3b18e3-img2.jpg "img2.jpg")

## Criando o QR Code

Adicione um elemento do tipo “Imagem” e configure o tamanho desejado. No exemplo, configurei 90 x 90 (Largura x Altura):

![Imagem 3: Adicione um elemento do tipo “Imagem” e configure o tamanho desejado. No exemplo, configurei 90 x 90 (Largura x Altura):](https://files.readme.io/3d93c5a-img3.jpg "img3.jpg")

## Configurando o QR Code

Para que o “QRCODE” seja impresso, insira a expressão abaixo na imagem:

"[http://zxing.org/w/chart?cht=qr&chs=230x230&chld=L&choe=UTF-8&chl="](http://zxing.org/w/chart?cht=qr&chs=230x230&chld=L&choe=UTF-8&chl=%22) + java.net.URLEncoder.encode(**$F{HOMEPAGE})**

![Imagem 4: " http://zxing.org/w/chart?cht=qr&chs=230x230&chld=L&choe=UTF-8&chl=" + java.net.URLEncoder.encode( $F{HOMEPAGE})](https://files.readme.io/e0484c7-img4.jpg "img4.jpg")

Outro exemplo: br.com.sankhya.util.QRcodeUtil.generate(**$F{ETIQUETA}**,87,83)

![Imagem 5: Outro exemplo: br.com.sankhya.util.QRcodeUtil.generate( $F{ETIQUETA} ,87,83)](https://files.readme.io/18e459f-img5.jpg "img5.jpg")

Os dois exemplos são válidos, sendo que o primeiro exemplo busca o QRCODE de domínio público, já o segundo exemplo no site da Sankhya.

> ❗️
>
> ### Importante
>
> O parâmetro em vermelho, é importante para que retorne um parâmetro automaticamente ou crie um prompt para que seja possível informar o parâmetro ao gerar o relatório.

## Como tirar dúvidas?

Para tirar dúvidas e compartilhar informações, use a sala [Relatórios Formatados](https://comunidade.sankhya.com.br/c/personalizacoes/relatorios-formatados/22) da comunidade Sankhya Developer.

**Contribuição:** Hiária Oliveira

Updated about 1 year ago

---

Did this page help you?
