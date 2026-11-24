---
id: "45117640823831"
titulo: "Campos de transferência de empresa bloqueados no cadastro de funcionários: como liberar o preenchimento"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117640823831-Campos-de-transfer%C3%AAncia-de-empresa-bloqueados-no-cadastro-de-funcion%C3%A1rios-como-liberar-o-preenchimento"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-18T19:56:10Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Campos de transferência de empresa bloqueados no cadastro de funcionários: como liberar o preenchimento

Por que os campos de transferência de empresa ficam bloqueados no cadastro de funcionários transferidos em outro sistema?

Na tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários), a aba **"Transferência"** pode não permitir informar a **empresa anterior**, a **empresa de origem**, o **funcionário origem** e a **data da transferência**. Isso ocorre com funcionários transferidos antes da implantação, em um sistema anterior. Nesse cenário, o bloqueio pode impedir o processamento de rotinas que dependem desses dados, como a importação do crédito do trabalhador (empréstimos).

O bloqueio acontece porque o parâmetro **"FPEDITABAAFAST"** está **desligado**. Com ele desligado, os campos de transferência ficam bloqueados para edição. Ao **ativar o parâmetro**, os campos são liberados para ajuste.

### Como liberar os campos de transferência

Ative o parâmetro e, em seguida, preencha os dados de transferência no cadastro do funcionário.

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências). Se não tiver acesso a ela, solicite a liberação da permissão antes de continuar.

**(2)** Localize o parâmetro **"FPEDITABAAFAST"** e **ative-o**.

**(3)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e abra o cadastro do funcionário transferido.

**(4)** Na aba **"Transferência"**, informe os dados da transferência feita no sistema anterior:

- **"Data da Transferência"**
- **"Empresa de Origem"**
- **"Funcionário Origem"**

**(5)** Salve o cadastro e repita o processo para os demais funcionários na mesma situação.

**(6)** Com os dados preenchidos, refaça o processo que estava impactado, como a **importação do crédito do trabalhador**.
