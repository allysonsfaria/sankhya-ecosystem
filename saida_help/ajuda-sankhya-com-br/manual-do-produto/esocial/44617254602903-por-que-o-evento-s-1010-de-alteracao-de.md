---
id: "44617254602903"
titulo: "Por que o evento S-1010 de alteração de rubricas é reprovado na Central do eSocial?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617254602903-Por-que-o-evento-S-1010-de-altera%C3%A7%C3%A3o-de-rubricas-%C3%A9-reprovado-na-Central-do-eSocial"
trilha: "Manual do Produto > Pessoas+ > eSocial"
atualizado_em: "2026-11-10T20:55:32Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o evento S-1010 de alteração de rubricas é reprovado na Central do eSocial?

O que causa a reprovação do S-1010 de alteração de rubricas e como corrigir o envio?

O evento S-1010 (Tabela de Rubricas) pode ser reprovado quando a **data de início de validade** das rubricas está **divergente ou incoerente** com a alteração enviada. Isso ocorre, por exemplo, quando o evento de uma alteração recente usa uma data muito antiga, como 2018, enquanto outras rubricas usam uma data atual, como 01/01/2026. O ajuste é feito na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial).

### Como corrigir a data de início de validade

Informe manualmente a data de início de validade e reenvie o evento.

**(1)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e localize os eventos **S-1010** que apresentam erro.

**(2)** Em cada evento, desmarque a opção **"Utilizar Data de Início Padrão do Sistema"**.

**(3)** Informe manualmente a **"Data de início de validade"** correspondente à alteração. Para rubricas que passam a valer em 2026, por exemplo, informe **01/2026** (ou a competência adequada).

**(4)** Reenvie os eventos **S-1010** corrigidos e acompanhe o processamento na aba **"Acompanhamento"**.

Após o ajuste, os eventos são enviados sem apresentar erros.

### Cuidados ao definir a data de início de validade

Use uma data coerente com o momento em que a rubrica passou a vigorar.

- **Evite datas muito antigas** para alterações recentes, pois podem gerar conflitos com eventos já enviados.
- Se alterar as **incidências** de uma rubrica, envie o **S-1010** com uma **nova data de início de validade**.
