---
id: "https://developer.sankhya.com.br/docs/eventos-de-click-no-ireport"
titulo: "Eventos de Click no iReport"
url: "https://developer.sankhya.com.br/docs/eventos-de-click-no-ireport"
trilha: "Docs > Eventos De Click No Ireport"
---

# Eventos de Click no iReport

Na versão corrente da plataforma Sankhya se encontra presente o componente de BI chamado iReport que permite a exibição dos relatórios formatados nos dashboards.

É possível utilizar eventos de click no componente iReport, mas é necessário criá-los no editor do Jasper Report (iReport Design ou outro). Para isto basta adicionar Hyperlink na série do gráfico ou em algum TextField.

Segue abaixo um exemplo de como configurar um TextField:

![Imagem 1: Segue abaixo um exemplo de como configurar um TextField:](https://files.readme.io/2ae3e2e-1.png "1.png")

Clique com o botão direito do mouse sobre o textField (ou série de um gráfico) e vá em Hyperlink.

![Imagem 2: Clique com o botão direito do mouse sobre o textField (ou série de um gráfico) e vá em Hyperlink.](https://files.readme.io/4fa3d3f-2.png "2.png")

Exemplo de configuração de link para abrir a tela Relatórios Formatados passando o número do relatório como parâmetro.

> ❗️
>
> ### Importante
>
> Observe que o link deve iniciar com **“javascript:”** e a parte fixa dele deve estar entre aspas. As funções para os eventos são:
>
> - Atualizar detalhes: refreshDetails(id\_do\_gadget, parâmetros).
> - Abrir outro nível: openLevel(id\_do\_nivel, parâmetros).
> - Abrir uma tela do sistema: openApp(id\_da\_tela, parâmetros).
> - Abrir uma página em outra aba: openPage(url\_da\_página, parâmetros).

## Como tirar dúvidas?

Para tirar dúvidas e compartilhar informações, use a sala [Relatórios formatados](https://comunidade.sankhya.com.br/c/personalizacoes/relatorios-formatados/22) da comunidade Sankhya Developer.

Updated about 1 year ago

---

Did this page help you?
