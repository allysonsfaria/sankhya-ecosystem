---
id: "44793279566999"
titulo: "Pessoal + - Erro E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtTSVInicio/trabalhador/trablmig/conding]"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793279566999-Pessoal-Erro-E0101-Elemento-obrigat%C3%B3rio-vazio-Reveja-o-manual-ou-a-Documenta%C3%A7%C3%A3o-do-sistema-eSocial-evtTSVInicio-trabalhador-trablmig-conding"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-09T20:35:17Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Pessoal + - Erro E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtTSVInicio/trabalhador/trablmig/conding]

**Mensagem**

E0101 - Elemento obrigatório vazio. Reveja o manual ou a Documentação do sistema. [eSocial/evtTSVInicio/trabalhador/trablmig/conding]

**Situação**

Ao enviar o evento **S-2300** (Trabalhador Sem Vínculo de Emprego/Estatutário - Início) de um colaborador **estrangeiro**, o eSocial rejeita o envio e retorna o erro **E0101**. A mensagem aponta o grupo **"trablmig"** (trabalhador imigrante) como o local do elemento vazio.

**Solução**

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o colaborador estrangeiro que apresentou o erro.

**(2)** Abra a aba **"Estrangeiro"** e preencha **todos os dados** indicados nela.

- Confira, em especial, os campos **"Tempo de Residência do Trabalhador Imigrante"** e **"Condição de Ingresso do Trabalhador Imigrante"**, exigidos pelo eSocial para trabalhadores imigrantes.
- Se você ainda não tem essas informações, solicite-as ao colaborador antes de prosseguir.

**(3)** **Salve** as alterações feitas no cadastro do colaborador.

**(4)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e gere novamente o evento **S-2300** do colaborador.

**(5)** Envie o evento ao eSocial e confirme que ele foi recepcionado sem erros.

**Causa**

O erro ocorre porque os dados da aba **"Estrangeiro"** do cadastro do colaborador não estão preenchidos. O eSocial exige informações específicas para trabalhadores estrangeiros. Sem elas, o evento S-2300 é enviado com o elemento obrigatório vazio e o eSocial retorna o erro **E0101**.
