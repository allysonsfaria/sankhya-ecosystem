---
id: "44971033829911"
titulo: "S-1200 | Erro E0202 - Limite inferior não respeitado: 0 < 1 na remuneração de autônomo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971033829911-S-1200-Erro-E0202-Limite-inferior-n%C3%A3o-respeitado-0-1-na-remunera%C3%A7%C3%A3o-de-aut%C3%B4nomo"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-17T12:44:12Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# S-1200 | Erro E0202 - Limite inferior não respeitado: 0 < 1 na remuneração de autônomo

**Mensagem**

##### E0202 - Limite inferior não respeitado: 0 < 1 na remuneração de autônomo

**Situação**

Ao transmitir o evento **"S-1200"** (Remuneração de trabalhador vinculado ao Regime Geral de Previdência Social) de um trabalhador autônomo pela **"Central do eSocial"**, o lote retorna com erro. Os valores calculados no sistema não são gerados no XML do evento, e o grupo **"itensRemun"** chega vazio ao eSocial. Nesse caso, o evento não recebe número de recibo.

**Solução**

**(1)** Acesse o **Console** do Sankhya e clique na opção **"Versões"**.

**(2)** Verifique se há versão disponível e **realize a atualização do Console**. A atualização não ocorre de forma automática e deve ser feita manualmente sempre que houver uma nova versão.

**(3)** Após atualizar, acesse a **"Central do eSocial"** e envie novamente o evento **"S-1200"**.

**(4)** Confirme que o eSocial recepcionou o evento com sucesso.

**Causa**

O **Console** estava em uma versão bastante desatualizada. Por isso, o XML do evento **"S-1200"** não incluía os itens de remuneração calculados, e o eSocial rejeitava o envio com o erro **E0202**, pois o grupo **"itensRemun"** exige ao menos um item.
