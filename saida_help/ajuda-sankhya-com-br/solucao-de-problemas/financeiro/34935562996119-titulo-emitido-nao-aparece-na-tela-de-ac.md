---
id: "34935562996119"
titulo: "Título emitido não aparece na tela de Acompanhamento de Boletos – API. Saiba como resolver"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/34935562996119-T%C3%ADtulo-emitido-n%C3%A3o-aparece-na-tela-de-Acompanhamento-de-Boletos-API-Saiba-como-resolver"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-19T18:18:07Z"
rotulos: ["Configuração", "Contas", "Movimentação Financeira", "Financeiro", "API", "não aparece", "tela de Acompanhamento de Boletos", "Job's", "Título emitido não aparece na tela de Acompanhamento de Boletos", "Título emitido", "Ocorrências de Remessa", "título via API", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# Título emitido não aparece na tela de Acompanhamento de Boletos – API. Saiba como resolver

**SITUAÇÃO**

Após credenciar a conta como **API**, foi emitido um título, porém ele **não aparece na tela de "Acompanhamento de Boletos – API"**, e nenhuma mensagem de erro é exibida.

**SOLUÇÃO**

**(1)** **Verifique os Job's responsáveis pela rotina:**

Acesse a tela **"Controle de Job's"** (Configurações » Avançado » Controle de Jobs)

- Confirme se os seguintes Jobs existem na base:

  - **-10044** – Responsável pela remessa bancária e envio dos títulos ao banco. Também é responsável por levar os títulos presentes na tabela **TGFRAF** para a **TGFHBA**.
  - **-10057** – Responsável pela baixa automática dos títulos liquidados. Só é executado se houver uma conta credenciada, se a opção de credenciamento da conta é **"Baixa Automática"** e se houver títulos na TGFHBA com o status = 'E'.
  - **-10062** – Responsável por popular o PIX Copia e Cola no campo **"emvpix"** da **TGFFIN**, que reflete no campo **"Pix Copia e Cola"** na **"Movimentação Financeira"**.

**Caso os Jobs não sejam exibidos ou não estejam em execução, acesse a tela "Preferências"** (Configurações » Avançado » Preferências) **e verifique o parâmetro:**

- **SERVERHOSTSCHED** – Servidor para executar schedule

Este parâmetro define o IP do servidor exclusivo responsável por executar as rotinas agendadas (schedules) do sistema:

- **Ambiente com servidor dedicado para schedules:** confirme com a equipe de TI/Infraestrutura se o IP informado corresponde ao servidor de agendamentos ativo. Caso tenha ocorrido migração ou troca de servidor, atualize para o IP correto e reinicie o serviço.
- **Ambiente com servidor único (sem servidor dedicado):** o parâmetro deve permanecer **em branco**. Caso esteja preenchido indevidamente, limpe o valor e reinicie o servidor.

**Importante (Bases de Testes/Homologação):** Em ambientes de teste, esse parâmetro costuma ser preenchido intencionalmente com um IP inativo para impedir que rotinas automáticas registrem boletos ou enviem e-mails reais aos clientes. Avalie os impactos antes de alterá-lo fora do ambiente de produção.

Para mais detalhes sobre diagnósticos de agendamentos, consulte o artigo [Ação agendada não é executada, o que deve ser verificado?](https://ajuda.sankhya.com.br/hc/pt-br/articles/31592968028055-A%C3%A7%C3%A3o-agendada-n%C3%A3o-%C3%A9-executada-o-que-deve-ser-verificado).

**(2)** **Valide as ocorrências da conta**

- Acesse a tela **"Ocorrências de Remessa"** (Financeiro » EDI Bancário » Ocorrências de Remessa)
- Confirme se a conta configurada como **API** consta corretamente, com todos os códigos e campos preenchidos conforme o modelo esperado (veja print de exemplo).

![Imagem 1: Confirme se a conta configurada como API consta corretamente, com todos os códigos e campos preenchidos conforme o…](https://ajuda.sankhya.com.br/hc/article_attachments/34935600196503)

**(3)** **Verifique os requisitos para envio do título via API**

**Importante:** Para que um título seja **enviado através da API**, ele deve atender às seguintes condições:

- Ser um **título de receita**;
- Não ser **provisão** e não estar **baixado**;
- Os campos **Nosso Número**, **Linha Digitável** e **Código de Barras**, na aba **"Cobrança"** da **"Movimentação Financeira"**, devem estar preenchidos;
- A **Data de Negociação** deve ser **igual ou posterior** à data de registro da conta como API.

Execute o **SELECT** abaixo e consulte o campo `DTREGCONTA` para identificar a data que a conta em questão foi credenciada como API:

```
SELECT CODCTABCOINT,IDAPIBANCO,STATUSAPI,DTREGCONTA,IDSEQBOL FROM TSICTA
WHERE STATUSAPI = 'S' AND IDAPIBANCO IS NOT NULL
```

Ao credenciar a conta, caso já existam títulos vinculados a ela e **em aberto no banco**, a API irá **atualizar automaticamente o status desses títulos** na tela de **"Acompanhamento de Boletos – API"**.

**(4)** **Confirme se o boleto foi impresso**

Para que o boleto seja **registrado**, é necessário que a **impressão** seja realizada. Se o título não for impresso, o boleto não é registrado nem aparece na tela de **"Acompanhamento de Boletos – API"**, e o sistema **não exibe mensagem de erro**. Proceda conforme a origem do título:

- **Títulos de origem financeira** (criados diretamente na **"Movimentação Financeira"**): **imprima o boleto pela tela "Impressão de Boletos"** (Financeiro » Relatórios » Impressão de Boleto(s)).
- **Títulos de origem estoque** (gerados pelo Portal de Vendas): valide todas as configurações de impressão/envio de boleto por e-mail via Portal de Vendas. Consulte o artigo **"Quais as configurações para impressão/envio de boleto por e-mail, via Portal de Vendas?"**.

**Importante:** Para **contas API**, não é necessário que a opção **"Emite"** esteja marcada na conta bancária.

**(5)** **Confirme se o título foi emitido por uma conta credenciada**

- Identifique a conta pela qual o título foi emitido e verifique se ela está **credenciada como API**. Títulos emitidos por uma **conta descredenciada não são exibidos** na tela **"Acompanhamento de Boletos – API"**.
- Se a conta foi credenciada novamente ou outra conta foi criada com os mesmos dados bancários, o sistema as considera **contas distintas**. Cada conta possui um **IDAPIBANCO** próprio, vinculado ao respectivo **CODCTABCOINT** cadastrado no Sankhya. Por isso, os títulos emitidos pela conta anterior (descredenciada) não aparecem vinculados à nova conta.
- Para tratar os títulos emitidos pela conta descredenciada, **cancele-os diretamente no banco** ou **gere a remessa** desses títulos.

**CAUSA**

Ocorre quando as configurações não estão compatíveis com os requisitos necessários para o envio de títulos pela API do banco.

Também ocorre quando o **boleto não foi impresso**, pois o registro só é realizado após a impressão. É o caso comum de títulos lançados diretamente na **"Movimentação Financeira"** sem a impressão pela tela **"Impressão de Boletos"**.

Outra causa é o título ter sido **emitido por uma conta descredenciada**. Como cada conta credenciada possui um **IDAPIBANCO** próprio, os títulos vinculados à conta descredenciada não são exibidos na tela **"Acompanhamento de Boletos – API"**, mesmo que outra conta tenha os mesmos dados bancários.
