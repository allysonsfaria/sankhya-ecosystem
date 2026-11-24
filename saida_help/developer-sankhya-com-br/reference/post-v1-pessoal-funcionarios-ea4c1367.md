---
id: "https://developer.sankhya.com.br/reference/post_v1-pessoal-funcionarios"
titulo: "Cria um novo funcionário"
url: "https://developer.sankhya.com.br/reference/post_v1-pessoal-funcionarios"
trilha: "Reference > Post_V1 Pessoal Funcionarios"
---

# Cria um novo funcionário

post

https://api.sankhya.com.br/v1/pessoal/funcionarios

Cria um novo funcionário diretamente no SankhyaOM, sem necessidade de fluxo de requisição de admissão prévia.

O código do funcionário e a matrícula são gerados automaticamente por padrão. Para informar os valores manualmente, defina `gerarCodigoFuncionarioAutomatico: false` e/ou `gerarMatriculaAutomatica: false` e forneça os respectivos campos.

**Campos condicionalmente obrigatórios:**

- `contrato.fgts.tabelaOcorrencia` e `contrato.fgts.tabelaCategoria`: obrigatórios quando `contrato.fgts.optante = true`
- `contrato.periodoExperiencia.dataVencimento1` e `dataVencimento2`: obrigatórios quando `contrato.periodoExperiencia.dispensa = false`
- `naturezaAtividade`: obrigatório para categorias eSocial 401, 731, 734 e 738
- `codigoFuncionario`: obrigatório quando `gerarCodigoFuncionarioAutomatico = false`
- `matricula`: obrigatório quando `gerarMatriculaAutomatica = false`
- `contrato.codigoCidadeTrabalho` ou `contrato.codigoCidadeTrabalhoIbge`: é obrigatório informar pelo menos um
- `nascimento.codigoCidade` ou `nascimento.codigoCidadeIbge`: é obrigatório informar pelo menos um

**Limitações:**

- Não é permitido cadastrar funcionário com vínculo de aprendiz (categoria eSocial 103 ou vínculo 55 - Menor Aprendiz) por este endpoint.

**Versão mínima do módulo pessoal: 5.128.0**

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

#

500

Erro interno no servidor

Updated about 1 month ago

---

Did this page help you?
