---
id: "45175835925143"
titulo: "Erro 553 ao enviar o evento S-1005 ao eSocial (grupo Indicativo de substituição da contribuição patronal)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175835925143-Erro-553-ao-enviar-o-evento-S-1005-ao-eSocial-grupo-Indicativo-de-substitui%C3%A7%C3%A3o-da-contribui%C3%A7%C3%A3o-patronal"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-27T18:47:08Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 553 ao enviar o evento S-1005 ao eSocial (grupo Indicativo de substituição da contribuição patronal)

**Mensagem**

Erro 553, acompanhado do alerta 558, referente ao grupo **"Indicativo de substituição da contribuição patronal"**.

**Situação**

O erro aparece ao enviar o evento **S-1005** (Tabela de Estabelecimentos, Obras ou Unidades de Órgãos Públicos) pela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), geralmente no primeiro envio de dados ao eSocial. O campo da contribuição patronal na empresa pode parecer sem informação, mas o evento é rejeitado mesmo assim. Enquanto o **S-1005** não é aceito, o envio do evento **S-2200** (Admissão de Trabalhador) fica impedido.

**Solução**

**(1)** Acesse a tela **"Empresas"** (Configurações » Cadastros » Pessoal » Empresas) e localize a empresa que apresentou o erro.

**(2)** Localize o campo da **contribuição patronal** e remova o valor **"Não substituída"**, deixando o campo sem informação. Salve o cadastro.

**(3)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e reenvie o evento **S-1005**. Aguarde a confirmação de que ele foi **recepcionado com sucesso**.

**(4)** Com o **S-1005** aceito, envie o evento **S-2200**.

Se mais de uma empresa tiver o mesmo cenário, repita o ajuste em cada uma delas antes de reenviar o **S-1005**.

**Causa**

O evento **S-1005** monta o grupo **"infoObra"** com o valor **"Não substituída"** (2), vindo do cadastro da empresa. Porém, a empresa **não tem desoneração da folha**, ou seja, o indicador de desoneração da folha (**"indDesFolha"**) é igual a 0. Nessa condição, o eSocial não aceita o grupo e rejeita o evento com o erro **553**. O **558** vem junto como alerta do mesmo grupo.
