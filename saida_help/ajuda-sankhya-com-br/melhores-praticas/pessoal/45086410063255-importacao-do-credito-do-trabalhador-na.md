---
id: "45086410063255"
titulo: "Importação do Crédito do Trabalhador na rescisão não localiza o número do contrato no eSocial"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45086410063255-Importa%C3%A7%C3%A3o-do-Cr%C3%A9dito-do-Trabalhador-na-rescis%C3%A3o-n%C3%A3o-localiza-o-n%C3%BAmero-do-contrato-no-eSocial"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-17T19:51:38Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Importação do Crédito do Trabalhador na rescisão não localiza o número do contrato no eSocial

Por que o sistema não localiza o número do contrato ao importar o Crédito do Trabalhador na rescisão?

Durante a importação do **Crédito do Trabalhador** para a rescisão, o sistema pode não identificar o número do contrato no eSocial. Isso impede a recuperação automática das informações do consignado. Em geral, o problema ocorre quando o consignado **já foi importado** e o evento **S-2299** (Desligamento) **já foi enviado** ao eSocial em um processo anterior.

### Por que o número do contrato não é localizado

O consignado já foi importado e o S-2299 já foi enviado ao eSocial.

Quando o processo de **importação das informações**, **cálculo da rescisão** e **envio do S-2299** já foi concluído, o consignado já está vinculado à rescisão enviada ao eSocial. Uma nova tentativa de importação não encontra o número do contrato, e o sistema deixa de recuperar os dados do consignado.

### Como recalcular a rescisão sem nova importação

Recalcule a rescisão diretamente no sistema e mantenha o S-2299 enviado.

Se for necessário recalcular a rescisão, siga estes passos:

**(1)** **Não exclua** o evento **S-2299** que já foi enviado ao eSocial.

**(2)** **Recalcule a rescisão diretamente no sistema**, sem realizar uma nova importação do contrato.

Após o recálculo, o sistema gera a **retificação do S-2299** com os valores atualizados. Não é necessário importar o contrato novamente.
