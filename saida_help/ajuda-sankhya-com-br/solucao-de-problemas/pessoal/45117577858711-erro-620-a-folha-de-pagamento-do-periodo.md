---
id: "45117577858711"
titulo: "Erro 620 - A folha de pagamento do período já foi fechada no envio do S-1210"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117577858711-Erro-620-A-folha-de-pagamento-do-per%C3%ADodo-j%C3%A1-foi-fechada-no-envio-do-S-1210"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T14:41:34Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 620 - A folha de pagamento do período já foi fechada no envio do S-1210

**Mensagem**

[620] A folha de pagamento do período 2026-10 já foi fechada, para alterá-la será necessário reabri-la.

**Situação**

O erro **620** aparece ao enviar o evento **"S-1210"** (Pagamentos de Rendimentos do Trabalho) para o eSocial. O eSocial rejeita o envio e informa que a folha de pagamento do período já foi fechada.

**Solução**

**(1)** Acesse o **portal do eSocial** e confirme se a folha de pagamento da referência informada na mensagem consta como **fechada**.

**(2)** **Reabra o período** diretamente no portal do eSocial.

**(3)** Retorne ao sistema, acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e **envie novamente** o evento **"S-1210"**.

**(4)** Verifique se o evento foi **recepcionado com sucesso**, sem novos erros.

**Causa**

A folha de pagamento da referência havia sido **fechada diretamente no portal do eSocial**. Com o período fechado, o eSocial não aceita o envio de novos eventos de pagamento para ele, a menos que seja reaberto.
