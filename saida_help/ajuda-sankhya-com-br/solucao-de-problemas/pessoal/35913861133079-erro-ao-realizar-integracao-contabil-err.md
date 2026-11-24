---
id: "35913861133079"
titulo: "Erro ao realizar integração contábil - (Erro no método 'criarResumo' Motivo: null)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/35913861133079-Erro-ao-realizar-integra%C3%A7%C3%A3o-cont%C3%A1bil-Erro-no-m%C3%A9todo-criarResumo-Motivo-null"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-04T22:37:05Z"
rotulos: ["Carga Horária", "Integração Contábil", "Configuração Funcionários", "Pessoal+", "Erro", "HORASSEM", "CODCARGAHOR", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Erro ao realizar integração contábil - (Erro no método 'criarResumo' Motivo: null)

**MENSAGEM:**

Ao tentar gerar a integração contábil é exibida a seguinte mensagem de erro:

Falha Erro no método 'criarResumo' Motivo: null

**SOLUÇÃO:**

Para resolver o problema, realize os seguintes procedimentos:

**(1)** Identifique os tipos de folhas que está ocorrendo o erro para filtrar os funcionários.

**(2)** Em seguida acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionário).

**(3)** Confira os campos Qtd Horas Semanais e Carga horária.

Esses campos devem estar **preenchidos** para que **não apresente erro na** **"Integração Contábil"**.

**IMPORTANTE:**

Caso o campo **"Qtd Horas Semanais"** esteja **em branco** para algum funcionário, **preencha-o com o valor 0**. E no caso da **Carga Horária** caso não esteja preenchido realize o preenchimento através da aba Histórico da Carga Horárria.

Para funcionários **intermitentes**, que não possuem horas fixas, utilize o valor **0** no campo de carga horária.

**(4)**Após ajustar os campos mencionado execute novamente a rotina da integração contábil.
