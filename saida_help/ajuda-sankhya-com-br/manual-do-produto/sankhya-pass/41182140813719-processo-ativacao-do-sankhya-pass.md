---
id: "41182140813719"
titulo: "Processo Ativação do Sankhya Pass"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass"
trilha: "Manual do Produto > Comece por aqui > Sankhya Pass"
atualizado_em: "2026-11-30T14:40:54Z"
rotulos: ["Produtos", "Configuração", "Segurança", "Sankhya ID", "Central de Projetos"]
---

# Processo Ativação do Sankhya Pass

**Caminho de acesso:** [Portal do Cliente › Gestão de usuários](https://clientes.sankhya.com.br/gestao-de-usuarios)

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#oque)
- [Quem faz cada parte](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#quem)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#antes)
- [Etapas da ativação](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#etapas)
- [Administradores do Sankhya Pass](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#administradores)

## O que é e para que serve

O **Sankhya Pass** é o login único dos produtos Sankhya: com uma conta, cada pessoa da sua empresa entra em todos os produtos integrados aos quais tem permissão. Este processo mostra como ativar o Sankhya Pass na sua empresa: preparar o ambiente, indicar o administrador e liberar os demais usuários. Ele não cobre a criação do ambiente **Sankhya Om** nem a gestão de permissões do dia a dia.

![Tela de login do Sankhya Pass, só com o campo E-mail preenchido com um e-mail fictício e o botão Próximo](https://ajuda.sankhya.com.br/hc/article_attachments/45411155699351)

Tela de login do Sankhya Pass. Captura: 11/2026

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#sumario)

## Quem faz cada parte

A ativação envolve três papéis.

| Quem | O que faz |
| --- | --- |
| Sua empresa | Prepara o ambiente e indica quem será o administrador do Sankhya Pass |
| Sankhya, pelo seu gerente de relacionamento (GR) | Cadastra o administrador indicado. Se o seu Sankhya Om roda fora da skCloud, libera antes o login com o Sankhya Pass no seu ambiente |
| Administrador do Sankhya Pass | Ativa o próprio acesso e cadastra os demais usuários no Portal do Cliente |

Você não precisa abrir chamado para ativar o Sankhya Pass. Fale direto com o seu GR.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#sumario)

## Antes de começar

Confira estes pontos antes de falar com o seu GR.

### No ambiente Sankhya Om

- O endereço do ambiente começa com `https://`.
- De preferência, o ambiente está acessível pela internet.
- **Versão do Sankhya Om:** mantenha o Sankhya Om na atualização mais recente. Ela traz as correções de segurança mais novas. O Sankhya Pass funciona a partir da `4.35b814` (na versão 4.35) ou da `4.36b78` (na versão 4.36).
- As pessoas vão usar Google Chrome, Microsoft Edge, Safari ou Mozilla Firefox.

| **⚠️ Atenção**  Se o ambiente não estiver acessível pela internet, libere a gravação de cookies pelo Sankhya Pass. Regras de segurança e de proxy podem exigir outros ajustes. |
| --- |

### No Cadastro de Usuários do Sankhya Om

- Cada pessoa que vai usar o Sankhya Pass tem usuário no Sankhya Om, com o campo **E-mail** preenchido com o e-mail corporativo oficial.

### Do administrador

Defina quem será o administrador. Quem faz o cadastro é o seu Gerente de Relacionamento (GR). Para enviar a ele, tenha em mãos o nome, o sobrenome, o documento (CPF ou passaporte) e o e-mail dessa pessoa.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#sumario)

## Etapas da ativação

São cinco etapas. A primeira depende de onde o seu Sankhya Om roda. Os dois caminhos se juntam na etapa 2. Daí em diante, o processo é o mesmo para todo cliente.

| Etapa | Quem faz | O que acontece |
| --- | --- | --- |
| 1. Prepare o ambiente | Você | Na skCloud, você abre um chamado para a Sankhya incluir o parâmetro de login, e a tela abre direto no Sankhya Pass. Em servidor próprio ou em outra nuvem, você envia a URL ao GR e aguarda a liberação |
| 2. Indique o administrador | Você | Você envia ao GR o nome, o documento e o e-mail da pessoa |
| 3. A Sankhya cadastra o administrador | GR | O GR cadastra na hora, e o e-mail sai sozinho |
| 4. O administrador ativa o acesso | Administrador | Clica no link do e-mail e cria a senha |
| 5. O administrador cadastra os usuários | Administrador | Cadastra no Portal do Cliente, e cada pessoa recebe um convite |

### 1. Prepare o ambiente

Siga o caminho que corresponde ao local onde o seu Sankhya Om roda.

#### Na skCloud, a nuvem da Sankhya

1. Abra um chamado para a Sankhya.
2. No chamado, solicite a inclusão do parâmetro `-Dpreferir.login.sankhya.pass=true` na inicialização do seu Sankhya Om.

Depois que o parâmetro é aplicado e o Sankhya Om é reiniciado, a tela de login passa a abrir direto no Sankhya Pass, sem o login anterior.

#### Em servidor próprio ou em outra nuvem

1. Envie ao seu GR a URL do seu Sankhya Om.
2. Aguarde a liberação da Sankhya.

A URL deve começar com `https://`. Com ela, a Sankhya libera o login com o Sankhya Pass no seu ambiente. Depois da liberação, a tela de login passa a mostrar o botão **Entrar com Sankhya Pass**. Se o parâmetro `-Dpreferir.login.sankhya.pass=true` for usado no seu ambiente, quem adiciona é a equipe de TI da sua empresa, no arquivo do standalone.

### 2. Indique o administrador ao seu GR

Pergunte ao seu GR se a sua empresa já tem administrador do Sankhya Pass. Se não tiver, envie a ele os dados de quem será o administrador.

### 3. A Sankhya cadastra o administrador

O GR confere se a sua empresa já tem administrador.

- Se já tiver, o GR informa quem é. Essa pessoa libera os demais usuários, e você segue para a etapa 5.
- Se não tiver, o GR cadastra a pessoa que você indicou.

**Prazo:** o GR cadastra o administrador na hora, e o e-mail chega em poucos minutos.

### 4. O administrador ativa o acesso

A pessoa indicada recebe um e-mail do Sankhya Pass. Ela clica no link e cria a senha. A partir daí, o acesso está ativo.

![E-mail do Sankhya Pass avisando que a pessoa recebeu o perfil de administrador, com o botão Acessar o Portal do Cliente…](https://ajuda.sankhya.com.br/hc/article_attachments/45411179501335)

E-mail que o administrador recebe. Captura: 11/2026

| **ℹ️ Nota**  Se o e-mail não chegar, confira a caixa de spam. Se ainda assim não estiver lá, peça o reenvio ao GR. |
| --- |

### 5. O administrador cadastra os usuários

1. O administrador acessa **Portal do Cliente › Gestão de usuários**.
2. Ele cadastra as pessoas da empresa que vão usar o Sankhya Pass, com o CPF ou o passaporte.

Cada pessoa recebe um convite por e-mail, ativa a conta e passa a entrar com o Sankhya Pass.

| **💡 Dica**  Libere em grupos pequenos primeiro. Confira se o primeiro grupo conseguiu entrar e corrija os problemas de cadastro antes de liberar a empresa toda. |
| --- |

**Como saber que deu certo:** as pessoas cadastradas entram no Sankhya Om com o Sankhya Pass.

Para saber mais, acesse [Perguntas frequentes — Sankhya Pass](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182646656279-Perguntas-frequentes-Sankhya-Pass).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#sumario)

## Administradores do Sankhya Pass

Recomendamos ter três administradores. Assim, se um sair de férias ou deixar a empresa, os acessos não param.

O primeiro administrador é cadastrado pela Sankhya. Depois disso, o próprio administrador pode tornar outras pessoas administradoras, sem precisar do GR. Ele faz isso no Portal do Cliente:

1. Acesse **Gestão de usuários**.
2. Busque a pessoa e clique no nome dela.
3. Em **Gestão de permissões**, no cartão **Portal do Cliente**, clique em **Editar**.
4. Marque **Administrador de usuários** (hoje, na tela, o nome ainda é **Administrador Geral**) e clique em **Salvar**.

Se você não souber quem é o administrador da sua empresa, fale com o seu GR. Ele consegue consultar e informar.

Se a sua empresa ficar sem nenhum administrador, fale com o seu GR.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/41182140813719-Processo-Ativa%C3%A7%C3%A3o-do-Sankhya-Pass#sumario)
