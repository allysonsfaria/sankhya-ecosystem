---
id: "35834304653719"
titulo: "Rateio não gerado quando difere do CR configurado na integração financeira"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/35834304653719-Rateio-n%C3%A3o-gerado-quando-difere-do-CR-configurado-na-integra%C3%A7%C3%A3o-financeira"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T13:40:32Z"
rotulos: ["Configuração", "Rateio", "Movimentação Financeira", "Centro de Resultado", "Preferências", "Financeiro", "não gerado", "quando", "configurado", "na integração financeira", "CR", "difere", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Rateio não gerado quando difere do CR configurado na integração financeira

**SITUAÇÃO:**

Ao gerar a integração financeira, o sistema não preenche automaticamente a aba **"Rateio"** com o **Centro de Resultado (CR)** do departamento do funcionário quando este é diferente do CR definido na configuração da integração.

Esse comportamento ocorre, por exemplo, na **integração financeira do INSS de uma filial com apenas um funcionário**: o rateio não é gerado e as informações de centro de custo são enviadas de forma incorreta.

**SOLUÇÃO:**

O parâmetro **"Permite rateio para único CR/Projeto – FPRATEIOUNICO"** deve ser habilitado quando houver necessidade de gerar rateio para um único Centro de Resultado (CR), especialmente em situações em que o CR do funcionário seja diferente do CR configurado na integração financeira.

**Para ativar o parâmetro:**

- Acesse a tela **"Preferências"** (Configurações » Avançado);
- Localize o parâmetro **"FPRATEIOUNICO"**;
- Ative-o conforme demonstrado na imagem abaixo;
- **Refaça a integração financeira** do funcionário. O rateio passa a ser gerado com **100% para o CR do departamento do funcionário**.

![Imagem 1: Refaça a integração financeira do funcionário. O rateio passa a ser gerado com 100% para o CR do departamento do…](https://ajuda.sankhya.com.br/hc/article_attachments/36310899970583)

**CAUSA:**

O rateio não é gerado para um único Centro de Resultado (CR) porque, por padrão, o sistema só processa o rateio quando existem lançamentos para mais de um CR na mesma integração. É o que acontece, por exemplo, em uma filial com apenas um funcionário.

Além disso, o CR do funcionário é diferente do CR configurado na integração financeira, e o parâmetro **"FPRATEIOUNICO"** não está habilitado, o que impede a geração do rateio em situações com apenas um CR.
