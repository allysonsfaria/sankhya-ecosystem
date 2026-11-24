---
id: "44850252008215"
titulo: "Não é permitido lançamentos em referências anteriores à referência aberta da empresa"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850252008215-N%C3%A3o-%C3%A9-permitido-lan%C3%A7amentos-em-refer%C3%AAncias-anteriores-%C3%A0-refer%C3%AAncia-aberta-da-empresa"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-09T20:09:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Não é permitido lançamentos em referências anteriores à referência aberta da empresa

**Mensagem**

Falha ao lançar movimentos. Não foi possível lançar movimento. Motivo: Não é permitido lançamentos em referências anteriores à referência aberta da empresa

**Situação**

A mensagem é apresentada ao lançar eventos na tela de movimento da folha para uma referência (por exemplo, outubro), principalmente em empresas cadastradas recentemente. O sistema bloqueia o lançamento porque a **referência aberta da empresa** é posterior à referência do lançamento.

**Solução**

**(1)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e reabra a referência em que será necessário realizar o lançamento. 

**(2)** Após reaberta, retorne à tela de lançamento de movimento e lance os eventos novamente.

**(3)** Em seguida, realize novamente o fechamento da referência pelo Gerenciador de Folhas.

**Causa**

O sistema possui uma **regra de controle cronológico**: ele impede lançamentos retroativos, ou seja, em uma competência anterior à referência que está aberta para a empresa. Essa regra garante a integridade dos dados e evita inconsistências nos cálculos da folha e nas obrigações acessórias (como eSocial e FGTS). Por exemplo, com a referência aberta em 01/2025, um lançamento em 12/2024 é bloqueado.
