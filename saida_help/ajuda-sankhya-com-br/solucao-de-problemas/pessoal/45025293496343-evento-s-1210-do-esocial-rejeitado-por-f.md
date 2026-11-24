---
id: "45025293496343"
titulo: "Evento S-1210 do eSocial rejeitado por falta do grupo de plano de saúde, mesmo com o cadastro preenchido."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45025293496343-Evento-S-1210-do-eSocial-rejeitado-por-falta-do-grupo-de-plano-de-sa%C3%BAde-mesmo-com-o-cadastro-preenchido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-16T19:36:34Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Evento S-1210 do eSocial rejeitado por falta do grupo de plano de saúde, mesmo com o cadastro preenchido.

**Mensagem**

8 - Grupo 'Plano de saúde coletivo' deve ser preenchido. Verifique as condições de preenchimento no leiaute. Elemento: /eSocial/evtPgtos/ideBenef/infoIRComplem

**Situação**

O erro aparece ao enviar o evento **S-1210** (Pagamentos de Rendimentos do Trabalho) pela **"Central do eSocial"**. A validação informa que os grupos de **plano de saúde coletivo** e de **beneficiários da pensão alimentícia** devem ser preenchidos no elemento **infoIRComplem**, embora o cadastro do plano de saúde do funcionário esteja preenchido.

**Solução**

**(1)** Acesse **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários), localize o funcionário apontado no erro e abra a aba **"Plano de Saúde"**.

**(2)** Compare a **referência inicial** do cadastro do plano com a **referência da folha** em que o funcionário teve o desconto do plano de saúde.

- Exemplo: o cadastro está com referência inicial **01/10/2026**, mas o desconto ocorreu na referência **09/2026**.

**(3)** Se a referência inicial for **posterior** à referência do desconto, **exclua o cadastro** do plano de saúde e **refaça-o** com a referência inicial ajustada para a referência do desconto (no exemplo, **09/2026**).

**(4)** Acesse **"Liberar envio da folha para eSocial"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e libere novamente a folha dos funcionários corrigidos.

**(5)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), libere novamente os eventos para transmissão e envie o evento **S-1210**.

**Causa**

O cadastro do plano de saúde do funcionário foi feito com **referência inicial posterior** à referência em que ocorreu o desconto na folha. Por isso, o plano não cobre o período do desconto, e o evento S-1210 não traz o grupo de plano de saúde exigido pelo eSocial, embora o cadastro pareça correto.
