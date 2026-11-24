---
id: "44895344311319"
titulo: "Este gadget exige autorização pelo administrador do sistema. Código gadget: XXX"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44895344311319-Este-gadget-exige-autoriza%C3%A7%C3%A3o-pelo-administrador-do-sistema-C%C3%B3digo-gadget-XXX"
trilha: "Solução de Problemas > Configurações"
atualizado_em: "2026-11-09T18:36:00Z"
---

# Este gadget exige autorização pelo administrador do sistema. Código gadget: XXX

**MENSAGEM**

**Este gadget exige autorização pelo administrador do sistema. Código gadget: XXX**

A mensagem aparece com o título **Este gadget exige autorização pelo administrador do sistema. Código gadget: XXX**. O número exibido é o código do dashboard (gadget) e muda conforme o caso.

![Imagem 1: A mensagem aparece com o título Este gadget exige autorização pelo administrador do sistema. Código gadget: XXX . O…](https://ajuda.sankhya.com.br/hc/article_attachments/44895525509399)

**SITUAÇÃO**

Ao visualizar um dashboard na tela **Construtor de Componentes de BI**, o conteúdo não é exibido e o sistema mostra a mensagem acima. Se trata de um novo processo de segurança implementado nos releases mais recentes.

**CAUSA**

Dashboards podem executar código personalizado, como componentes em **HTML5** e scripts **BeanShell (BSH)**. Por segurança, quando a **Autorização de Customizações** está ativa no ambiente, o sistema só executa esse tipo de dashboard depois que um administrador o libera. Enquanto o dashboard estiver pendente, a visualização fica bloqueada.

A liberação é feita por dashboard e vale somente para a base em que foi feita.

**SOLUÇÃO**

Um administrador do sistema deve liberar o dashboard na tela **Autorização de Customizações**.

| **Importante:** a liberação depende do recurso Autorização de Customizações, habilitado no servidor pelo argumento **-Dsnk.use.action.auth=true**, e dos e-mails de administrador que recebem o código de liberação. Se o seu ambiente ainda não tem essa configuração, ou se nenhum administrador recebe o código por e-mail, siga primeiro as orientações do artigo [Autorização de Customizações](https://ajuda.sankhya.com.br/hc/pt-br/articles/21517622604567-Autoriza%C3%A7%C3%A3o-de-Customiza%C3%A7%C3%B5es). |
| --- |

#### Liberar o dashboard

**(1)**  Com um usuário administrador, acesse a tela **Autorização de Customizações** e abra a aba **Gadgets**.

**(2)**  Localize o dashboard pelo código informado na mensagem, na coluna **ID**. Para encontrar mais rápido, use o filtro **Situação** com a opção **Pendente** ou o campo **Buscar itens**.

**(3)**  Clique em **Gerar código de liberação**. O sistema envia o código por e-mail aos administradores configurados. O código expira em **10 minutos**.

**(4)**  Selecione a linha do dashboard, clique em **Informar código**, digite o código recebido e clique em **Liberar**. Para liberar vários dashboards de uma vez, selecione todas as linhas antes de informar o código.

**(5)**  Se a tela tiver a aba **Servidores** (ambientes com mais de um servidor), abra essa aba e clique em **Propagar para todos**, para que a liberação chegue a todos os servidores.

**(6)**  Volte ao **Construtor de Componentes de BI** e abra o dashboard novamente. A visualização passa a ser exibida.

| **Atenção:** antes de liberar, confirme que o dashboard é seguro e de origem confiável. Itens customizados podem ler e alterar dados do sistema. Se o dashboard foi feito por um fornecedor, peça a descrição do que ele faz antes de autorizar. |
| --- |

#### Observações

- A liberação vale somente para a base em que foi feita. Se o mesmo dashboard for usado em outra base (por exemplo, teste ou homologação), libere-o também nela.

**ACESSE TAMBÉM**

- [Autorização de Customizações](https://ajuda.sankhya.com.br/hc/pt-br/articles/21517622604567-Autoriza%C3%A7%C3%A3o-de-Customiza%C3%A7%C3%B5es)
