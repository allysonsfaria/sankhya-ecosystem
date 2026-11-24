---
id: "44763749896087"
titulo: "Evento S-1005 rejeitado: CNPJ responsável pela inscrição no cadastro de obras da RFB obrigatório (cnpjResp nulo)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44763749896087-Evento-S-1005-rejeitado-CNPJ-respons%C3%A1vel-pela-inscri%C3%A7%C3%A3o-no-cadastro-de-obras-da-RFB-obrigat%C3%B3rio-cnpjResp-nulo"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-04T23:33:58Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento S-1005 rejeitado: CNPJ responsável pela inscrição no cadastro de obras da RFB obrigatório (cnpjResp nulo)

**Mensagem**

Campo de preenchimento obrigatório: CNPJ responsável pela inscrição no cadastro de obras da RFB. Elemento: /eSocial/evtTabEstab/infoEstab/inclusao/dadosEstab/cnpjResp [null]

**Situação**

A mensagem aparece ao enviar o evento **S-1005** (Tabela de Estabelecimentos, Obras ou Unidades de Órgãos Públicos) ao eSocial. O evento é rejeitado porque o elemento **cnpjResp** segue nulo, embora o eSocial o exija neste cenário.

**Solução**

**(1)** Acesse a tela **"Empresas"** (Configurações » Cadastros » Pessoal » Empresas) e localize a empresa que apresenta a rejeição.

**(2)** Abra a aba **"Informações Fiscais"** e verifique o campo **"Empresa de Lotação"**.

![Imagem 1: (2) Abra a aba "Informações Fiscais" e verifique o campo "Empresa de Lotação" .](https://ajuda.sankhya.com.br/hc/article_attachments/44786147563159)

**(3)** **Remova a configuração** do campo **"Empresa de Lotação"** e salve o registro.

**(4)** Envie novamente o evento **S-1005** ao eSocial.

**Causa**

A empresa estava configurada com o campo **"Empresa de Lotação"** preenchido na aba **"Informações Fiscais"**. Essa configuração levou o sistema a gerar o S-1005 sem o **cnpjResp**, o que causou a rejeição.
