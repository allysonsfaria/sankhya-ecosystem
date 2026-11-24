---
id: "44970965698967"
titulo: "Erro 537 - Já existe no sistema registro com mesmo código de identificação (chave) em período de vigência conflitante com o período informado no registro atual."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44970965698967-Erro-537-J%C3%A1-existe-no-sistema-registro-com-mesmo-c%C3%B3digo-de-identifica%C3%A7%C3%A3o-chave-em-per%C3%ADodo-de-vig%C3%AAncia-conflitante-com-o-per%C3%ADodo-informado-no-registro-atual"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T20:21:01Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 537 - Já existe no sistema registro com mesmo código de identificação (chave) em período de vigência conflitante com o período informado no registro atual.

**Mensagem**

Erro 537 - Já existe no sistema registro com mesmo código de identificação (chave) em período de vigência conflitante com o período informado no registro atual.

Ação sugerida pelo eSocial: o evento somente pode ser recepcionado se não existir outro evento para a tabela com o mesmo código de identificação (chave) em período de vigência conflitante com o período informado no evento atual. Certifique-se de que o código de identificação e os períodos informados estejam corretos.

**Situação**

O erro ocorre ao **enviar o evento S-1010 (Tabela de Rubricas)** para o eSocial. O evento é rejeitado porque a data de início de vigência informada conflita com a vigência de um registro já existente para a mesma rubrica.

**Solução**

**(1)** **Consulte os eventos S-1010 já enviados** para a rubrica e identifique a **data de início de vigência** do registro existente.

**(2)** **Defina uma nova data de início de vigência** posterior à do evento já enviado. Por exemplo, se já existe um evento com início de vigência em **01/2026**, informe **02/2026** no novo envio.

**(3)** **Reenvie o evento S-1010** com a nova data de início e confirme que ele foi recepcionado sem erros.

**Causa**

Já existia um evento S-1010 enviado com **início de vigência em 01/2026**. O novo envio usava um período que conflitava com essa vigência, e o eSocial não permite dois registros com o mesmo código de identificação (chave) em períodos de vigência conflitantes.
