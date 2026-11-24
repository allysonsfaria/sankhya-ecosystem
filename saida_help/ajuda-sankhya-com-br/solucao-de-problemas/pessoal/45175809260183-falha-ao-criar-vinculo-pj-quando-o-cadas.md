---
id: "45175809260183"
titulo: "Falha ao criar vínculo PJ quando o cadastro do usuário está sem empresa informada"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175809260183-Falha-ao-criar-v%C3%ADnculo-PJ-quando-o-cadastro-do-usu%C3%A1rio-est%C3%A1-sem-empresa-informada"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T13:46:02Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Falha ao criar vínculo PJ quando o cadastro do usuário está sem empresa informada

Por que o sistema não cria o vínculo PJ quando o usuário está sem empresa no cadastro?

O vínculo PJ é feito sobre um usuário já existente, por isso o cadastro dele precisa estar completo. Se o campo **"Empresa"** do usuário estiver vazio na tela **"Usuários"** (INSERIR CAMINHO DA TELA), o sistema apresenta uma mensagem de falha ao criar o vínculo e o cadastro não é salvo.

### Como resolver

Informe a empresa no cadastro do usuário e também na rotina de vínculo PJ.

**(1)** Acesse a tela **"Usuários"** (Configurações » Controle de Acesso » Usuários) e localize o usuário que será vinculado como PJ.

**(2)** Preencha o campo **"Empresa"** no cadastro do usuário e salve.

**(3)** Acesse a rotina **"Vínculo PJ"** (Pessoal+ » Cadastros » VinculoPJ) e informe a **empresa** também nela.

**(4)** Salve o vínculo. Com a empresa informada nos dois cadastros, o sistema salva o vínculo PJ com sucesso.

Antes de cadastrar um PJ na rotina de vínculo, **crie o usuário** dele e preencha os campos obrigatórios, incluindo a empresa.
