---
id: "45265187740439"
titulo: "Busca DDA com match de 0% e código de barras diferente do banco: causas e como resolver"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45265187740439-Busca-DDA-com-match-de-0-e-c%C3%B3digo-de-barras-diferente-do-banco-causas-e-como-resolver"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:24:24Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Busca DDA com match de 0% e código de barras diferente do banco: causas e como resolver

Por que a Busca DDA não vincula o boleto ao título e exibe um código de barras diferente do banco?

Na rotina **"Busca DDA"** (Menu Principal » Configurações » Rotinas » Busca DDA - Finance), o boleto aparece sem vínculo e com match de 0% quando o título a pagar está lançado como **Provisão**. O vínculo automático só acontece com **título Real**.

A diferença no código de barras, por sua vez, **não indica erro**. O número que o banco exibe no DDA e que o usuário copia costuma ser a **linha digitável**, que tem estrutura diferente do código de barras.

### Título como Provisão impede o match

O sistema só calcula o vínculo entre o boleto e títulos reais.

O match depende de uma pontuação mínima entre o boleto e o título, calculada pelo CNPJ do fornecedor, pelo valor e pelo vencimento. Mesmo com esses dados corretos, o título lançado como **Provisão** não é considerado e o boleto continua sem vínculo.

Para corrigir, siga estes passos:

**(1)** Acesse a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira) e localize o título referente ao boleto.

**(2)** Verifique se o título está como **Provisão**. Em caso positivo, altere-o para **título Real**.

**(3)** Acesse a rotina **"Busca DDA - Finance"** (Menu Principal » Configurações » Rotinas » Busca DDA - Finance) e execute a opção **"Recalcular Match"**.

![Imagem 1: (3) Acesse a rotina "Busca DDA - Finance" (Menu Principal » Configurações » Rotinas » Busca DDA - Finance) e execute a…](https://ajuda.sankhya.com.br/hc/article_attachments/45410624068631)

**(4)** Confira na grade se o boleto foi vinculado ao título e se o percentual de correspondência foi atualizado.

No caso analisado, após a alteração para título Real e o recálculo, o sistema vinculou o boleto automaticamente, com **95% de compatibilidade**.

Se o vínculo continuar sem acontecer, confira também se o **CNPJ do fornecedor** no cadastro é idêntico ao do boleto. O sistema compara o CNPJ completo, e a divergência nele impede que o título atinja a pontuação mínima de 80%.

### Código de barras e linha digitável são informações diferentes

O código de barras tem 44 dígitos. A linha digitável tem 47 ou 48.

Siga o padrão bancário para identificar cada informação:

- **Código de barras:** tem **44 posições numéricas** e corresponde à leitura óptica das barras pretas do boleto. É a informação que o Sankhya valida e grava na rotina do Pague Rápido.
- **Linha digitável:** tem **47 dígitos** em boletos de cobrança e **48 dígitos** em boletos de consumo. É a sequência usada para digitar e localizar o boleto no ambiente do banco.

Se o número copiado do DDA do banco tem 47 dígitos, ele é a linha digitável, mesmo que o banco o apresente como código de barras. Por isso, ele não coincide com o código de barras de 44 dígitos que o Sankhya exibe.

Ao concluir o vínculo pelo DDA, o sistema preenche automaticamente o campo **"Código de Barras"** na **"Movimentação Financeira"**, o que garante o processamento correto do pagamento.
