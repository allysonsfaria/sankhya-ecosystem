---
id: "44572711822871"
titulo: "Erro ao importar arquivo do seguro-desemprego no Empregador Web: Linha 2 - O nome da mãe deve ser informado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44572711822871-Erro-ao-importar-arquivo-do-seguro-desemprego-no-Empregador-Web-Linha-2-O-nome-da-m%C3%A3e-deve-ser-informado"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-10-27T19:30:53Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao importar arquivo do seguro-desemprego no Empregador Web: Linha 2 - O nome da mãe deve ser informado

**Mensagem**

O upload do arquivo falhou na **Linha 2 - O nome da mãe deve ser informado**

**Situação**

A mensagem aparece ao importar no portal **Empregador Web** o arquivo do seguro-desemprego gerado pelo Sankhya. O sistema apenas gera o arquivo. O envio ao portal é manual.

**Solução**

**(1)** Analise o arquivo no **validador de importação** e verifique a mensagem da linha indicada. No caso da linha 2, a mensagem é **"(Linha 2) O nome da mãe deve ser informado"**.

- A linha 2 geralmente corresponde ao primeiro registro após o cabeçalho. Abra o arquivo em um editor de texto para identificar o trabalhador dessa linha.

**(2)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o trabalhador identificado.

**(3)** Preencha a informação do **nome da mãe** no cadastro e salve a alteração.

**(4)** Gere o arquivo novamente na tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas).

- Filtre a rescisão e clique no card dela.
- Acesse a aba **"Folhas"** e ative a opção **"Ativa Seleção"**.
- Selecione o trabalhador e clique em **"Gerar arquivo para Seguro Desemprego"**.

![Imagem 1: Selecione o trabalhador e clique em "Gerar arquivo para Seguro Desemprego" .](https://ajuda.sankhya.com.br/hc/article_attachments/44572944716567)

**(5)** Importe o novo arquivo no **Empregador Web**.

**Causa**

O **nome da mãe** não estava preenchido no cadastro do funcionário. Esse dado é exigido na validação do arquivo, então o portal rejeita a importação na linha do trabalhador sem a informação.
