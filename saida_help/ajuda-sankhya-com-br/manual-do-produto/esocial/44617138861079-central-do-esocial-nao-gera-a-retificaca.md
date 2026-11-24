---
id: "44617138861079"
titulo: "Central do eSocial não gera a retificação do evento S-2299 após alterar rescisões já enviadas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617138861079-Central-do-eSocial-n%C3%A3o-gera-a-retifica%C3%A7%C3%A3o-do-evento-S-2299-ap%C3%B3s-alterar-rescis%C3%B5es-j%C3%A1-enviadas"
trilha: "Manual do Produto > Pessoas+ > eSocial"
atualizado_em: "2026-11-10T20:40:53Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Central do eSocial não gera a retificação do evento S-2299 após alterar rescisões já enviadas

Por que a Central do eSocial não gera o S-2299 de retificação depois que altero uma rescisão já enviada?

Quando a rescisão já estava **liberada e enviada ao eSocial** antes da alteração, o recálculo **mantém o mesmo status de liberação**. Por isso, a **"Central do eSocial"** não identifica uma nova liberação pendente e **não gera o evento S-2299 como retificação**. Para resolver, **bloqueie e libere novamente a folha** do funcionário e gere o evento de novo na **"Central do eSocial"**.

### Por que a retificação não é gerada

O sistema só gera o S-2299 de retificação quando identifica uma **nova liberação** da rescisão para o eSocial. Se você altera e recalcula uma rescisão que já estava liberada e enviada, a liberação continua como estava. Nesse caso, a **"Central do eSocial"** não encontra nada pendente e não gera o evento.

### Como gerar o S-2299 como retificação

Para a Central reconhecer as alterações, refaça a liberação da folha:

**(1)** Acesse a tela Pessoal+ » Rotinas Folha » Gerenciador de Folhas (Liberação para eSocial  )  e pesquise pelos funcionários cujas rescisões foram alteradas.

**(2)**  Tipo de ação > Bloquear > Dados da rescisão (bloqueio) e confirme.

![Imagem 1: (2) Tipo de ação > Bloquear > Dados da rescisão (bloqueio) e confirme.](https://ajuda.sankhya.com.br/hc/article_attachments/44929370272663)

**(3)**  Tipo de ação >  Liberar Dados >**Marque novamente a liberação** da rescisão e confirme.

![Imagem 2: (3) Tipo de ação > Liberar Dados > Marque novamente a liberação da rescisão e confirme.](https://ajuda.sankhya.com.br/hc/article_attachments/44929386452759)

**(4)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e **gere os eventos novamente**.

Com a nova liberação, a Central reconhece as alterações e gera o **S-2299 como retificação**.

###
