---
id: "https://developer.sankhya.com.br/reference/post_authenticate"
titulo: "Autenticação com OAuth 2.0 (Client Credentials)"
url: "https://developer.sankhya.com.br/reference/post_authenticate"
trilha: "Reference > Post_Authenticate"
---

# Autenticação com OAuth 2.0 (Client Credentials)

post

https://api.sankhya.com.br/authenticate

Este serviço implementa o fluxo **OAuth 2.0 Client Credentials**, com uso adicional do cabeçalho `X-Token`. Ele substitui o modelo antigo baseado em **appkey + token** e oferece maior segurança e flexibilidade, permitindo autenticação em todo o ecossistema de softwares do Grupo Sankhya.

[Clique aqui para ver como criar um novo componente de integração](https://developer.sankhya.com.br/docs/portal-do-desenvolvedor).

Gera um access token JWT para autenticação em APIs do ecossistema Sankhya.
É necessário enviar:

- `client_id` e `client_secret` fornecidos na Área do Desenvolvedor
- `X-Token` obtido na tela **Configurações Gateway** do Sankhya Om (ou de outros sistemas do grupo)

Recent Requests

Log in to see full request history

| Time | Status | User Agent |  |
| --- | --- | --- | --- |
| Retrieving recent requests… | | | |

Loading…

Responses

#

400

Requisição inválida (parâmetros ausentes ou incorretos)

401

Credenciais inválidas (client\_id, client\_secret ou X-Token inválido)

500

Erro interno no servidor de autenticação

Updated 6 months ago

---

Did this page help you?
