---
id: "45117756992535"
titulo: "Como restringir por empresa os colaboradores exibidos na tela Configuração Funcionários para usuários de um Grupo de Decisores"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45117756992535-Como-restringir-por-empresa-os-colaboradores-exibidos-na-tela-Configura%C3%A7%C3%A3o-Funcion%C3%A1rios-para-usu%C3%A1rios-de-um-Grupo-de-Decisores"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T13:22:42Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Como restringir por empresa os colaboradores exibidos na tela Configuração Funcionários para usuários de um Grupo de Decisores

Como limitar as empresas que o usuário consulta na tela **"Configuração Funcionários"**, mesmo com o Grupo de Decisores configurado?

A restrição por empresa feita no **Grupo de Decisores** não é aplicada na tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários). Para que o usuário veja apenas os colaboradores de determinadas empresas nessa tela, **configure uma regra na Central de Certificações (**Comercial » Avançado » Certificações » Central de Certificações) e vincule-a ao usuário.

### Por que o Grupo de Decisores não restringe essa tela?

A tela **"Configuração Funcionários"** não foi desenvolvida com a componentização do módulo Pessoal+. Ela mantém o padrão do Sankhya Om, por isso a forma de acesso é diferente da das demais telas do módulo.

As telas do Pessoal+ respeitam as empresas vinculadas ao grupo no card **"Grupo de Decisores"** do **"Painel de Configurações"** (Pessoal+ » Configurações » Painel de Configurações). Já a **"Configuração Funcionários"** pode exibir colaboradores de outras empresas, ainda que o usuário esteja em um grupo vinculado a uma única empresa.

### Como configurar a restrição por empresa

**(1)** Acesse a tela **"Central de Certificações"** (Comercial » Avançado » Certificações » Central de Certificações) e crie uma nova regra.

**(2)** Informe a descrição da regra, por exemplo, **"Regra Empresa 03"**, e preencha os campos abaixo. Em seguida, salve.

- **"Instância Principal"**: selecione **EMPRESA**.
- **"Permissão"**: selecione **PERMITIDO**.

**(3)** Na grade inferior da mesma tela, inclua as **empresas** que o usuário poderá consultar.

**(4)** Acesse a tela **"Usuários"** (Configurações » Cadastros » Usuários), localize o usuário e abra a aba **"Validações"**. Inclua a regra criada e salve.

**(5)** Se necessário, peça que o usuário saia e entre novamente no sistema. Depois, acesse a tela **"Configuração Funcionários"** e confira se apenas os colaboradores das empresas permitidas são exibidos.

### Observações importantes

- **Mantenha o vínculo do usuário ao Grupo de Decisores.** Ele continua controlando as empresas e as telas do Pessoal+ liberadas ao usuário.
- **Repita o procedimento para cada usuário** que precise de segregação por empresa, como as equipes de RH e DP separadas por empresa.
- **Cadastre na regra somente as empresas que o usuário pode consultar**, com a permissão **PERMITIDO**.
