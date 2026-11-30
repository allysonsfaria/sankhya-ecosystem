---
id: "17268960280727"
titulo: "Como gerar o resumo da folha"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha"
trilha: "Manual do Produto > Pessoas+ > Folha Mensal > Conferência e Auditoria da Folha"
atualizado_em: "2026-11-30T17:30:53Z"
rotulos: ["Processos", "FPREGFISCAL", "ID: br.com.sankhya.rh.GerenciadorFolha", "Folha de Pagamento", "Painel de Configurações", "Registro Fiscal", "GPS", "Gerenciador de Folhas", "Rescisão", "FPRELRESFOLHA", "FGTS", "Desoneração da folha", "FGTS Digital", "INSS Patronal", "Pessoal+", "Pessoas+", "FPCOMPENSCAMPO9", "Grupo de Decisores", "ZERARESC", "Resumo da Folha", "Base INSS", "Licença-maternidade", "Base IRRF", "Parte Empresa", "INSS Empresa", "Conferência da folha", "Evento 995", "Truncamento", "INSS sobre a Receita Bruta", "Compensação de INSS", "Multa do FGTS", "FGTS NORMAL", "Dados FGTS", "S-5003", "ZERARFER", "Retenção de terceiros", "PIS sobre a folha", "CNPJ da Filial"]
---

# Como gerar o resumo da folha

**Módulo:** Pessoal+
**Caminho de Acesso:** Pessoal+ > Rotinas Folha > Gerenciador de Folhas > Resumo da Folha
**ID da Tela:** br.com.sankhya.rh.GerenciadorFolha

---

### Sumário

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#o-que-e)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#antes-de-comecar)
- [Jornada de uso](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#jornada)
  1. [Localizar a folha calculada](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#etapa1)
  2. [Configurar e gerar o Resumo da Folha](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#etapa2)
  3. [Conferir o FGTS no corpo e no rodapé](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#etapa3)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#pontos-de-atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#faq)

---

### O que é e para que serve

O **Resumo da Folha** gera um relatório analítico da folha calculada. Com ele, você confere valores, contribuições e totais por funcionário de forma rápida e segura.

### Antes de começar

Antes de gerar o resumo, verifique:

**Acesso à(s) empresa(s)**

O usuário deve estar no **Grupo de Decisores** das empresas, no **Painel de Configurações**.

1. Acesse o **Painel de Configurações** (Pessoal+ > Configurações > Painel de Configurações).
2. Vá até a seção **Grupo de Decisores**.
3. Clique no card do **grupo de usuários** e confira se a empresa está na lista ao lado direito da tela.
4. Se não estiver, clique no sinal de **adição** e inclua a empresa.

[GIF animado: Imagem 1: Se não estiver, clique no sinal de adição e inclua a empresa.](https://ajuda.sankhya.com.br/hc/article_attachments/39732942951703)

**Permissão para gerar o resumo da folha**

1. Acesse o **Painel de Configurações** (Pessoal+ > Configurações > Painel de Configurações).
2. Vá até a seção **Configuração de Permissões**.
3. Selecione a tela **Gerenciador de Folhas** e o grupo de usuários.
4. Confira se a permissão **Resumo da Folha** está habilitada.

[GIF animado: Imagem 2: Confira se a permissão Resumo da Folha está habilitada.](https://ajuda.sankhya.com.br/hc/article_attachments/39733137591063)

**Folha calculada**

A folha deve estar **calculada** na referência desejada.

**Registro Fiscal por Departamento (quando aplicável)**

Se a empresa usa o Registro Fiscal por departamentos (parâmetro **FPREGFISCAL**), preencha o campo **Registro Fiscal** na aba **Geral** do cadastro de **todos os departamentos**. O departamento é usado apenas nos casos de tomadores de serviço.

📚 Consulte [**Cadastro do Registro Fiscal**](https://ajuda.sankhya.com.br/hc/pt-br/articles/39123464898199).

**Configuração das bases de cálculo**

- **Base IRRF:** evento **1904** com Identificação da base = **12**.
- **Base INSS:** evento **1901** com Identificação da base = **8**.

📚 Consulte [**Cadastro de Eventos (Rubricas) da Folha de Pagamento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/33041194565911).

### Jornada de uso

#### 1. Localizar a folha calculada

1. Acesse o **Gerenciador de Folhas** (Pessoal+ > Rotinas Folha).
2. Filtre por **Empresa**, **Referência**, **Tipo da folha** e **Status**.

   ![Imagem 3: Filtre por Empresa , Referência , Tipo da folha e Status .](https://ajuda.sankhya.com.br/hc/article_attachments/17268683476759)
3. Localize a folha calculada e clique sobre ela.

📚 Consulte [**Gerenciador de Folhas**](https://ajuda.sankhya.com.br/hc/pt-br/articles/40106318532247).

#### 2. Configurar e gerar o Resumo da Folha

1. Clique no botão **Resumo da Folha** (ícone da impressora).

   ![Imagem 4: Clique no botão Resumo da Folha (ícone da impressora).](https://ajuda.sankhya.com.br/hc/article_attachments/17268661235607)
2. No pop-up, configure as abas conforme a sua necessidade: **Empresas**, **Geração**, **Departamentos**, **Ordenação Funcionários** e **Funcionários**.

   ![Imagem 5: No pop-up, configure as abas conforme a sua necessidade: Empresas , Geração , Departamentos , Ordenação Funcionários e…](https://ajuda.sankhya.com.br/hc/article_attachments/17268714344087)

   ![Imagem 6: No pop-up, configure as abas conforme a sua necessidade: Empresas , Geração , Departamentos , Ordenação Funcionários e…](https://ajuda.sankhya.com.br/hc/article_attachments/17268706062359)
3. Clique em **Download PDF** ou em **Pré-visualizar**.

   ![Imagem 7: Clique em Download PDF ou em Pré-visualizar .](https://ajuda.sankhya.com.br/hc/article_attachments/35934417899031)

| **💡 Dica**   - Use os mesmos tipos de folha da geração da GPS para manter a consistência das conferências. - Gere o resumo agrupado por Matriz/Filial para conferir com o e-CAC. - Use o resumo por departamento apenas para análises internas detalhadas. |
| --- |

#### 3. Conferir o FGTS no corpo e no rodapé

O Resumo da Folha apresenta o Fundo de Garantia do Tempo de Serviço (FGTS) em dois pontos, com formas de cálculo diferentes:

- **Corpo do relatório**: o sistema apresenta o evento **995 – FGTS NORMAL** de cada colaborador. O valor é calculado individualmente: o sistema aplica o percentual de FGTS sobre a base de FGTS do colaborador e **trunca** o resultado em duas casas decimais, ou seja, descarta as casas excedentes sem arredondar. Os totais do evento 995 no corpo são a soma desses valores individuais já truncados.
- **Rodapé do relatório**: na seção **Total Guia** (ou **Total Geral Guia**, no total geral), o quadro **Dados FGTS** soma primeiro as bases de FGTS de todos os colaboradores e depois aplica o percentual sobre essa base total. O truncamento em duas casas decimais acontece uma única vez, sobre o valor total. O quadro separa as linhas **Remuneração s/13 Sal**, **Remuneração c/13 Sal** e **Remun. s/13 Rescisão**, agrupadas por percentual, e fecha com a linha **Total**.

Como o truncamento individual descarta frações de centavo de cada colaborador, a soma do evento 995 no corpo pode ficar alguns centavos **abaixo** do valor apresentado em **Dados FGTS** no rodapé. Quanto maior o número de colaboradores, maior tende a ser a diferença. Esse comportamento é esperado e não indica erro no cálculo da Folha de Pagamento.

**Exemplo** (percentual de FGTS de 8%):

| Colaborador | Base de FGTS | Cálculo sem truncar | Evento 995 (truncado) |
| --- | --- | --- | --- |
| Colaborador A | R$ 1.234,56 | R$ 98,7648 | R$ 98,76 |
| Colaborador B | R$ 2.345,67 | R$ 187,6536 | R$ 187,65 |
| Colaborador C | R$ 3.456,78 | R$ 276,5424 | R$ 276,54 |
| **Total** | **R$ 7.037,01** | — | **R$ 562,95** |

No rodapé, o sistema calcula 8% sobre a base total de R$ 7.037,01, o que resulta em R$ 562,9608, truncado para **R$ 562,96**. A diferença de R$ 0,01 em relação ao corpo vem apenas do momento em que o truncamento é aplicado.

| **⚠️** **Atenção**  Para conferir o FGTS a recolher, não use a soma do evento 995 do corpo do Resumo da Folha. Use o evento S-5003 – Informações do FGTS por Trabalhador, que é o retorno do eSocial com o FGTS apurado. O valor do S-5003 fica alinhado ao total de **Dados FGTS** no rodapé, e não à soma do evento 995 no corpo.  No dashboard **S-5003 - Conferência de Informações do FGTS por Trabalhador**, a coluna **Depósito Mensal (Sistema)** também é formada pelo evento 995 de cada colaborador. A soma dessa coluna segue, portanto, a mesma lógica do corpo do Resumo da Folha. O valor apurado pelo eSocial aparece na coluna **Depósito Mensal (eSocial)**.  📚 Consulte [**Relatório S-5003 (FGTS por trabalhador)**](https://ajuda.sankhya.com.br/hc/pt-br/articles/36626761293591). |
| --- |

### Pontos de atenção

#### Parâmetros importantes

- **FPRELRESFOLHA**: define o código do modelo do relatório cadastrado na tela **Relatórios Formatados**.
- **FPCOMPENSCAMPO9**: ativa a compensação dos valores de **retenção de terceiros**. Quando habilitado, o sistema deduz automaticamente o valor retido nas notas das contribuições previdenciárias devidas no mês, incluindo valores de outras entidades e fundos. Assim, esses valores são compensados diretamente na competência.
- **ZERARESC**: apresenta o valor líquido das rescisões que estiverem zeradas.
- **ZERARFER**: apresenta o valor líquido das folhas de férias que estiverem zeradas.

📚 Consulte [**Zeramento de Férias e Rescisão no Resumo da Folha**](https://ajuda.sankhya.com.br/hc/pt-br/articles/4544050476951).

#### Valor Parte Empresa

Confira se a opção **INSS Emp. Func** está marcada na aba **Geral** do **Registro Fiscal** vinculado à empresa. Confira também os percentuais dos tributos e encargos da empresa que compõem os cálculos e as guias.

Se a empresa tem processos judiciais ou administrativos com isenção de **INSS Empresa**, os eventos cadastrados na aba **Eventos** desses processos saem da base da Parte Empresa. Quando a Parte Empresa ficar abaixo do percentual aplicado sobre a base do patronal, confira se algum evento está cadastrado em mais de um processo ativo com essa isenção. Nesse caso, o valor do evento sai da base uma vez para cada processo.

📚 Consulte [**Processos Judiciais e Administrativos**](https://ajuda.sankhya.com.br/hc/pt-br/articles/4405166245655#AbaEventos).

#### CNPJ da filial no relatório

Para ver o **CNPJ da Filial** no relatório, deixe a opção **Imprimir apenas totalizadores** desmarcada. Assim, o relatório apresenta:

- no primeiro cabeçalho, as informações da **Matriz**;
- logo abaixo da **Competência**, os dados da **Filial**, incluindo o CNPJ.

Com a opção marcada, o sistema exibe apenas os totalizadores, sem detalhar as informações por estabelecimento.

#### Contribuições Previdenciárias (INSS sobre a Receita Bruta)

As **Contribuições Previdenciárias (INSS sobre a Receita Bruta)** só são apresentadas quando o campo **Valor do INSS da Receita Bruta**, na aba **Desoneração da Folha** do **Registro Fiscal**, tem **valor maior que zero**.

#### Retenção de terceiros

Para que os valores de **retenção de terceiros** sejam gerados **na guia GPS e no Resumo da Folha**:

- **Parâmetro FPCOMPENSCAMPO9 ligado**: habilita a compensação dos valores de retenção de terceiros nas contribuições previdenciárias.
- **Na geração da guia GPS**, deixe desmarcada a opção **Utiliza valor de retenção no 13º salário**. As retenções não se aplicam às folhas de 13º salário.
- **Na geração do Resumo da Folha**, selecione os mesmos tipos de folha usados na geração da GPS, **exceto o 13º Salário**, que não participa dessa dedução.

#### PIS sobre a folha

1. Na tela **Registro Fiscal**, aba **Geral**, marque que a **Empresa** é **Contribuinte** e informe o **Código de Receita** e a **Alíquota**.
2. Crie os eventos com as bases de cálculo configuradas:
   - Evento Base PIS = 20;
   - Evento PIS = 114;
   - desmarque a opção **Imprime em documentos** nesses dois eventos;
   - vincule a [base de cálculo do PIS](https://ajuda.sankhya.com.br/hc/pt-br/articles/28240000315543-PIS-sobre-a-folha-de-pagamento#Basedec%C3%A1lculo) a todos os eventos que dependem dela.
3. Na Folha Mensal, calcule todos os eventos do item anterior, individual ou coletivamente.

📚 Consulte [**PIS sobre a folha de pagamento**](https://ajuda.sankhya.com.br/hc/pt-br/articles/28240000315543).

#### Licença-maternidade: conferência de INSS e compensação

Os valores pagos a título de licença-maternidade **não têm incidência de INSS patronal** e podem ser usados para **compensação**. Se houver divergência nos valores apurados, verifique:

1. **Configuração dos eventos de licença-maternidade:** os eventos de licença gestante devem estar com a **identificação** correta. Essa identificação é indispensável para que o **Resumo da Folha**, a **Guia GPS** e a **Integração com o Financeiro** calculem corretamente a compensação e a apuração previdenciária.
2. **Opções na emissão do Resumo da Folha:** na aba **Resumos**, marque **Demonstrar Resumos de Previdência e FGTS** e **Utiliza Valores de Retenção/Compensação de INSS**. Essas opções são necessárias para empresas com valores de licença-maternidade a compensar.

#### Rescisões

Se o valor da multa do FGTS no resumo da rescisão for diferente do valor exibido no FGTS Digital, verifique o evento usado no cálculo e a fórmula configurada para a multa.

#### Divergência de valores

Sempre que houver divergência de valores, revise as bases de cálculo dos eventos.

### Perguntas frequentes

**1. Não consigo gerar o Resumo da Folha. O que verificar?**

Confira se o usuário está no **Grupo de Decisores** da empresa, se tem a permissão **Resumo da Folha** na tela **Gerenciador de Folhas** e se a folha está calculada na referência. Veja a seção [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#antes-de-comecar).

Se o sistema exibir a mensagem "Não foi possível gerar o resumo da folha. Motivo: null", confira a seção **PIS sobre a folha** do Registro Fiscal.

📚 Consulte [**Não foi possível gerar o resumo da folha. Motivo: null**](https://ajuda.sankhya.com.br/hc/pt-br/articles/31062441514007).

**2. Por que a soma do evento 995 no corpo é menor que o FGTS do rodapé?**

Porque o corpo trunca o FGTS de cada colaborador em duas casas decimais, e o rodapé trunca uma única vez, sobre a base total. A diferença de alguns centavos é esperada. Veja o exemplo na [etapa 3](https://ajuda.sankhya.com.br/hc/pt-br/articles/17268960280727-Como-gerar-o-resumo-da-folha#etapa3).

**3. Qual valor devo usar para conferir o FGTS a recolher?**

Use o **S-5003 – Informações do FGTS por Trabalhador**, retorno do eSocial. O valor dele fica alinhado ao total de **Dados FGTS** no rodapé, e não à soma do evento 995 no corpo.

**4. A Parte Empresa ficou menor do que o percentual sobre a base do patronal. O que conferir?**

Confira se a opção **INSS Emp. Func** está marcada no Registro Fiscal e se os percentuais estão corretos. Se a empresa tem processos com isenção de **INSS Empresa**, veja se algum evento está cadastrado em mais de um processo ativo. Nesse caso, o valor do evento sai da base uma vez para cada processo.

**5. Por que o CNPJ da filial não aparece no relatório?**

Porque a opção **Imprimir apenas totalizadores** está marcada. Desmarque-a para que o relatório mostre os dados da Matriz e da Filial.

**6. Por que as Contribuições Previdenciárias sobre a Receita Bruta não aparecem?**

Elas só aparecem quando o campo **Valor do INSS da Receita Bruta**, na aba **Desoneração da Folha** do Registro Fiscal, tem valor maior que zero.

**7. A retenção de terceiros não aparece no Resumo da Folha. O que verificar?**

Confira se o parâmetro **FPCOMPENSCAMPO9** está ligado e se os tipos de folha do resumo são os mesmos da GPS, sem o 13º Salário. Na GPS, a opção **Utiliza valor de retenção no 13º salário** deve estar desmarcada.

**8. A multa do FGTS da rescisão está diferente da do FGTS Digital. O que verificar?**

Confira o evento usado no cálculo e a fórmula configurada para a multa.
