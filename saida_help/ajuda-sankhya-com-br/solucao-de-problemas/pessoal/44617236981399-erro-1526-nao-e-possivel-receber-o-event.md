---
id: "44617236981399"
titulo: "Erro 1526 -  Não é possível receber o evento."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617236981399-Erro-1526-N%C3%A3o-%C3%A9-poss%C3%ADvel-receber-o-evento"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T13:57:06Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 1526 -  Não é possível receber o evento.

**Mensagem**

Erro 1526 -  Não é possível receber o evento.

**Situação**

Ao enviar o evento **S-2200** (Cadastramento Inicial do Vínculo e Admissão/Ingresso de Trabalhador) ao eSocial, o evento é rejeitado com o erro **1526**. O trabalhador já tem um **registro preliminar** (evento **S-2190**) para o mesmo contrato de trabalho (CPF + matrícula), e as informações do S-2200 divergem desse registro.

A ação sugerida pelo eSocial para o erro é validar os itens abaixo quando existe um S-2190 para o mesmo contrato e o campo `indRetif` do S-2200 é igual a **1**:

- Os campos `codCateg` e `natAtividade` do S-2190 devem ser idênticos aos do S-2200.
- O campo `dtAdm` do S-2190 deve ser idêntico ao do S-2200.
- O campo `tpRegTrab` deve ser igual a **1**, e o campo `tpRegPrev` deve ser igual a **1** ou **3**.

**Solução**

**(1)** Acesse o **portal do eSocial** e consulte o **registro preliminar** do trabalhador, que corresponde ao evento **S-2190**.

**(2)** Compare as informações do registro preliminar com o cadastro do funcionário no sistema (Pessoal+ » Cadastros » Configuração Funcionários). Verifique principalmente:

- **Natureza da atividade**;
- **Categoria do trabalhador**;
- **Data de admissão**;
- **Tipo de regime trabalhista** e **tipo de regime previdenciário**

**(3)** Ajuste no sistema a informação divergente, deixando-a **idêntica ao registro preliminar**. Por exemplo, se o registro preliminar foi cadastrado no portal com natureza da atividade **Urbano**, altere o cadastro do funcionário de **Rural** para **Urbano**.

**(4)** **Gere novamente** o evento **S-2200** e faça o envio ao eSocial. Confira se o evento foi **recepcionado com sucesso**.

**Causa**

O eSocial exige que os dados do **S-2200** sejam idênticos aos do **registro preliminar (S-2190)** do mesmo contrato de trabalho. No caso analisado, o registro preliminar foi cadastrado manualmente no portal com a **natureza da atividade Urbano**, e o cadastro no sistema estava como **Rural**. Por causa dessa divergência, o evento não era recepcionado.
