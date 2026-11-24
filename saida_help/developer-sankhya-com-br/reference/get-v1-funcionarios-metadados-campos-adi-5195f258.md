---
id: "https://developer.sankhya.com.br/reference/get_v1-funcionarios-metadados-campos-adicionais"
titulo: "Listar metadados dos campos adicionais disponíveis para a Requisição de Admissão"
url: "https://developer.sankhya.com.br/reference/get_v1-funcionarios-metadados-campos-adicionais"
trilha: "Reference > Get_V1 Funcionarios Metadados Campos Adicionais"
---

# Listar metadados dos campos adicionais disponíveis para a Requisição de Admissão

get

https://api.sankhya.com.br/v1/funcionarios/metadados-campos-adicionais

Este endpoint retorna o catálogo de campos adicionais (personalizados) cadastrados na entidade Funcionário e válidos para uso na Requisição de Admissão — nome, tipo de dado, obrigatoriedade, tamanho máximo e opções válidas (para campos de lista). Use este endpoint para descobrir programaticamente quais campos podem ser enviados no array `camposAdicionais` do endpoint `POST /v2/funcionarios/admissao`, e em qual formato, sem precisar consultar manualmente o Dicionário de Dados.

Apenas campos ativos e com prefixo `AD_` são retornados. Campos dos tipos Hora, Binário e Texto Longo (CLOB) — incluindo as variações Arquivo, Múltiplo Arquivo e Texto com Formatação HTML — não são suportados no fluxo de admissão e não aparecem na resposta.

Caso o cliente não possua nenhum campo adicional cadastrado, a resposta é `200` com `camposAdicionais` vazio e `totalCampos` igual a `0`.

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

#

#

Updated 3 months ago

---

Did this page help you?
