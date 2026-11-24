---
id: "44793181355031"
titulo: "Erro 8 - Grupo 'Grau de Exposição a Agentes Nocivos' deve ser preenchido"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793181355031-Erro-8-Grupo-Grau-de-Exposi%C3%A7%C3%A3o-a-Agentes-Nocivos-deve-ser-preenchido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-10T12:06:49Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 8 - Grupo 'Grau de Exposição a Agentes Nocivos' deve ser preenchido

**Mensagem**

Erro 8 - Grupo 'Grau de Exposição a Agentes Nocivos' deve ser preenchido. Verifique as condições de preenchimento no leiaute. Elemento: /eSocial/evtRemun/dmDev[1]/infoPerApur/ideEstabLot/remunPerApur

**Situação**

O erro aparece ao enviar o evento **S-1200** (Remuneração de Trabalhador) pela **"Central do eSocial"**. O eSocial rejeita o evento com o código de resposta 401 (conteúdo do evento inválido) e aponta o elemento **remunPerApur** de cada demonstrativo de valores (**dmDev**) do trabalhador.

**Solução**

**(1)** Acesse o cadastro do funcionário e abra a aba **"Admissão"** (Pessoal+ » Cadastros » Configuração Funcionários).

**(2)** Clique em **"Dados p/ FGTS"** e confira o grau de exposição a agentes nocivos:

- Se o funcionário não tem exposição, selecione **"00 - Não exposição a agente nocivo"**.
- Se tem exposição, preencha o grau correspondente.

**(3)** Acesse a aba **"Contrato"** e verifique o campo **"Regime Previdenciário"**. Compare-o com o regime registrado no portal do eSocial e, se estiver em branco ou divergente, selecione o regime correto (por exemplo, **RGPS**). Salve a alteração.

**(4)** Acesse a **"Central do eSocial"**, gere e envie o evento **S-2206** (Alteração Contratual) para sincronizar os dados com o portal.

**(5)** Após a confirmação de sucesso do **S-2206**, gere novamente o evento **S-1200** do funcionário e realize o envio.

**Importante:** se o grau de exposição já estiver preenchido corretamente na aba **"Admissão"**, o problema está no regime previdenciário da aba **"Contrato"**. Nesse caso, siga os passos 3 a 5.

**Causa**

O regime previdenciário do funcionário no cadastro estava divergente do informado no portal do eSocial. Isso ocorre com frequência quando a admissão foi enviada por outro sistema e, ao cadastrar o funcionário no Sankhya, o campo **"Regime Previdenciário do Funcionário"** não foi preenchido corretamente. Sem o regime correto, o evento S-1200 é gerado de forma inconsistente com o leiaute, e o eSocial exige o grupo **"Grau de Exposição a Agentes Nocivos"**.
