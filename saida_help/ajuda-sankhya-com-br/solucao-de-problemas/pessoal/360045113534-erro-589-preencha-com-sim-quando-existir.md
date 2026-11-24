---
id: "360045113534"
titulo: "Erro 589 - Preencha com Sim quando existir informação de pagamento de rendimento do trabalho no período e Não quando não existir. Como resolver?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360045113534-Erro-589-Preencha-com-Sim-quando-existir-informa%C3%A7%C3%A3o-de-pagamento-de-rendimento-do-trabalho-no-per%C3%ADodo-e-N%C3%A3o-quando-n%C3%A3o-existir-Como-resolver"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T13:32:51Z"
rotulos: ["#criadoRoger", "Eventos", "Folha", "#textmining", "#AGUARDANDOVALIDAÇÃO", "eSocial", "Preenchimento incorreto de pagamento", "Evento S-1210 enviado por outro sistema", "Consultor transfere recibos ou regenerar totalizadores", "Erro", "Artigo atualizado KCS", "Sankhya RH - KCS", "Central de Projetos"]
---

# Erro 589 - Preencha com Sim quando existir informação de pagamento de rendimento do trabalho no período e Não quando não existir. Como resolver?

![Imagem 1: MENSAGEM :](https://ajuda.sankhya.com.br/hc/article_attachments/18610880683799) **MENSAGEM**:

Erro 589 - Preencha com Sim quando existir informação de pagamento de rendimento do trabalho no período e Não quando não existir. Elemento: /eSocial/evtFechaEvPer/infoFech/evtPgtos [N]

![Imagem 2: CAUSA :](https://ajuda.sankhya.com.br/hc/article_attachments/18610925762839) **CAUSA**:

Ao tentar transmitir o evento S-1299, a mensagem é apresentada quando o evento S-1210 foi transmitido em um sistema posterior. Nesse caso, é necessária a intervenção de um consultor da Unidade para os acertos.

Também ocorre quando o **indicador de pagamentos** do evento S-1299 é gerado como **Não**, embora existam eventos S-1210 do período enviados e aceitos no portal do eSocial.

![Imagem 3: SOLUÇÃO](https://ajuda.sankhya.com.br/hc/article_attachments/18610925764759) **SOLUÇÃO**

Verifique o comportamento da aplicação:

**1º Cenário:** Se o evento S-1210 foi enviado de outro sistema e você tenta transmitir o fechamento pelo sistema atual, a mensagem é apresentada. A melhor prática é contar com o acompanhamento de um consultor para trazer os números dos recibos dos eventos transmitidos no sistema antigo para o atual (Sankhya).

**2º Cenário:** Pode ocorrer de perder a sequência dos eventos, o que se constata quando, na aba **"Totalizadores"**, os envios estão zerados. Nessa situação, realize uma nova geração, verifique se a aba **"Totalizadores"** é alimentada corretamente e, por fim, realize o fechamento.

**3º Cenário:** Se os eventos S-1210 do período foram enviados e aceitos, mas o S-1299 foi gerado com o indicador de pagamentos incorreto, siga os passos:

**(1)** Confira se os eventos S-1210 do período foram **enviados e aceitos** no portal do eSocial.

**(2)** Na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), acesse a aba **"Finalização"** e gere o evento S-1299 novamente.

**(3)** Reenvie o evento S-1299 e confirme que o fechamento foi processado com sucesso.
