---
id: "45295256217367"
titulo: "Erro 1921 - Rubrica inválida. Rubricas de eConsignado não podem ser utilizadas no grupo de Períodos Anteriores."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295256217367-Erro-1921-Rubrica-inv%C3%A1lida-Rubricas-de-eConsignado-n%C3%A3o-podem-ser-utilizadas-no-grupo-de-Per%C3%ADodos-Anteriores"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-27T17:12:05Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 1921 - Rubrica inválida. Rubricas de eConsignado não podem ser utilizadas no grupo de Períodos Anteriores.

**Mensagem**

Erro 1921 - Rubrica inválida. Rubricas de eConsignado não podem ser utilizadas no grupo de Períodos Anteriores. Elemento: /eSocial/evtRemun/dmDev/infoPerAnt/ideADC/idePeriodo[3]/ideEstabLot/remunPerAnt/itensRemun[2]/codRubr

**Situação**

Ao enviar o evento **S-1200** (Remuneração do trabalhador) de uma **rescisão complementar** referente ao **reajuste de dissídio de meses anteriores**, o eSocial rejeita o envio com o erro **1921**. A folha calculada é do tipo **Dissídio**. Por isso, os valores sobem ao eSocial pelo S-1200. Nessa folha, consta **desconto de e-consignado (Cred Trabalhador)**.

**Solução**

**(1)** Verifique se a folha de rescisão complementar gerou desconto de Cred Trabalhador.

**(2)** Acesse o evento de desconto de Cred Trabalhador e abra a aba **"Avançado"** (Pessoal+ » Cadastros » Eventos).

**(3)** Verifique o campo **"Tem seus valores recalculados"**. Se estiver marcado, **desmarque-o**.

**(4)** **Recalcule a folha** para que o desconto de e-consignado seja desconsiderado.

**(5)** **Reenvie o S-1200** ao eSocial e confirme que o evento foi recepcionado com sucesso. A remuneração deve subir com o tipo de folha **"O - Dissídio"**.

A folha de dissídio gera no XML do eSocial o grupo `infoPerAnt` (Informações de Períodos Anteriores), usado apenas para relatar diferenças salariais retroativas. O eSocial **proíbe** rubricas de eConsignado (empréstimos) nesse grupo, pois esses descontos só podem transitar na folha normal do mês vigente, nunca como ajuste ou diferença retroativa. Como o desconto de Cred Trabalhador foi incluído na folha de dissídio, o eSocial rejeitou o S-1200 com o erro 1921.
