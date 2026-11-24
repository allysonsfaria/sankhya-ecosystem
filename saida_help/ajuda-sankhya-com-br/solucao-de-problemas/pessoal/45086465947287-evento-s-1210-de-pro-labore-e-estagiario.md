---
id: "45086465947287"
titulo: "Evento S-1210 de pró-labore e estagiário não é gerado no eSocial por data de pagamento incorreta na folha"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45086465947287-Evento-S-1210-de-pr%C3%B3-labore-e-estagi%C3%A1rio-n%C3%A3o-%C3%A9-gerado-no-eSocial-por-data-de-pagamento-incorreta-na-folha"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-17T14:31:06Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento S-1210 de pró-labore e estagiário não é gerado no eSocial por data de pagamento incorreta na folha

Por que o evento S-1210 não é gerado e o sistema informa que não há nenhum evento a ser gerado?

Ao tentar gerar o card de envio do evento **"S-1210"** (Pagamentos de Rendimentos do Trabalho) na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), o sistema exibe apenas o aviso de que não há nenhum evento a ser gerado. Nenhuma mensagem de erro é apresentada.

O **"S-1210"** é gerado com base na **"Data de pagamento"** da folha. Quando essa data está incorreta na referência, o sistema não identifica pagamento na competência e **não gera o evento** para os trabalhadores, como pró-labore e estagiário. 
Exemplo: a folha da referência 09/2026 esta com data de pagamento 10/06/2026, devido a isso o evento não é gerado na referência 09/2026.

### Como corrigir a data de pagamento e gerar o evento

Reabra a folha, ajuste a data de pagamento e gere o S-1210 novamente.

**(1)** Acesse **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), selecione a empresa e a referência e localize as folhas do pró-labore e do estagiário.

**(2)** Confira a **data de pagamento** de cada folha. Se ela estiver divergente da competência, **reabra a folha**.

**(3)** Ajuste a **data de pagamento** para a data correta.

**(4)** Acesse **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), selecione a empresa e a referência, gere o evento **"S-1210"** e envie-o ao eSocial.

**(5)** Feche as folhas novamente e **confirme no eSocial** que o evento foi enviado com sucesso.

### Outras verificações quando o aviso persistir

Confirme se há folha paga, não excluída e liberada para o eSocial.

Se a data de pagamento estiver correta e o aviso continuar, verifique também os itens abaixo:

- Existe **folha paga** na referência em que a geração é feita. Sem pagamento registrado no período, o evento não é criado.
- A folha **não foi excluída**.
- A folha está **liberada para o eSocial**, na opção **"Liberação para eSocial"** do **"Gerenciador de Folhas"**.
- O evento **"S-1200"** da competência não está pendente nem rejeitado. Corrija e reenvie primeiro o evento pendente.
