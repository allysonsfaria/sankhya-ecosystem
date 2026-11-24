---
id: "https://developer.sankhya.com.br/reference/camada-de-autorização-para-api"
titulo: "Camada de autorização para API"
url: "https://developer.sankhya.com.br/reference/camada-de-autorização-para-api"
trilha: "Reference > Camada De Autorização Para Api"
---

# Camada de autorização para API

Com o objetivo de reforçar a segurança durante o processo de integração, foi implementada a camada de autorização para API, denominada Authorization Layer. Por meio dessa camada, o usuário responsável pelo Sankhya Om consegue definir o acesso a serviços que podem ser consultados por meio de integração via API. Em outras palavras, além da exigência de possuir um usuário de integração válido e realizar a devida autenticação, as aplicações integradas à plataforma Sankhya Om devem também obter autorização para consumir determinados serviços oferecidos pela plataforma.

Para compreender melhor o processo de ativação desse recurso, recomendamos acessar a [central de ajuda](https://ajuda.sankhya.com.br/hc/pt-br/articles/11244652964119-Camada-de-autoriza%C3%A7%C3%A3o-para-API).

A partir da tabela presente neste [link](http://swagger.sankhya.com.br/tabelas/lib_acessos_integ.html), é possível identificar quais telas precisam ser liberadas para efetuar o consumo de uma entidade específica. Como por exemplo, para realizar consultas ou cadastros na entidade "AjustesDocumentos" (TGFAJD), o usuário deve ter permissão de acesso a uma das telas vinculadas a ela, como "Cadastro Livro ICMS/IPI" ou "FUST/FUNTTEL".

## Links Úteis

[SankhyaID](https://ajuda.sankhya.com.br/hc/pt-br/articles/360050259413-Sankhya-ID) | [Documentação da API](https://developer.sankhya.com.br/reference/api-de-integra%C3%A7%C3%B5es-sankhya) | [Liberação de Ambientes/Gerar Token](https://ajuda.sankhya.com.br/hc/pt-br/articles/10007620733463-Configura%C3%A7%C3%B5es-Gateway) |
 [Como Mapear Serviços](https://developer.sankhya.com.br/reference/mapeamento-de-servi%C3%A7o)
[Boas Práticas de Integração](https://developer.sankhya.com.br/reference/boas-pr%C3%A1ticas-para-integra%C3%A7%C3%A3o) | [Status do Gateway](https://status-gateway.sankhya.com.br/) | [Artigos Sankhya](https://developer.sankhya.com.br/docs/tech-academy-sankhya) |
 [Comunidade para Dúvidas](https://community.sankhya.com.br/developers)

Updated about 1 year ago

---

Did this page help you?
