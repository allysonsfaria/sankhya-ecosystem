---
id: "44793251408919"
titulo: "Por que a pensão alimentícia não aparece no cálculo da folha de pagamento?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793251408919-Por-que-a-pens%C3%A3o-aliment%C3%ADcia-n%C3%A3o-aparece-no-c%C3%A1lculo-da-folha-de-pagamento"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T14:23:02Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Por que a pensão alimentícia não aparece no cálculo da folha de pagamento?

A pensão alimentícia não aparece no cálculo da folha por quê?

O desconto da pensão não aparece no cálculo da folha, na maioria dos casos, quando os eventos que compõem a base de cálculo não estão vinculados à **"Incidências da Pensão"** no cadastro do colaborador. Sem essa vinculação, o sistema não forma a base da pensão e o desconto não é calculado. Para corrigir, **vincule os eventos corretos na aba de incidências** e recalcule a folha.

### Como vincular as incidências da pensão

Vincule os eventos que compõem a base de cálculo da pensão no cadastro do colaborador.

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o colaborador.

**(2)** Clique na aba **"Dependentes"** e localize o dependente pensionista.

**(3)** Acesse a sub-aba **"Incidências da Pensão"** e confirme se os eventos que devem compor a base de cálculo da pensão estão vinculados. Caso não estejam, inclua-os.

**(4)** Salve as alterações e execute o **recálculo da folha de pagamento**.

**(5)** Valide se o evento de pensão foi processado e se o valor descontado é o esperado.

### O que acontece quando as incidências não estão configuradas

Sem os eventos nas incidências, a base da pensão não é composta corretamente.

Quando os eventos que formam a remuneração não estão nas incidências da pensão, o sistema considera na base apenas o desconto de INSS. Como não há remuneração somada, a base pode ficar **negativa** e o desconto não é calculado. Ao analisar o log do cálculo, o evento de pensão pode retornar com a base negativa. Esse comportamento também ocorre no cálculo de rescisão, quando o evento de saldo de salário não está nas incidências.

### Pensão sem cálculo porque o movimento fixo deixou de existir na referência

O movimento do evento de pensão (por exemplo, o evento 10001 - Pensão Salário Líquido) é **gerado automaticamente pelo cadastro do dependente**, com base nas informações do pensionista e no percentual da pensão. Se o movimento fixo for excluído da tela **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento), o evento deixa de existir na referência e **não é calculado**, mesmo que o cadastro do dependente esteja correto. Nesse caso, o **lançamento manual do evento não calcula a pensão** e não resolve o problema. No log do cálculo, o evento não é processado porque o movimento dele não existe na referência.

Para regenerar o movimento fixo, execute os passos abaixo na referência em que o problema ocorre:

**(1)** No **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas), exclua o cálculo da folha mensal do funcionário.

**(2)** Em **"Lançamento de Movimento"**, aba **"Visualização"**, exclua o lançamento manual da pensão, se houver. **Não altere** os demais eventos do funcionário.

**(3)** Em **"Configuração Funcionários"**, aba **"Dependentes"**, selecione o dependente pensionista e acesse a sub-aba **"Dados da Pensão"**.

**(4)** **Apague** o campo **"Evento de Desconto"** (mensal) e salve.

**(5)** **Informe novamente** o evento de pensão no mesmo campo e salve.

**(6)** Volte a **"Lançamento de Movimento"** e confirme se o evento de pensão aparece como **fixo**, com a mesma sequência dos demais eventos fixos do funcionário.

**(7)** Recalcule a folha e confira o desconto da pensão.

**Importante:** faça os ajustes da pensão sempre pelo **cadastro do dependente**, e não pela tela de **"Lançamento de Movimento"**.

### Outras verificações caso o problema persista

Se a pensão continuar sem aparecer após ajustar as incidências, revise estas configurações.

- Na sub-aba **"Geral"** do dependente, confirme se o campo **"Pensionista"** está marcado.
- Na sub-aba **"Dados da Pensão"**, confira se estão preenchidos o **"Valor da Pensão"** ou o **"Percentual da Pensão"** e os campos de evento de desconto (**"Evento de Desconto"**, **"Evento de Desconto - Férias"** e **"Evento de Desconto do 13º"**).
- Na tela **"Eventos"** (Pessoal+ » Cadastros » Eventos), confira o campo **"Identificação"** do evento de pensão. Na folha mensal, use **166 - Evento de pensão alimentícia**. No 13º salário, use **168 - Evento de pensão alimentícia 13º salário**.
- Na aba **"Bases de Cálculo"** do evento, verifique se a base de **IRRF** está vinculada, para que a pensão seja deduzida corretamente do imposto.
- Confirme se o evento de pensão está ativo e se todas as configurações foram salvas antes de recalcular.
