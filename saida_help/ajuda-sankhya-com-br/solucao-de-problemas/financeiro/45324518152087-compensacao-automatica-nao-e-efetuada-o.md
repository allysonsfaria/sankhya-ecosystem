---
id: "45324518152087"
titulo: "Compensação automática não é efetuada (O valor registrado para compensação é maior que o valor do Débito)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324518152087-Compensa%C3%A7%C3%A3o-autom%C3%A1tica-n%C3%A3o-%C3%A9-efetuada-O-valor-registrado-para-compensa%C3%A7%C3%A3o-%C3%A9-maior-que-o-valor-do-D%C3%A9bito"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-30T14:41:42Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Compensação automática não é efetuada (O valor registrado para compensação é maior que o valor do Débito)

**Mensagem**

O valor registrado para compensação é maior que o valor do Débito. A compensação não será efetuada.

**Situação**

Após configurar a **compensação financeira automática**, o usuário realiza testes e o sistema exibe a mensagem acima. A compensação **não é efetivada**.

**Solução**

**(1)** Acesse a tela **"Tipos de Título"** (Financeiro » Arquivos » Cadastros » Tipos de Título » Tipos de Título) e identifique o tipo de título destinado à **geração de débitos de fornecedores**.

- Não utilize o tipo de título associado a **boletos**.
- Não utilize o tipo de título usado para gerar **créditos para clientes**.

**(2)** Acesse **"Preferências"** (Configurações » Avançado » Preferências) e localize o parâmetro **"Define o Tipo de título para compensação de Débito (TIPTITDEBFOR)"**.

**(3)** Altere o valor do parâmetro **"TIPTITDEBFOR"** para o tipo de título validado no passo 1 e salve a alteração.

**(4)** Realize um **novo lançamento de nota de compra** e confirme que o sistema executa a compensação financeira automática.

**Causa**

O parâmetro **"TIPTITDEBFOR"** estava configurado com um **tipo de título incorreto** para a operação. Ele apontava para o tipo (X), associado à utilização de boletos. O financeiro do crédito era gerado com o tipo (Y), usado para créditos de clientes, e não para débitos de fornecedores. Por isso, o sistema não identificava corretamente o débito e não efetuava a compensação.
