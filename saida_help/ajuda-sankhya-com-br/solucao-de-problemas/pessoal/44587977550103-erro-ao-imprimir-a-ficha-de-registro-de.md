---
id: "44587977550103"
titulo: "Erro ao imprimir a Ficha de Registro de Funcionário (String index out of range: 12)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44587977550103-Erro-ao-imprimir-a-Ficha-de-Registro-de-Funcion%C3%A1rio-String-index-out-of-range-12"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-11T11:53:32Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao imprimir a Ficha de Registro de Funcionário (String index out of range: 12)

**Mensagem**

[CORE\_E02510] String index out of range: 12

**Situação**

Ao imprimir o relatório **"Ficha de Registro de Funcionário"** pela tela **"Parâmetros do Relatório"** Configurações » Avançado » Relatórios Formatados, o sistema apresenta a mensagem de erro e **não emite o documento**.

**Solução**

**(1)** Acesse a tela **"Configuração Funcionários"** Pessoal+ » Cadastros » Configuração Funcionários e localize o funcionário cuja ficha apresenta o erro.

**(2)** Consulte o campo **"Número do Título Eleitoral"** e confira a quantidade de dígitos informada.

**(3)** Corrija o número para que tenha **12 dígitos**, conforme o título de eleitor do funcionário.

- Se não for possível confirmar o número correto, **remova o conteúdo do campo** para validar que ele é a origem do erro.

**(4)** Salve o cadastro do funcionário.

**(5)** Imprima novamente o relatório **"Ficha de Registro de Funcionário"** e confirme que a emissão foi concluída.

**Causa**

O campo **"Número do Título Eleitoral"** do funcionário estava cadastrado com **11 dígitos**, mas o título de eleitor tem **12 dígitos**. O relatório formata esse campo considerando 12 posições. Ao tentar acessar uma posição que não existe no valor informado, ocorre o erro **"String index out of range: 12"**.
