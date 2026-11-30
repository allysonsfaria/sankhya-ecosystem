---
id: "45295231760023"
titulo: "Resumo da Folha com valor incorreto na Parte Empresa: departamentos sem registro fiscal"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295231760023-Resumo-da-Folha-com-valor-incorreto-na-Parte-Empresa-departamentos-sem-registro-fiscal"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-26T19:56:46Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Resumo da Folha com valor incorreto na Parte Empresa: departamentos sem registro fiscal

Por que a Parte Empresa do Resumo da Folha apresenta valor incorreto?

O **"Resumo da Folha"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas » Resumo da Folha) pode exibir um valor divergente na **Parte Empresa** quando o **registro fiscal** não está preenchido em todos os departamentos. Isso acontece quando a preferência **"TFPREGFISCAL"** está configurada para buscar o registro fiscal por **Empresa e Departamento**. Nesse caso, o problema está na parametrização dos departamentos, não no cálculo da folha.

### Por que o valor aparece incorreto

Com a preferência **"FPREGFISCAL"** configurada por **Empresa e Departamento**, o sistema busca o registro fiscal no cadastro de cada departamento. Se um departamento está sem o código do registro fiscal, o sistema não localiza as informações dele. Por isso, a **Parte Empresa** apresenta um valor diferente do esperado.

Em um caso analisado, dezenas de departamentos estavam sem o código do registro fiscal. Depois que o código correto foi informado, um novo resumo apresentou os valores corretamente.

### Como corrigir

Informe o registro fiscal correto nos departamentos sem essa informação e emita o resumo novamente.

**(1)** Na tela Preferências (Configurações » Avançado » Preferências), confirme se a preferência **"FPREGFISCAL"** está configurada para buscar o registro fiscal por **Empresa e Departamento**.

**(2)** Acesse o cadastro de **"Departamentos"** (Recrutamento e Seleção » Cadastros » Departamentos) e identifique os departamentos em que o código do registro fiscal não está preenchido.

**(3)** Informe, em cada departamento, o **código do registro fiscal correto** e salve o cadastro.
- Consulte os códigos disponíveis em **"Registro Fiscal"** (Pessoal+ » Cadastros » Registro Fiscal).

**(4)** Acesse o **"Resumo da Folha"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas » Resumo da Folha) e emita um novo resumo.

**(5)** Confira se o campo **"Parte Empresa"** apresenta o valor esperado.

### Revise todos os departamentos

Verifique **todos os departamentos** da empresa, não apenas os de um funcionário ou de uma área. Um único departamento sem registro fiscal pode alterar o valor da **Parte Empresa**.
