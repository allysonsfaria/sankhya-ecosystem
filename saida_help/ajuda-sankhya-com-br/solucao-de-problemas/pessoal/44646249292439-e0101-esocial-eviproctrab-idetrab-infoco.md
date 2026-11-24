---
id: "44646249292439"
titulo: "E0101 [eSocial/eviProcTrab/ideTrab/infoContr/ideEstab/infoVIr/indReperc]"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646249292439-E0101-eSocial-eviProcTrab-ideTrab-infoContr-ideEstab-infoVIr-indReperc"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T20:35:18Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# E0101 [eSocial/eviProcTrab/ideTrab/infoContr/ideEstab/infoVIr/indReperc]

**Mensagem**

E0101 [eSocial/eviProcTrab/ideTrab/infoContr/ideEstab/infoVIr/indReperc]

**Situação**

A mensagem é apresentada ao enviar o **processo trabalhista** (evento **S-2500**) para o eSocial.

**Solução**

**(1)** Na tela **"Acompanhamento"**, leia a mensagem de erro completa. Ela pode trazer o caminho do campo vazio.

**(2)** Acesse o cadastro do processo trabalhista (Pessoal+ » Rotinas Folha » Processo Trabalhista) e localize o processo que apresentou o erro.

**(3)** Preencha o campo **"Indicativo de repercussão do processo trabalhista"** e salve o registro.

**(4)** Acesse a **"Central do eSocial"** e gere novamente o evento **S-2500** do processo trabalhista.

**(5)** Transmita o evento ao eSocial e confira na tela **"Acompanhamento"** se ele foi recepcionado com sucesso.

Se o erro persistir, verifique se a mensagem completa aponta outro campo vazio. Para conferir os campos exigidos no evento, consulte o leiaute **evtProcTrab** na documentação técnica do eSocial (leiautes v1.3).

**Causa**

O campo **"Indicativo de repercussão do processo trabalhista"** não estava preenchido. Sem essa informação, o eSocial identifica um elemento obrigatório vazio no evento **S-2500** e retorna o erro **E0101**.
