---
id: "https://developer.sankhya.com.br/docs/módulo-java-para-regras-da-central"
titulo: "Módulo java para regras da Central"
url: "https://developer.sankhya.com.br/docs/módulo-java-para-regras-da-central"
trilha: "Docs > Módulo Java Para Regras Da Central"
---

# Módulo java para regras da Central

O sistema permite a inclusão de regras adicionais para a Central. Na prática isto é feito através do módulo Java, conforme os passos a seguir:

1. Codificação java da regra, cuja a classe precisa implementar a interface: **br.com.sankhya.modelcore.comercial.Regra\* (mge-modelcore.jar)**.
2. Criação do jar que contenha as regra(s), e inclusão na tela **Módulo Java**. Note que na tela o módulo de exemplo possui o código 4.

![Imagem 1: Criação do jar que contenha as regra(s), e inclusão na tela Módulo Java . Note que na tela o módulo de exemplo possui o…](https://files.readme.io/9e8e75f-Screenshot_1.png "Screenshot_1.png")

Tela Módula Java

3 ) É necessário definir no parâmetro **MODREGCENTRAL**, de acordo com a seguinte sintaxe: **código\_do\_módulo@nome\_completo\_da(s)\_sua(s)\_classe(s)**.

Se houver mais de uma regra, separe com ponto e vírgula, como no exemplo abaixo:

**[[email protected]](https://developer.sankhya.com.br/cdn-cgi/l/email-protection#80b4c0e2f2aee3efedaeede5f5aee9e4e5eef4e9e6e9e3e1e4eff2aef5eee9e3efaed2e5e7f2e1b1);[[email protected]](https://developer.sankhya.com.br/cdn-cgi/l/email-protection#16225674643875797b387b7363387f727378627f707f75777279643863787f757938447371647724)**

> 📘
>
> ### Informação importante
>
> Só serão utilizadas as regras presentes no parâmetro, mesmo que haja várias implementações (classes) dentro do jar. Caso não ocorra a inclusão na lista (parâmetros) as regras (classes) não serão utilizadas.

## Como tirar dúvidas?

Para tirar dúvidas e compartilhar informações, use a sala [Módulo Java](https://comunidade.sankhya.com.br/c/personalizacoes/modulo-java/20)  da comunidade Sankhya Developer.

Updated about 1 year ago

---

Did this page help you?
