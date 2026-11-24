---
id: "44763763866775"
titulo: "Erro no envio do S-2200 com inscrição temporária (E0101 - Elemento obrigatório vazio e E0104 - O valor '0' não é válido)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44763763866775-Erro-no-envio-do-S-2200-com-inscri%C3%A7%C3%A3o-tempor%C3%A1ria-E0101-Elemento-obrigat%C3%B3rio-vazio-e-E0104-O-valor-0-n%C3%A3o-%C3%A9-v%C3%A1lido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-04T23:36:53Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro no envio do S-2200 com inscrição temporária (E0101 - Elemento obrigatório vazio e E0104 - O valor '0' não é válido)

**Mensagem**

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoRegimeTrab/infoCeletista/trabTemporario/justContr]

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoRegimeTrab/infoCeletista/trabTemporario/hipLeg]

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoRegimeTrab/infoCeletista/trabTemporario/ideEstabVinc/tpInsc]

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoRegimeTrab/infoCeletista/trabTemporario/ideEstabVinc/nrInsc]

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoContrato/localTrabalho/localTempDom/codMunic]

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtAdmissao/vinculo/infoContrato/localTrabalho/localTempDom/cep]

E0104 - O valor '0' não é válido para este elemento. Verifique os dados na origem. [^([A-Z]{2})$] [eSocial/evtAdmissao/vinculo/infoContrato/localTrabalho/localTempDom/uf]

**Situação**

Ao enviar o evento **S-2200** (Cadastramento Inicial do Vínculo e Admissão/Ingresso de Trabalhador) de um funcionário cadastrado com **inscrição temporária**, o eSocial rejeita o envio com os erros **E0101** e **E0104**. Os erros apontam elementos vazios ou inválidos nos grupos **"trabTemporario"** e **"localTempDom"**.

**Solução**

**(1)** Acesse o cadastro de funcionários, na tela **"Configuração Funcionários"** (Configurações » Cadastros » Pessoal » Configuração Funcionários), e localize o funcionário rejeitado.

**(2)** Confira se o funcionário está com a categoria **106 - Trabalhador temporário** e se a inscrição temporária informada é o **mesmo CNPJ da empresa** em que ele será admitido.

**(3)** Se o CNPJ for o mesmo, altere a categoria do funcionário para **101** e o vínculo para **contrato por prazo determinado**.

**(4)** Salve as alterações no cadastro do funcionário.

**(5)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), gere novamente o evento **S-2200** e envie-o ao eSocial.

Com a categoria e o vínculo ajustados, o evento é recepcionado com sucesso.

**Causa**

O funcionário foi cadastrado com a categoria **106 - Trabalhador temporário** e com inscrição temporária igual ao **CNPJ da própria empresa**. Nesse cenário, o eSocial não aceita o envio, pois o funcionário prestará serviços à própria empresa. A categoria **106** deve ser usada **apenas quando o funcionário prestar serviços a outro tomador**. Quando a prestação é para a própria empresa, o cadastro correto é a categoria **101** com contrato por prazo determinado.
