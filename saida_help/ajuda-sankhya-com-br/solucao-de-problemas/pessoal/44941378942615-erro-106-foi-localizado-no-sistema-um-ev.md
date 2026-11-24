---
id: "44941378942615"
titulo: "Erro 106 - Foi localizado no sistema um evento em duplicidade com o evento a ser enviado, mesmo Contrato, Motivo do Afastamento e Data de Término."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941378942615-Erro-106-Foi-localizado-no-sistema-um-evento-em-duplicidade-com-o-evento-a-ser-enviado-mesmo-Contrato-Motivo-do-Afastamento-e-Data-de-T%C3%A9rmino"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-11T13:11:44Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 106 - Foi localizado no sistema um evento em duplicidade com o evento a ser enviado, mesmo Contrato, Motivo do Afastamento e Data de Término.

**Mensagem**

Erro 106 - Foi localizado no sistema um evento em duplicidade com o evento a ser enviado, mesmo Contrato, Motivo do Afastamento e Data de Término.

Erro 183 - Ação não permitida. É necessário que o trabalhador esteja em atividade na data do afastamento.

**Situação**

As mensagens são apresentadas ao enviar o evento **S-2230** de **retorno de afastamento** de um funcionário ao eSocial. O afastamento já consta no Portal do eSocial, mas com a **data de término diferente** da cadastrada no sistema. Por exemplo, o início é o mesmo (20/02/2026), mas o término é 22/03/2026 no eSocial e 21/08/2026 no sistema.

**Solução**

**(1)** Consulte o afastamento do funcionário no **Portal do eSocial** e compare as **datas de início e de término** com as cadastradas no sistema.

**(2)** Se a data de término for diferente, **exclua o recibo do evento S-2230** que foi enviado com a data incorreta.

**(3)** Gere novamente o evento S-2230 como **inclusão**, com as datas corretas de início e de término do afastamento.

**(4)** Envie o evento ao eSocial e confirme se ele foi **recepcionado com sucesso**.

**Causa**

O afastamento já estava registrado no eSocial com uma **data de término diferente** da informada no sistema, porque o S-2230 anterior foi enviado com a data incorreta. Por causa dessa divergência, o envio do retorno do afastamento é rejeitado com os erros 106 e 183.
