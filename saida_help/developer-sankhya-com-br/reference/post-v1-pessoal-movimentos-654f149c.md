---
id: "https://developer.sankhya.com.br/reference/post_v1-pessoal-movimentos"
titulo: "Lançamento de movimentos em lote"
url: "https://developer.sankhya.com.br/reference/post_v1-pessoal-movimentos"
trilha: "Reference > Post_V1 Pessoal Movimentos"
---

# Lançamento de movimentos em lote

post

https://api.sankhya.com.br/v1/pessoal/movimentos

Lança uma lista de movimentos de folha (máximo de **100** por requisição). A operação é **tudo-ou-nada**: se qualquer item da lista for inválido, **nenhum** movimento é gravado e a resposta traz os erros agrupados por item.

Observações:

- A natureza/tipo do evento é obtida do cadastro da rubrica (não é informada na requisição).
- Regra condicional de valor x unidade: unidade `V` exige `valor`; unidades `D`, `H` e `Q` exigem `indice` (e não devem trazer o outro campo).
- A referência do lançamento deve respeitar a referência em aberto da empresa e não pode ter folha já calculada para o tipo correspondente.

Versão mínima do módulo pessoal: **5.136.0**

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

#

401

Não autorizado.

403

Acesso proibido.

404

Recurso não encontrado.

500

Erro interno do servidor.

501

Não implementado.

502

Erro de gateway.

503

Serviço indisponível.

504

Tempo limite excedido.

Updated 18 days ago

---

Did this page help you?
