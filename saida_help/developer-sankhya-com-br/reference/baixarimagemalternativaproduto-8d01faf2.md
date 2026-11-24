---
id: "https://developer.sankhya.com.br/reference/baixarimagemalternativaproduto"
titulo: "Baixar imagem alternativa do produto"
url: "https://developer.sankhya.com.br/reference/baixarimagemalternativaproduto"
trilha: "Reference > Baixarimagemalternativaproduto"
---

# Baixar imagem alternativa do produto

get

https://api.sankhya.com.br/v1/vendas/produtos/{codigoProduto}/imagens-alternativas/{codigoImagem}

Retorna o arquivo original da imagem alternativa, sem conversão nem redimensionamento, como stream binário com cabeçalho `Content-Disposition: attachment`. O `Content-Type` segue a extensão do arquivo, sem diferenciar maiúsculas: `jpg`/`jpeg` = `image/jpeg`, `png` = `image/png`, `gif` = `image/gif`, `bmp` = `image/bmp`; qualquer outra extensão = `application/octet-stream`. A imagem precisa pertencer ao produto informado.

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

Não autorizado (token ausente ou expirado).

#

Updated 12 days ago

---

Did this page help you?
