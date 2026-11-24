---
id: "44850419661591"
titulo: "Erro ao consultar lote de eventos do eSocial (java.lang.Exception: Erro na execução do serviço: host parameter is null)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850419661591-Erro-ao-consultar-lote-de-eventos-do-eSocial-java-lang-Exception-Erro-na-execu%C3%A7%C3%A3o-do-servi%C3%A7o-host-parameter-is-null"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-09T20:00:47Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao consultar lote de eventos do eSocial (java.lang.Exception: Erro na execução do serviço: host parameter is null)

**Mensagem**

Erro ao consultar lote[número do lote]: java.lang.Exception: Erro na execução do serviço: host parameter is null

**Situação**

A mensagem aparece ao consultar o lote de um evento enviado ao eSocial, como o **S-2299** (Desligamento). Com ela, o sistema não retorna o resultado do processamento do lote e o evento não é recepcionado.

**Solução**

**(1)** Acesse o **Console SaneSocial,** na aba **"Configurações"**

**(2)** Localize o campo **"URL consulta de processamento de lotes - Produção"** e preencha-o com a URL de consulta de lotes do ambiente de produção do eSocial.

![Imagem 1: (2) Localize o campo "URL consulta de processamento de lotes - Produção" e preencha-o com a URL de consulta de lotes do…](https://ajuda.sankhya.com.br/hc/article_attachments/44898385685911)

**(3)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e gere novamente o evento **S-2299**.

**(4)** Envie o evento ao eSocial e consulte o lote. O evento deve ser **recepcionado com sucesso**.

Se o eSocial estiver instável, o envio pode demorar ou falhar. Nesse caso, aguarde a normalização do serviço e tente novamente.

**Causa**

O campo **"URL consulta de processamento de lotes - Produção"** não está preenchido no **Console SaneSocial**. Sem a URL, o sistema não tem o endereço (host) do serviço de consulta e retorna a mensagem **host parameter is null** ao consultar o lote.
