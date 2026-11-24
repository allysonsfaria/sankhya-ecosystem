---
id: "44850372310935"
titulo: "Por que o valor da pensão alimentícia fica menor que o percentual cadastrado na folha?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850372310935-Por-que-o-valor-da-pens%C3%A3o-aliment%C3%ADcia-fica-menor-que-o-percentual-cadastrado-na-folha"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-10T19:42:18Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o valor da pensão alimentícia fica menor que o percentual cadastrado na folha?

Por que a pensão sai menor que o percentual cadastrado, mesmo com a base de cálculo correta?

O valor da pensão pode ficar **menor que o esperado** quando um evento que deveria compor a base **não está vinculado** à sub-aba **"Incidências da Pensão"** do dependente pensionista. Nesse caso, o sistema não considera o valor do evento na composição da pensão. Isso vale, por exemplo, para o evento **"62 – Atestado Médico/Dias"** quando ele não consta nas incidências da pensão mensal.

Para corrigir, **vincule o evento às incidências da pensão** e **recalcule a folha**.

### Como vincular o evento às incidências da pensão

Inclua o evento ausente no cadastro do dependente pensionista e recalcule a folha.

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o colaborador.

**(2)** Clique na aba **"Dependentes"** e localize o dependente pensionista.

**(3)** Acesse a sub-aba **"Incidências da Pensão"** e verifique se o evento está listado nas incidências da pensão mensal.

![Imagem 1: (3) Acesse a sub-aba "Incidências da Pensão" e verifique se o evento está listado nas incidências da pensão mensal.](https://ajuda.sankhya.com.br/hc/article_attachments/44920628235287)
![Imagem 2: (3) Acesse a sub-aba "Incidências da Pensão" e verifique se o evento está listado nas incidências da pensão mensal.](https://ajuda.sankhya.com.br/hc/article_attachments/44920601065239)

**(4)** Se o evento não estiver listado, **inclua-o** nas incidências e salve as alterações.

**(5)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), exclua o cálculo atual do colaborador e **recalcule a folha**.

### Como conferir o resultado

Compare a base e o valor final do evento de pensão após o recálculo.

No **"Gerenciador de Folhas"**, localize o cálculo do colaborador e abra a aba **"Eventos"**. Verifique a **base** utilizada e o **valor final** do evento de pensão. Em seguida, multiplique manualmente a base pelo percentual cadastrado e compare o resultado com o valor apresentado. Com o evento vinculado às incidências, o valor da pensão deve corresponder ao percentual cadastrado.
