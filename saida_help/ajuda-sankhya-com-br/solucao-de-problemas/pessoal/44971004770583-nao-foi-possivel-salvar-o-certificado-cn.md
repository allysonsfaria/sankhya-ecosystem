---
id: "44971004770583"
titulo: "Não foi possível salvar o certificado: CNPJ/CPF atual é diferente do existente no arquivo certificado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971004770583-N%C3%A3o-foi-poss%C3%ADvel-salvar-o-certificado-CNPJ-CPF-atual-%C3%A9-diferente-do-existente-no-arquivo-certificado"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T20:00:04Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Não foi possível salvar o certificado: CNPJ/CPF atual é diferente do existente no arquivo certificado

**Mensagem**

Não foi possível salvar o certificado: CNPJ/CPF atual é diferente do existente no arquivo certificado.

**Situação**

A mensagem aparece ao **cadastrar um novo certificado digital** no **SaneSocial** (Console eSocial). O sistema impede o salvamento, e, sem o certificado configurado, não é possível gerar os eventos do eSocial para o fechamento da folha.

**Solução**

**(1)** Abra o arquivo do certificado digital e **confira o CNPJ ao qual ele está vinculado**. Compare com o CNPJ da matriz da empresa.

**(2)** Acesse o cadastro do certificado no **SaneSocial** e, no campo de CNPJ/CPF, **informe o número exatamente como consta no certificado digital**, mesmo que seja diferente do CNPJ da matriz.

**(3)** Salve o cadastro e confirme que o sistema **não apresenta mais a mensagem de erro**.

**(4)** Acesse a **Central do eSocial** (Pessoal+ » Rotinas Folha » Central do eSocial) e realize a geração dos eventos para prosseguir com o fechamento da folha.

Se o erro persistir, confira também se o certificado está **ativo e dentro da validade** e se a senha utilizada é a **senha atual** fornecida pela Autoridade Certificadora, atentando-se a espaços em branco e à diferença entre maiúsculas e minúsculas.

**Causa**

O **SaneSocial valida** o CNPJ/CPF informado no cadastro com o CNPJ/CPF vinculado ao arquivo do certificado digital. Neste caso, o cadastro estava com o CNPJ da matriz (final **/0001**), mas o certificado estava vinculado ao CNPJ de outro estabelecimento da mesma empresa (final **/0002**). Por causa dessa divergência, o sistema recusou o salvamento.
