---
id: "45175803688727"
titulo: "Pague Rápido: por que o Banco do Brasil pede uma segunda aprovação após a aprovação no Sankhya"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175803688727-Pague-R%C3%A1pido-por-que-o-Banco-do-Brasil-pede-uma-segunda-aprova%C3%A7%C3%A3o-ap%C3%B3s-a-aprova%C3%A7%C3%A3o-no-Sankhya"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:20:54Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Pague Rápido: por que o Banco do Brasil pede uma segunda aprovação após a aprovação no Sankhya

Por que o Banco do Brasil solicita uma segunda aprovação depois da liberação no Sankhya?

A segunda aprovação **não é gerada pelo Sankhya**. A solicitação exibida no Internet Banking do Banco do Brasil é feita pelo **próprio banco**, como parte dos seus procedimentos de segurança. O Sankhya não solicita a autorização duas vezes: a integração com o **Pague Rápido** automatiza o envio das ordens de pagamento, mas **não substitui** as regras de aprovação configuradas no ambiente bancário.

### Como funciona a aprovação no Pague Rápido

As configurações de liberação do Sankhya são uma etapa de governança interna, anterior ao envio ao banco.

Durante o credenciamento, na etapa **"Usuários Liberadores"**, defina a quantidade de usuários de aprovação necessários (**1, 2 ou 3**). Assim, o pagamento só é enviado ao banco depois de passar pelas liberações definidas pela empresa.

Essas configurações de aprovação não eliminam as regras de segurança e as alçadas do banco, que são independentes do ERP.

### É possível eliminar a dupla aprovação?

Não é possível eliminar a segunda aprovação por meio de configurações do Sankhya, pois ela é uma regra do banco.

Para avaliar a dispensa dessa etapa, entre em contato com o **gerente do Banco do Brasil** e:

- Verifique se é possível configurar **aprovação automática** para pagamentos enviados via API.
- Solicite a **revisão das alçadas bancárias**, informando que a aprovação já foi realizada no ERP.
- Entenda as **limitações de segurança** impostas pelo banco. Em alguns casos, a aprovação automática pode ser configurada para pagamentos dentro de determinados limites.

### Como acompanhar as liberações no Sankhya

Mesmo com a aprovação adicional no banco, o Pague Rápido mantém a **rastreabilidade completa** da operação. Acompanhe a jornada do título pela **linha do tempo** e use o ícone de histórico na coluna **"Ações"** para consultar todas as liberações realizadas.
