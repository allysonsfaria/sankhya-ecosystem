---
id: "44593550098455"
titulo: "Como tirar a incorporação da média e limitar eventos à média de horistas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44593550098455-Como-tirar-a-incorpora%C3%A7%C3%A3o-da-m%C3%A9dia-e-limitar-eventos-%C3%A0-m%C3%A9dia-de-horistas"
trilha: "Manual do Produto > Pessoas+ > Folha Mensal > Adicionais, Horas e Médias da Folha"
atualizado_em: "2026-10-28T14:51:07Z"
rotulos: ["Eventos", "Aviso Prévio", "Rescisão", "Férias", "13º Salário", "Pessoal+", "VLRINCORPORA", "DSR", "Incorpora ao salário", "ID: br.com.sankhya.rh.CadastroEventos", "Controle de Modificações", "FPRELMEDIAS", "Insalubridade", "Provisão", "Médias", "Periculosidade", "Horista", "Incorporação", "Verbas incorporadas", "Salário Hora", "Remuneração Horistas sobre média", "Mensalista", "Incide nas médias pelo índice", "Incide nas médias pelo valor", "Hora Extra", "Eventos reflexivos", "Cadastro de Eventos", "Cálculo de Médias", "Média sem incorporação", "Média de Salário Hora", "Tipo de salário", "Incide sobre médias", "Relatório de Médias"]
---

# Como tirar a incorporação da média e limitar eventos à média de horistas

**Módulo:** Pessoal+
**Versão Mínima:** 5.137
**Caminho de Acesso:** Pessoal+ > Cadastros > Eventos
**ID da Tela:** br.com.sankhya.rh.CadastroEventos

---

### O que é e para que serve

Na aba **Avançado** da tela **Eventos**, duas marcações ajustam a forma como um evento compõe as médias de 13º salário, férias, aviso prévio, rescisão e provisões:

- **Média sem incorporação:** quando o evento é recalculado pelo índice, como em horas extras e DSR, a base do recálculo deixa de somar as verbas incorporadas, como periculosidade e insalubridade. A base passa a ser apenas o salário do colaborador. Use quando a empresa já paga a incorporação em rubrica própria e não quer que ela aumente a média de outros eventos.
- **Média de Salário Hora:** o evento só compõe a média de quem é **horista na data do cálculo**. Para os demais tipos de salário, o evento fica fora da média. Use para eventos que só fazem sentido para horista e que não devem entrar na média de quem passou a mensalista.

As duas marcações vêm **desmarcadas**. Enquanto não forem marcadas, o cálculo das médias continua exatamente como antes.

### Antes de começar

Confira se:

- o evento tem o campo **Incide sobre médias** preenchido na aba **Avançado**. As marcações só aparecem conforme essa opção (veja a tabela na etapa **Marcar o evento**);
- a configuração das médias de horistas já está feita, caso a empresa use o recurso **Remuneração Horistas sobre média**. Veja [Como calcular férias, 13º, provisões, aviso e rescisão de horistas pela média](https://ajuda.sankhya.com.br/hc/pt-br/articles/43673965332247).

### Jornada de Uso

#### Marcar o evento

1. Acesse a tela **Eventos** (Pessoal+ > Cadastros) e abra o evento.
2. Na aba **Avançado**, confira o campo **Incide sobre médias**.
3. Logo abaixo do campo **Grupo de Médias**, marque **Média sem incorporação**, **Média de Salário Hora** ou as duas.
4. Salve o evento.

![Marcações Média sem incorporação e Média de Salário Hora na aba Avançado da tela Eventos](https://ajuda.sankhya.com.br/hc/article_attachments/44594935655575)

As marcações são exibidas conforme o campo **Incide sobre médias**:

| Incide sobre médias | Média sem incorporação | Média de Salário Hora |
| --- | --- | --- |
| **Incide nas médias pelo índice** | Exibida | Exibida |
| **Incide nas médias pelo valor** | Não exibida | Exibida |
| **Incorpora ao salário** | Não exibida | Exibida |
| **Não incide** | Não exibida | Não exibida |

Se você alterar o campo **Incide sobre médias** e a marcação deixar de ser exibida, o sistema grava a marcação como desmarcada ao salvar.

#### Entender o efeito da Média sem incorporação

Ao recalcular o evento pelo índice em cada mês do período da média, o sistema usa como base:

| Situação | Base do recálculo |
| --- | --- |
| Evento sem a marcação | Salário + verbas incorporadas + eventos reflexivos |
| Evento com **Média sem incorporação** | Salário + eventos reflexivos |

O salário considerado é o **salário hora × horas mensais** para o horista e o **salário mensal** para os demais tipos de salário.

Cada evento reflexivo do evento segue a **própria** marcação. Se o evento estiver marcado e o reflexivo não, a parcela do reflexivo continua com a incorporação na base.

> **Exemplo:** os valores abaixo são apenas ilustrativos.
>
> Um horista tem salário hora de R$ 39,05, 40 horas semanais (200 horas mensais) e recebe R$ 2.475,00 de periculosidade e insalubridade. Em um mês do período, ele fez 32,7 minutos do evento de DSR sobre horas extras 50%, com índice 1,5.
>
> - **Sem a marcação:** base de R$ 7.810,00 + R$ 2.475,00 = R$ 10.285,00. Valor do mês na média: R$ 42,04.
> - **Com Média sem incorporação:** base de R$ 7.810,00. Valor do mês na média: R$ 31,92.

#### Entender o efeito da Média de Salário Hora

No cálculo das médias, o sistema confere o **tipo de salário do colaborador na data do cálculo**:

- **Horista:** o evento compõe a média normalmente.
- **Demais tipos de salário:** o evento fica fora da média e não aparece no **Relatório de Médias**.

O sistema não avalia o tipo de salário de cada mês do período. Um colaborador que foi horista durante o período e é mensalista na data do cálculo fica sem o evento na média.

#### Conferir no Relatório de Médias

1. Acesse a tela **Cálculos** e abra o cálculo do colaborador. No painel à esquerda, clique em **Documentos** > **Relatório de Médias**.

   ![Opção Relatório de Médias no menu Documentos da tela Cálculos](https://ajuda.sankhya.com.br/hc/article_attachments/44594998236183)
2. Na memória de cálculo do evento marcado com **Média sem incorporação**, confira:

   - o rótulo **Sal.Base**, no lugar de **Rem.Cálc. Méd.**;
   - o valor da base sem as verbas incorporadas.

O cabeçalho do relatório continua mostrando o salário hora e a base da média **com** as verbas incorporadas. Somente a memória de cálculo do evento marcado muda.

#### Conferir as alterações no Controle de Modificações

As alterações das duas marcações ficam registradas no [Controle de Modificações de Eventos e Fórmulas](https://ajuda.sankhya.com.br/hc/pt-br/articles/39470148960663-Controle-de-Modifica%C3%A7%C3%B5es-de-Eventos-e-F%C3%B3rmulas), com os rótulos **Média sem incorporação** e **Média de Salário Hora** e os valores **Sim** ou **Não**.

### Pontos de Atenção

- **Rotinas atendidas:** as marcações valem para 13º salário, férias, aviso prévio, rescisão, simulação de rescisão e provisões de férias e de 13º.
- **Folha de incorporação:** as marcações não valem na folha de incorporação. O evento continua no total e as verbas incorporadas continuam na base.
- **Meses que usam o valor pago:** no mês da referência do 13º e no mês da demissão na rescisão, a média usa o valor pago, sem recálculo pelo índice. Se a fórmula do evento soma as verbas incorporadas (**&VLRINCORPORA**), elas permanecem no valor desses meses.
- **Relatório de cálculos anteriores:** o **Relatório de Médias** segue a marcação **atual** do evento, e não a que estava valendo quando o cálculo foi feito. Ao emitir o relatório de um cálculo antigo depois de alterar a marcação, a memória de cálculo pode não corresponder aos valores calculados.
- **Alterações fora da tela Eventos:** se o campo **Incide sobre médias** ou a unidade do evento forem alterados por importação ou padronização de eventos, uma marcação pode ficar ativa sem efeito. Nesse caso, abra o evento na tela **Eventos** e salve novamente.
- **Recálculo de médias desativado:** quando o recálculo de médias por evento está desativado pelo parâmetro **mgepes.desativa.recalculo.media.evento**, a **Média sem incorporação** também deixa de ter efeito.
- **Não é retroativo:** as marcações valem para os cálculos feitos depois de marcar o evento. Cálculos já gravados não são alterados.

### Perguntas frequentes

**As marcações não aparecem no evento. O que verificar?**

Confira o campo **Incide sobre médias** na aba **Avançado**. Com **Não incide**, nenhuma marcação é exibida. A **Média sem incorporação** só é exibida com **Incide nas médias pelo índice**.

**Preciso marcar os eventos reflexivos também?**

Depende. Cada reflexivo segue a própria marcação. Para tirar as verbas incorporadas também da parcela dos reflexivos, marque a **Média sem incorporação** em cada um deles.

**A Média sem incorporação vale para mensalista?**

Sim. Para o mensalista, a base do recálculo passa a ser o salário mensal, sem as verbas incorporadas.

**O colaborador era horista e passou a mensalista. O evento marcado com Média de Salário Hora entra na média?**

Não. O sistema confere o tipo de salário na data do cálculo. Se o colaborador é mensalista nessa data, o evento fica fora da média, mesmo nos meses em que ele era horista.

**O cabeçalho do Relatório de Médias continua mostrando a base com a incorporação. Está correto?**

Sim. O cabeçalho não muda com a marcação. Somente a memória de cálculo do evento marcado passa a mostrar **Sal.Base** e a base sem as verbas incorporadas.

**Como voltar ao cálculo anterior?**

Desmarque a opção no evento e salve. Os próximos cálculos voltam a considerar o evento como antes.
