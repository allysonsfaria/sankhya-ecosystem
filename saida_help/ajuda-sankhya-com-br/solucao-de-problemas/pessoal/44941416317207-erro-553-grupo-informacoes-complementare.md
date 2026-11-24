---
id: "44941416317207"
titulo: "Erro 553 - Grupo 'Informações complementares de identificação do trabalhador' não deve ser preenchido. Elemento: /eSocial/evtRemun/ideTrabalhador []"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941416317207-Erro-553-Grupo-Informa%C3%A7%C3%B5es-complementares-de-identifica%C3%A7%C3%A3o-do-trabalhador-n%C3%A3o-deve-ser-preenchido-Elemento-eSocial-evtRemun-ideTrabalhador"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-11T13:05:18Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 553 - Grupo 'Informações complementares de identificação do trabalhador' não deve ser preenchido. Elemento: /eSocial/evtRemun/ideTrabalhador []

**Mensagem**

Erro 553 - Grupo 'Informações complementares de identificação do trabalhador' não deve ser preenchido. Elemento: /eSocial/evtRemun/ideTrabalhador []

**Situação**

O erro aparece ao enviar o evento **S-1200** (Remuneração de Trabalhadores) de um trabalhador autônomo na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial). O eSocial rejeita o evento e a verificação do cadastro não mostra divergências aparentes. Nesse cenário, o trabalhador já está ativo no eSocial, mas o evento **S-2300** (Trabalhador Sem Vínculo de Emprego/Estatutário - Início) foi enviado por **outro sistema**, e por isso o recibo não consta no Sankhya.

**Solução**

**(1)** Acesse o **Portal do eSocial**, consulte o trabalhador autônomo e confirme que existe um recibo do evento **S-2300** enviado por outro sistema.

**(2)** Acesse a tela **"Configuração de Funcionários"** (Configurações » Cadastros » Pessoal » Configuração de Funcionários) e localize o cadastro do trabalhador.

**(3)** Verifique o campo **"Situação no eSocial"**. Se estiver como **"Não sujeito à admissão no eSocial"**, altere para **"Oficial: S-2200 / S-2300"**.

**(4)** Na **"Central do eSocial"**, gere o evento **S-2300** do trabalhador pelo Sankhya.

**(5)** Finalize o evento **S-2300** informando o **recibo já existente no eSocial**, em vez de transmiti-lo novamente.

**(6)** Envie novamente o evento **S-1200** e confirme que ele foi **recepcionado com sucesso** pelo eSocial.

**Causa**

O cadastro do trabalhador estava com o campo **"Situação no eSocial"** como **"Não sujeito à admissão no eSocial"**, embora ele já tivesse o evento **S-2300** transmitido por outro sistema. Como o Sankhya não tinha o recibo desse evento, o cadastro não refletia o vínculo existente no eSocial. Por isso, o **S-1200** foi enviado com o grupo "Informações complementares de identificação do trabalhador" no elemento **ideTrabalhador**, o que o leiaute não permite nesse caso.
