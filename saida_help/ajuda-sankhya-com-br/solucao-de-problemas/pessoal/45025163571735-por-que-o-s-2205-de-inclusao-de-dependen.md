---
id: "45025163571735"
titulo: "Por que o S-2205 de inclusão de dependente apresenta erro na descrição da dependência mesmo com o campo preenchido?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45025163571735-Por-que-o-S-2205-de-inclus%C3%A3o-de-dependente-apresenta-erro-na-descri%C3%A7%C3%A3o-da-depend%C3%AAncia-mesmo-com-o-campo-preenchido"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T12:25:41Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Por que o S-2205 de inclusão de dependente apresenta erro na descrição da dependência mesmo com o campo preenchido?

O que fazer quando o eSocial rejeita o S-2205 por inconsistência na descrição da dependência?

O erro acontece quando o preenchimento do campo **"Descrição da Dependência"** não respeita o **grau de parentesco** do dependente, conforme as regras do leiaute do eSocial:

- Dependente com grau de parentesco **"Outros"**: o campo **"Descrição da Dependência"** é **obrigatório**.
- Dependente com os demais graus, como **"Filho(a)"**: o campo **"Descrição da Dependência"** **não deve ser preenchido**.

Além disso, a inconsistência pode estar em **qualquer dependente** do cadastro do funcionário, e não apenas no que está sendo incluído. Por isso, o campo pode parecer preenchido corretamente e o evento continuar com erro. Na **"Central do eSocial"**, o evento **"evtAltCadastral"** pode retornar a mensagem **"Campo de preenchimento obrigatório: Descrição da dependência"**, com o elemento `/eSocial/evtAltCadastral/alteracao/dadosTrabalhador/dependente/descrDep [null]`. Esse retorno ocorre, por exemplo, quando um dependente com grau de parentesco **"Outros"** está sem a descrição da dependência preenchida.

### Como corrigir o cadastro dos dependentes

Ajuste o cadastro para atender às regras do leiaute e reenvie o evento.

**(1)** Acesse **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o funcionário.

**(2)** Abra a aba **"Dependentes"** e revise **todos** os dependentes cadastrados, não somente o recém-incluído.

**(3)** Confira o grau de parentesco de cada dependente e ajuste o campo **"Descrição da Dependência"**:

- Para o grau **"Outros"**, preencha a descrição da dependência.
- Para os demais graus, como **"Filho(a)"**, deixe o campo em branco.

**(4)** Salve as alterações.

**(5)** Acesse a **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), localize o evento **S-2205** do funcionário e envie-o ao eSocial.

**(6)** Valide se o evento foi **recepcionado com sucesso**.

### Impacto no envio do S-1210

O S-1210 do funcionário depende de o dependente estar cadastrado no eSocial.

Enquanto o S-2205 estiver com erro, o dependente não é registrado no eSocial, e o evento **S-1210** do mesmo funcionário também pode ser impactado. Depois que o **S-2205** for recepcionado com sucesso, gere e envie novamente o **S-1210**.

Verifique também se a **data de vigência** da alteração cadastral é igual ou anterior à referência do **S-1210**.
