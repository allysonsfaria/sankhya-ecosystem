---
id: "45147397672983"
titulo: "Erro 176 - A data de nascimento do trabalhador está divergente da base da Receita Federal"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147397672983-Erro-176-A-data-de-nascimento-do-trabalhador-est%C3%A1-divergente-da-base-da-Receita-Federal"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T12:24:24Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro 176 - A data de nascimento do trabalhador está divergente da base da Receita Federal

**Mensagem**

Erro 176 - A data de nascimento do trabalhador está divergente da base da Receita Federal. Verifique se os dados foram digitados corretamente ou oriente o trabalhador para procurar uma unidade conveniada da Receita Federal para atualizar os dados. Elemento: /eSocial/evtAdmissao/trabalhador/nascimento/dtNascto

**Situação**

Ao enviar o evento **"S-2200"** (Cadastramento Inicial do Vínculo e Admissão/Ingresso de Trabalhador) ao eSocial, o evento é rejeitado com o erro **176**. O elemento apontado na mensagem é **"dtNascto"**, que corresponde à data de nascimento informada no cadastro do trabalhador.

**Solução**

**(1)** Confira a **data de nascimento** do trabalhador no cadastro do funcionário e verifique se ela foi digitada corretamente, comparando-a com os documentos do trabalhador.

**(2)** Corrija o campo **"Data de Nascimento"** diretamente no cadastro do funcionário, de modo que fique idêntica à registrada na base da Receita Federal.

**(3)** Salve o cadastro, gere novamente o evento **"S-2200"** e reenvie-o ao eSocial.

**(4)** Caso a data do cadastro já esteja correta, oriente o trabalhador a procurar uma unidade conveniada da Receita Federal para atualizar os dados na base da Receita, conforme orienta a própria mensagem de erro.

⚠️ **Atenção:** se o **"S-2200"** já tiver sido enviado e aceito pelo eSocial, o sistema bloqueia a alteração da data de nascimento e exibe a mensagem **[PES\_E01764]**. Nesse caso, consulte o artigo sobre esse erro para seguir o procedimento específico de exclusão e reenvio dos eventos.

**Causa**

O erro ocorre porque a **data de nascimento** informada no evento **"S-2200"** está divergente da registrada na base da Receita Federal.
