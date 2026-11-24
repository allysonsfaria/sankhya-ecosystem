---
id: "44601288480535"
titulo: "Como gerar o relatório de conferência de tributos e FGTS do processo trabalhista"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44601288480535-Como-gerar-o-relat%C3%B3rio-de-confer%C3%AAncia-de-tributos-e-FGTS-do-processo-trabalhista"
trilha: "Manual do Produto > Pessoas+ > Processos Trabalhistas > Processo Trabalhista no eSocial"
atualizado_em: "2026-10-28T18:29:03Z"
rotulos: ["INSS", "Divergências", "eSocial", "ID: br.com.sankhya.ProcessoTrabalhista", "Processo Trabalhista", "Pensão Alimentícia", "Excel", "Pessoal+", "Pessoas+", "IRRF", "RRA", "Rastreabilidade", "S-2501", "PDF", "Rotinas Folha", "Departamento Pessoal", "Processos Trabalhistas", "Relatório de Conferência", "Conferência de Tributos", "S-2500", "Relatório de Conferência de Tributos e FGTS", "Conferência de FGTS", "S-5501", "S-5503", "FGTS Processo Trabalhista", "Contribuição Previdenciária", "Situação Geral", "Recibo de Origem", "Depósito Judicial", "CPF do Trabalhador", "Número do Processo", "Reclamatória Trabalhista", "Tributos Decorrentes de Processo Trabalhista", "Código de Receita", "Resumo Executivo", "Bases Previdenciárias", "Depósito FGTS", "Dedução por Dependentes", "Exigibilidade Suspensa", "Novo relatório disponível"]
---

# Como gerar o relatório de conferência de tributos e FGTS do processo trabalhista

**Módulo:** Pessoal+
**Versão Mínima:** 5.137
**Caminho de Acesso:** Pessoal+ > Rotinas Folha > Processo Trabalhista
**ID da Tela:** br.com.sankhya.ProcessoTrabalhista

---

### O que é e para que serve

O **Relatório de Conferência de Tributos e FGTS - Processo Trabalhista** compara o que a empresa informou no processo trabalhista e enviou ao eSocial com o que o eSocial consolidou e devolveu nos totalizadores:

- **Tributos:** o que foi informado na tela **Processo Trabalhista** e enviado no **S-2501** comparado com o retorno do **S-5501**;
- **FGTS:** o que foi informado na tela **Processo Trabalhista** e enviado no **S-2500** comparado com o retorno do **S-5503**;
- **Bases previdenciárias:** as bases informadas para o **S-2500** comparadas com as bases informadas para o **S-2501**, por trabalhador e período.

O relatório abre com um resumo que indica se o processo está **Conforme** ou **Com Divergências** e lista cada divergência encontrada. Assim, não é preciso abrir e comparar os XMLs dos eventos manualmente, trabalhador a trabalhador.

O relatório pode ser gerado em **PDF** ou **Excel (xlsx)**, para conferência interna, auditoria ou fiscalização.

📚Para conhecer todas as etapas do processo trabalhista no Pessoal+, consulte o artigo [**Processo trabalhista no eSocial: o que é e como funciona**](https://ajuda.sankhya.com.br/hc/pt-br/articles/42892126435095).

### Antes de começar

Confira se:

- você tem acesso à tela **Processo Trabalhista** (Pessoal+ > Rotinas Folha). Essa liberação é feita pelo administrador do sistema na tela **Acessos** (Configurações > Controle de Acesso);
- o processo trabalhista está cadastrado e os eventos **S-2500** e **S-2501** foram enviados ao eSocial;
- os retornos **S-5501** e **S-5503** já foram recebidos. O relatório pode ser gerado sem eles, mas, nesse caso, apresenta os valores do retorno zerados ou como não localizados (veja **Pontos de Atenção**).

### Jornada de Uso

#### Gerar o relatório

1. Acesse a tela **Processo Trabalhista** (Pessoal+ > Rotinas Folha).
2. No painel de filtros, informe a **Empresa**.
3. No canto inferior direito da tela, clique no ícone de relatório, posicionado acima do botão **+**. Ao passar o mouse sobre ele, aparece o nome **Relatório de Conferência de Tributos e FGTS - Processo Trabalhista**.
4. Na janela **Relatório de conferência de tributos e FGTS do processo trabalhista**, preencha pelo menos um dos campos, somente com números:

   - **CPF do Trabalhador:** exibe todos os processos do trabalhador e os demais trabalhadores vinculados a esses processos;
   - **Número do Processo:** exibe todos os trabalhadores vinculados ao processo informado.
5. Em **Formato**, selecione **PDF** ou **Excel (xlsx)**.
6. Clique em **Gerar relatório**. O botão é habilitado depois que o CPF ou o número do processo é preenchido.

   ![Geração do Relatório de Conferência de Tributos e FGTS na tela Processo Trabalhista](https://ajuda.sankhya.com.br/hc/article_attachments/44602316830743)

Os dois campos podem ser preenchidos juntos para restringir o relatório ao trabalhador dentro daquele processo.

#### Entender as informações do relatório

O cabeçalho do relatório apresenta a empresa declarante do processo, o CNPJ, o número do processo, a **Data da Sentença** (ou da conciliação, quando o processo tem origem na CCP ou no Ninter), as competências de **Apuração FGTS** e as competências de **Apuração Pagamento/Tributos**.

As informações são agrupadas por **CPF do trabalhador**. Quando o mesmo CPF tem mais de um processo, cada processo aparece em um bloco próprio. No PDF, o relatório tem 7 páginas; no Excel, as mesmas informações ficam em 7 abas, na mesma ordem:

| Página / aba | O que apresenta |
| --- | --- |
| **1. Resumo Executivo** | **Situação Geral** do processo (**Conforme** ou **Com Divergências**), quantidade de divergências encontradas, totais reconhecidos pelo eSocial (contribuição previdenciária e IRRF do S-5501 e FGTS do S-5503) e a tabela **Divergências e Pendências Encontradas**, com a origem, o CPF, a descrição, o valor e a página onde cada divergência está detalhada |
| **2. Identificação e Rastreabilidade dos Eventos e Resumo de Tributos** | Para cada retorno (S-5501 e S-5503), o **Recibo de Origem** do evento que gerou aquele retorno, o tipo de envio (**Original** ou **Retificação**) e o ambiente (**Produção** ou **Homologação**). Em seguida, o resumo de tributos por período e código de receita, com o valor informado, o valor consolidado no S-5501 e a diferença |
| **3. Composição por CPF** | Tributos informados para cada trabalhador e a tabela **Conferência de Bases Previdenciárias**, que compara as bases mensal e de 13º salário informadas para o S-2500 e para o S-2501 no mesmo período |
| **4. Complementos de IRRF** | Rendimentos tributáveis, isenções (moléstia grave, aposentadoria 65+), juros de mora, previdência oficial e outros rendimentos isentos de cada linha de IRRF. Para o código de receita **056152** (CCP/Ninter), também apresenta diárias, ajuda de custo, indenização, abono pecuniário e auxílio moradia |
| **5. Dependentes, pensão e processos** | Dedução por dependentes, pensão alimentícia, processos de não retenção ou depósito judicial, deduções com exigibilidade suspensa e dependentes ainda não cadastrados no eSocial |
| **6. Detalhamento RRA** | Descrição, quantidade de meses, custas judiciais e honorários de advogados, quando há código de receita **188951** (IRRF - RRA) |
| **7. FGTS por origem** | Comparação do FGTS por trabalhador e referência (veja abaixo) |

#### Entender a comparação de FGTS

Para cada trabalhador e referência, o relatório apresenta o estabelecimento, a categoria do trabalhador, o tipo do valor e a alíquota aplicada:

| Tipo do valor | Alíquota |
| --- | --- |
| **71** - FGTS do processo trabalhista | 8% |
| **72** - Aprendiz / Contrato Verde e Amarelo | 2% |
| **73** - Indenização compensatória do empregado doméstico | 3,2% |

Em seguida, uma tabela apresenta sempre as três origens de FGTS: **Base FGTS ainda não declarado reconhecido no processo**, **Base FGTS declarado na SEFIP mas não recolhido** e **Base FGTS declarado no eSocial mas não recolhido**. Para cada origem, o relatório compara:

- a base informada (S-2500) com a base reconhecida (S-5503) e a diferença entre elas;
- o **Depósito Esperado**, calculado pelo relatório aplicando a alíquota sobre a base informada, com o depósito reconhecido no S-5503 e a diferença entre eles.

Ao final de cada trabalhador, são apresentados três totais: **FGTS Esperado (S-2500)**, **FGTS Reconhecido (S-5503)** e **Diferença Total**.

### Pontos de Atenção

- O relatório é somente de consulta. Ele não corrige, não retifica e não reenvia nenhum evento.
- Os valores do lado informado vêm do que foi preenchido na tela **Processo Trabalhista**, que é o mesmo dado enviado nos eventos S-2500 e S-2501.
- **Filtro por CPF:** o S-5501 consolida os tributos por processo, e não por trabalhador. Por isso, quando o relatório é gerado só pelo CPF, a parte de tributos apresenta o que foi informado para o trabalhador, sem a coluna de diferença. Para comparar os tributos com o S-5501, gere o relatório pelo **Número do Processo**.
- **Filtro por número do processo:** os tributos de todos os trabalhadores são somados por período e código de receita antes da comparação com o S-5501. Quando um período ou código de receita existe em um lado e não no outro, a linha é apresentada como **não localizado**.
- **"—" e "0,00" no FGTS:** a origem sem valor em nenhum dos lados aparece com **"—"** e não gera divergência. A origem com valor em apenas um dos lados aparece com **0,00** no lado sem valor e é tratada como divergência. Isso acontece, por exemplo, quando o S-5503 ainda não retornou.
- A **Situação Geral** só fica **Conforme** quando todas as comparações (tributos, FGTS e bases previdenciárias) têm diferença zero.
- Quando um evento de origem é retificado, a comparação usa o retorno mais recente. Confira o **Recibo de Origem** para identificar a qual envio o retorno corresponde.
- Os valores de RRA e dos complementos de IRRF são apresentados como foram informados, sem recálculo. O relatório também não valida se a alíquota de FGTS aplicada pelo eSocial está correta para a categoria.
- O relatório contém CPF e valores de remuneração e tributos dos trabalhadores. Tenha cuidado ao compartilhar o arquivo gerado.
- Nos primeiros acessos à tela **Processo Trabalhista** após a atualização, aparece o aviso **Novo relatório disponível**. Para não exibi-lo mais, marque **Não mostrar este aviso novamente** e clique em **Entendi**. Se a opção não for marcada, o aviso volta a aparecer nos próximos acessos por até 90 dias, contados do seu primeiro acesso à tela.

### Perguntas frequentes

**O botão Gerar relatório está desabilitado. O que fazer?**

Preencha pelo menos um dos campos: **CPF do Trabalhador** ou **Número do Processo**. O botão é habilitado assim que um deles é informado.

**Por que a diferença de tributos não aparece quando gero o relatório pelo CPF?**

O retorno S-5501 do eSocial consolida os tributos pelo processo inteiro, sem separar por trabalhador. Por isso, não é possível comparar os tributos de um único CPF. Gere o relatório pelo **Número do Processo** para ver a comparação com o S-5501. A comparação de FGTS continua sendo feita por CPF nos dois filtros.

**O relatório aponta divergência no FGTS, mas o processo ainda não teve retorno do S-5503. Está correto?**

Sim. Enquanto o S-5503 não retorna, os valores reconhecidos aparecem como **0,00** e a diferença é apresentada como divergência. Gere o relatório novamente depois que o retorno for recebido.

**Encontrei uma divergência. O relatório corrige o evento?**

Não. O relatório apenas aponta as divergências. As correções devem ser feitas na tela **Processo Trabalhista**, com o reenvio dos eventos ao eSocial quando necessário.

**Retifiquei o S-2501. Qual retorno o relatório considera?**

O retorno mais recente. A coluna **Recibo de Origem**, na página de rastreabilidade, mostra o recibo do envio que gerou cada retorno, e a coluna de tipo de envio indica se ele é **Original** ou **Retificação**.

**Não encontro o ícone do relatório na tela Processo Trabalhista. O que verificar?**

O relatório está disponível a partir da versão **5.137**. Verifique se o seu ambiente está atualizado. O ícone fica no canto inferior direito da tela, acima do botão **+**.
