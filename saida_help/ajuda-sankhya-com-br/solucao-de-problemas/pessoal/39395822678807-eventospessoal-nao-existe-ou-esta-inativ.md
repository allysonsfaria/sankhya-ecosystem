---
id: "39395822678807"
titulo: "EventosPessoal não existe ou está inativo ou não pode ser usado aqui"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39395822678807-EventosPessoal-n%C3%A3o-existe-ou-est%C3%A1-inativo-ou-n%C3%A3o-pode-ser-usado-aqui"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T13:33:46Z"
rotulos: ["Configuração", "Eventos", "CORE_E01315", "Folha de Pagamento", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# EventosPessoal não existe ou está inativo ou não pode ser usado aqui

**MENSAGEM**

[CORE\_E01315] EventosPessoal não existe ou está inativo ou não pode ser usado aqui.

**SITUAÇÃO**

Ao tentar realizar o **"Lançamento manual"** do evento na tela **"Lançamento de Movimentos"** ou durante o **"Cálculo da folha de pagamento"**, o sistema exibe a mensagem de erro impedindo a inclusão do evento. O problema ocorre mesmo quando o evento está cadastrado e aparentemente ativo no sistema.

**SOLUÇÃO**

Para resolver este erro, siga os procedimentos abaixo conforme a causa identificada:

**Solução 1: Verificar e ativar o evento**

**(1)** Acesse a tela **"Eventos"** (Pessoal » Cadastros » Eventos).

**(2)** Localize o evento na listagem.

**(3)** Abra o cadastro do evento e verifique se a flag **"Evento Ativo"** está habilitada.

**(4)** Caso esteja desabilitada, habilite a flag e salve o cadastro.

**(5)** Tente realizar o lançamento do evento novamente.

**Solução 2: Remover configuração de regra em cálculo**

**(1)** Acesse a tela **"Eventos"** (Pessoal » Cadastros » Eventos).

**(2)** Localize e abra o cadastro do evento.

**(3)** Verifique se o campo **"Evento como regra em cálculo"** está configurado como **"Normal"** ou se o evento está definido como **regra de cálculo de uma folha específica**, como a **folha de férias**.

**(4)** Caso esteja configurado, remova esta configuração, deixando o campo em branco ou na opção padrão.

**(5)** Salve as alterações e tente realizar o lançamento novamente na tela **"Lançamento de Movimentos"**.

**Observação:** isso também ocorre com **eventos personalizados**. Por exemplo, um evento personalizado de desconto de pensão configurado como regra de cálculo da **folha de férias** não pode ser lançado manualmente na movimentação. Ao remover essa configuração do cadastro do evento, o lançamento é realizado normalmente.

**Solução 3: Duplicar o evento para lançamento manual**

Se o evento possui fórmula ou regra de cálculo específica que impede o lançamento manual, será necessário criar um evento personalizado:

**(1)** Acesse a tela **"Eventos"** (Pessoal » Cadastros » Eventos).

**(2)** Localize o evento e selecione a opção de duplicar.

**(3)** Defina uma nova descrição única para o evento duplicado (exemplo: "504 - Contribuição Sindical Manual").

**(4)** Remova a fórmula e a regra de cálculo do evento duplicado, deixando-o configurado apenas para lançamento manual de valor.

**(5)** Certifique-se de que a flag **"Evento Ativo"** está habilitada.

**(6)** Salve o novo evento e utilize-o para realizar os lançamentos manuais necessários.

**CAUSA**

Este erro ocorre por três motivos principais:

**1. Evento inativo:** O evento está cadastrado no sistema, mas a flag **"Evento Ativo"** está desabilitada, impedindo sua utilização em lançamentos e cálculos.

**2. Configuração de regra em cálculo:** O evento está configurado como **"Evento como regra em cálculo: Normal"** ou como regra de cálculo de uma folha específica (por exemplo, a **folha de férias**), o que restringe seu uso para lançamentos manuais na tela de movimentos. Isso vale também para eventos personalizados.

**3. Evento com fórmula ou regra específica:** O evento pode ser um evento padrão Sankhya que possui fórmula ou regra de cálculo automática, não permitindo lançamento manual de valores. Nestes casos, é necessário criar um evento personalizado sem essas restrições.
