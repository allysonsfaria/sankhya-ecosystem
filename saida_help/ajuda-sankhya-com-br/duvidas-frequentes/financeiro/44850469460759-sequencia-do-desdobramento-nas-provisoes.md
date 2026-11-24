---
id: "44850469460759"
titulo: "Sequência do desdobramento nas provisões financeiras da tela de Contratos"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850469460759-Sequ%C3%AAncia-do-desdobramento-nas-provis%C3%B5es-financeiras-da-tela-de-Contratos"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-08T19:31:11Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Sequência do desdobramento nas provisões financeiras da tela de Contratos

Existe configuração para o desdobramento das provisões de Contratos seguir a sequência numérica?

**Não existe parâmetro, preferência ou configuração de tela** que faça o número do desdobramento herdar a sequência existente ou que altere a ordem de exibição dessa coluna. Na tela **"Contratos"** (Contratos e Serviços » Arquivos » Contratos), aba **"Provisões Financeiras"**, a sequência numérica automática não se aplica ao campo de desdobramento. O que costuma parecer uma falha na sequência é, na verdade, a forma como a coluna **"Desdob."** é ordenada.

### Por que a coluna "Desdob." não ordena numericamente

O sistema armazena o desdobramento como texto, não como número.

O campo **"Desdobramento"** identifica a parcela correspondente ao título financeiro e é armazenado como **texto**. Ao ordenar a coluna, o sistema compara os valores **caractere por caractere, da esquerda para a direita**, como em uma lista de nomes. Por isso, o desdobramento **"10"** aparece depois do **"1"** e antes do **"2"**.

Esse efeito só aparece a partir de **10 desdobramentos** no contrato. Enquanto houver menos de dez, a ordem por texto coincide com a ordem numérica.

O mesmo comportamento ocorre na tela **"Movimentação Financeira"** (INSERIR CAMINHO DA TELA), aba **"Cobrança"**. Ele não é uma particularidade da tela de Contratos, porque a ordenação por coluna é um mecanismo compartilhado por todas as telas do sistema.

### Como visualizar as provisões em ordem de criação

Ordene pela coluna "**Nro Único**", que é numérica.

A coluna **"Nro Único"**, ao lado de **"Desdob."**, tem valores numéricos e acompanha a ordem de criação das provisões. Ela permite uma leitura em sequência próxima à desejada.

**(1)** Acesse a tela **"Contratos"** e localize o contrato desejado.

**(2)** Abra a aba **"Provisões Financeiras"**.

**(3)** Clique no título da coluna **"Nro Único"** para ordenar as provisões.

![Imagem 1: (3) Clique no título da coluna "Nro Único" para ordenar as provisões.](https://ajuda.sankhya.com.br/hc/article_attachments/44872858082839)

### Como solicitar a ordenação numérica do desdobramento

Registre uma sugestão de melhoria na Comunidade.

Alterar a ordenação do campo afetaria todas as telas do sistema. Por isso, a solicitação é tratada como **sugestão de melhoria**, sujeita à análise de viabilidade pela equipe de Produto, e não como correção de erro. Registre a sugestão na Comunidade Sankhya: https://community.sankhya.com.br/sugestoes
