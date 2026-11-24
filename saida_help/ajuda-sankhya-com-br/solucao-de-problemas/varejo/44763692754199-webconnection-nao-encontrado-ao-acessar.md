---
id: "44763692754199"
titulo: "WebConnection não encontrado ao acessar o PDV Web por navegador sem HTTPS (WebConnection não encontrado)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44763692754199-WebConnection-n%C3%A3o-encontrado-ao-acessar-o-PDV-Web-por-navegador-sem-HTTPS-WebConnection-n%C3%A3o-encontrado"
trilha: "Solução de Problemas > Varejo"
atualizado_em: "2026-11-23T17:00:41Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# WebConnection não encontrado ao acessar o PDV Web por navegador sem HTTPS (WebConnection não encontrado)

**Mensagem**

WebConnection não encontrado (Para o uso do PDV Web é obrigatório um WebConnection atualizado)!

**Situação**

Ao acessar o **PDV Web** por um navegador externo, como Google Chrome ou Microsoft Edge, o sistema exibe a mensagem abaixo e impede a utilização da tela.

Esse comportamento pode ocorrer quando a base do Sankhya está hospedada em um ambiente interno e o acesso é realizado por um endereço que utiliza o protocolo HTTP, sem certificado SSL configurado.

**Solução**

Para corrigir a situação, siga as orientações abaixo:

**(1)** Acesse a URL do sistema pelo navegador e verifique se o endereço começa com `https://`.  Se o endereço começar com `http://`, significa que o acesso está sendo realizado sem HTTPS.

**(2)** Entre em contato com o responsável pela hospedagem do servidor (datacenter ou provedor) e solicite a instalação do certificado SSL e a configuração do acesso por HTTPS.

**(3)** Caso tenha dificuldades nesse processo, entre em contato com sua Unidade Sankhya para obter auxílio na configuração.

**(4)** Após a configuração do HTTPS, acesse novamente o PDV Web pelo navegador e verifique se a mensagem deixou de ser exibida.

Se o acesso já estiver configurado com HTTPS e o erro persistir, verifique se o **WebConnection** está instalado, em execução e atualizado.

**OBSERVAÇÃO:**

- As versões mais recentes do Chrome e Edge não aceitam conexões via HTTP, portanto o WebConnection não consegue se conectar nessas condições.
- Como solução definitiva recomendamos verificar com o datacenter ou com a equipe de TI da empresa a possibilidade de migrar a base para HTTPS.
- Como solução paliativa, pode usar o navegador sankhya. Assim, é possível utilizar o WebConnection por meio dele enquanto a migração para HTTPS não é realizada.
- Link relacionado: [Web Connection não encontrado - Erro em impressões ou no login de usuário com acesso apenas por computadores liberados](https://ajuda.sankhya.com.br/hc/pt-br/articles/36452312790423-Web-Connection-n%C3%A3o-encontrado-Erro-em-impress%C3%B5es-ou-no-login-de-usu%C3%A1rio-com-acesso-apenas-por-computadores-liberados)

**Causa**

Para utilizar o WebConnection diretamente pelo navegador, a base precisa estar configurada com certificado SSL e acessível por HTTPS.
