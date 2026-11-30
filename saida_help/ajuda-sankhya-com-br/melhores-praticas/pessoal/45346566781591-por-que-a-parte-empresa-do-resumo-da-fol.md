---
id: "45346566781591"
titulo: "Por que a parte empresa do Resumo da Folha de rescisão fica menor que 20% da soma das bases de INSS?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45346566781591-Por-que-a-parte-empresa-do-Resumo-da-Folha-de-rescis%C3%A3o-fica-menor-que-20-da-soma-das-bases-de-INSS"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-27T18:43:26Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a parte empresa do Resumo da Folha de rescisão fica menor que 20% da soma das bases de INSS?

A parte empresa do Resumo da Folha pode divergir do cálculo manual de 20% quando o mesmo evento está cadastrado em mais de um processo judicial de isenção patronal?

O valor de **"Parte Empresa"**, na seção **"Resumo GPS"** do **"Resumo da Folha"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), pode ficar **menor** que o resultado de 20% sobre a soma das bases dos eventos de INSS. Isso ocorre quando a empresa possui **dois ou mais processos judiciais ativos** que isentam o **mesmo evento** da contribuição previdenciária patronal.

Nesse cenário, o sistema desconta a isenção da base da parte empresa **uma vez para cada processo**. Assim, o valor do mesmo evento é descontado mais de uma vez, e a base usada no cálculo fica abaixo do esperado.

### Exemplo do cenário

Foi identificado um caso em que a empresa tinha dois processos judiciais ativos isentando os mesmos eventos. O evento de 1/3 de férias na competência (361,87) foi descontado **duas vezes** da base do funcionário. Por isso, a base apresentou 7.256,40 e a parte empresa ficou em 1.451,28, valor abaixo do correto.

### Como corrigir a duplicidade da isenção

Antes de alterar o cadastro, **valide internamente** se o evento deve ou não ser isento da base de contribuição previdenciária patronal. Em seguida, ajuste os processos conforme a necessidade da empresa:

**(1)** Acesse a tela **"Processos"** (Pessoal+ » Cadastros » Processos).

**(2)** Selecione o processo desejado.

**(3)** Acesse a aba **"Eventos"** e exclua ou inclua o evento, de modo que ele permaneça em **apenas um** dos processos de isenção patronal. Se necessário, remova o evento de todos os processos.

**(4)** Salve as alterações e emita novamente o **"Resumo da Folha"** para conferir o valor de **"Parte Empresa"**.

Evite cadastrar o mesmo evento isento em processos distintos, pois isso pode gerar inconsistências na apuração da parte empresa.
