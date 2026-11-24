---
id: "44530448582167"
titulo: "Relatório de Férias Gozadas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44530448582167-Relat%C3%B3rio-de-F%C3%A9rias-Gozadas"
trilha: "Manual do Produto > Pessoas+ > Férias > Aviso, Recibos e Relatórios de Férias"
atualizado_em: "2026-10-27T12:49:04Z"
rotulos: ["Configurações", "Relatórios Formatados", "Relatórios", "Departamento", "Cargo", "jrxml", "Folha de Pagamento", "Painel de Configurações", "ID: br.com.sankhya.rh.ConfiguracoesDaFolha", "Férias", "Pessoal+", "Pessoas+", "Período Aquisitivo", "Abono Pecuniário", "Departamento Pessoal", "Férias Gozadas", "Relatório de Férias Gozadas", "Relação de Férias Gozadas", "Relatórios Padrão", "Período de Gozo", "Download de Relatórios Padrão", "Relatório de Férias", "Relatórios de Férias", "Férias Concedidas", "Dias de Férias", "Modelo de Relatório", "Relatório Padrão", "Configurações do Pessoal+", "Dt. Inicial", "Dt. Final", "Download de Relatórios", "Férias Usufruídas", "Controle de Férias", "Conferência de Férias"]
---

# Relatório de Férias Gozadas

**Módulo:** Pessoal+
**Versão Mínima:** 5.136
**Caminho de Acesso:** Pessoal+ > Configurações > Painel de Configurações > Download de Relatórios Padrão
**ID da Tela:** br.com.sankhya.rh.ConfiguracoesDaFolha

---

### O que é e para que serve

O **Relatório de Férias Gozadas** lista as férias usufruídas pelos colaboradores em um período, com o período aquisitivo, o período de gozo, a quantidade de dias de férias e os dias de abono pecuniário de cada um.

Use o relatório para conferir as férias concedidas no mês ou no ano, responder a auditorias e fiscalizações e apoiar o planejamento de férias da empresa.

O relatório faz parte dos modelos padrão do Pessoal+ e está disponível na opção **Download de Relatórios Padrão** do **Painel de Configurações**. Não é necessário solicitar scripts ou executar consultas no banco de dados para obtê-lo.

### Antes de começar

Confira se:

- você tem acesso ao **Painel de Configurações** (Pessoal+ > Configurações);
- você tem acesso à tela **Relatórios Formatados** (Configurações > Avançado), onde o relatório é cadastrado e gerado. Essa liberação é feita pelo administrador do sistema na tela **Acessos** (Configurações > Controle de Acesso);
- as férias dos colaboradores estão lançadas com a **data de saída** preenchida. Férias sem data de saída não são apresentadas no relatório.

### Jornada de Uso

#### Baixar o relatório

1. Acesse o **Painel de Configurações** (Pessoal+ > Configurações).
2. Clique em **Download de Relatórios Padrão**.
3. Na lista de relatórios, localize **Relatório de Férias Gozadas** e clique no ícone de download da linha.
4. Aguarde a mensagem **Download realizado com sucesso.**

   ![Relatório de Férias Gozadas na lista do Download de Relatórios Padrão](https://ajuda.sankhya.com.br/hc/article_attachments/44558991325975)

O sistema baixa um arquivo **.zip** com o modelo do relatório (arquivo **.jrxml**).

5. Extraia o arquivo **.jrxml** do **.zip** em uma pasta do seu computador.

#### Cadastrar o relatório formatado

1. Acesse a tela **Relatórios Formatados** (Configurações > Avançado).
2. Clique em **Adicionar Relatório** e crie um novo relatório.
3. Preencha a **Descrição** com um nome que facilite a busca, por exemplo, **Relatório de Férias Gozadas**.
4. Salve o cadastro.
5. Na aba **Arquivos**, clique em **Adicionar** e anexe o arquivo **.jrxml** extraído do **.zip**.
6. Confirme.

   ![Cadastro do Relatório de Férias Gozadas em Relatórios Formatados](https://ajuda.sankhya.com.br/hc/article_attachments/44559140876055)

O cadastro é feito uma única vez. Depois disso, o relatório pode ser gerado sempre que necessário.

#### Gerar o relatório

1. Na tela **Relatórios Formatados** (Configurações > Avançado), selecione o **Relatório de Férias Gozadas**.
2. Clique no botão de visualização do relatório.
3. Preencha os parâmetros:
   - **Empresa:** informe a empresa que deseja consultar. Deixe em branco para listar as férias de **todas as empresas**;
   - **Dt. Inicial** e **Dt. Final:** informe o período de consulta. Esses campos são obrigatórios.
4. Clique em **Ok** para gerar o relatório.

O relatório é organizado por empresa e, dentro de cada empresa, em ordem alfabética pelo nome do colaborador.

![Relatório de Férias Gozadas gerado](https://ajuda.sankhya.com.br/hc/article_attachments/44559006886039)

#### Entender as informações do relatório

O topo do relatório apresenta o período consultado, e o cabeçalho de cada empresa apresenta o código, a razão social e o CNPJ. Ao final, é exibido o **Total de Funcionários** listados. Para cada férias, o relatório apresenta:

| Coluna | O que apresenta |
| --- | --- |
| **Código** | Código do colaborador |
| **Nome do Funcionário** | Nome do colaborador |
| **Departamento** | Departamento do colaborador |
| **Cargo** | Cargo do colaborador |
| **Período Aquisitivo** | Data inicial e data final do período aquisitivo das férias |
| **Período de Gozo** | Data de saída e data de término das férias |
| **Dias de Férias** | Quantidade de dias de férias gozados |
| **Abono Pecuniário** | Quantidade de dias convertidos em abono pecuniário |

### Pontos de Atenção

- Uma férias é apresentada quando a **data de saída** ou a **data de término do gozo** está dentro do período informado. Por exemplo, ao consultar outubro, aparecem as férias iniciadas em outubro e as férias iniciadas em setembro que terminaram em outubro.
- Férias que **começam antes** da **Dt. Inicial** e **terminam depois** da **Dt. Final** não são apresentadas. Para consultar férias longas, amplie o período de consulta.
- Somente férias com a **data de saída** preenchida são apresentadas.
- O departamento e o cargo apresentados são os **atuais** do colaborador, e não os da época das férias.
- Os modelos de relatório baixados pela opção **Download de Relatórios Padrão** podem ser atualizados em novas versões do sistema. Se houver atualização do Relatório de Férias Gozadas, baixe o modelo novamente e substitua o arquivo na aba **Arquivos** do relatório formatado.

### Perguntas frequentes

**Ainda preciso dos scripts de banco de dados para emitir o relatório?**

Não. O relatório está disponível na opção **Download de Relatórios Padrão** do **Painel de Configurações**, com as mesmas informações dos scripts utilizados anteriormente.

**Como emitir o relatório de todas as empresas de uma só vez?**

Deixe o parâmetro **Empresa** em branco ao gerar o relatório. As férias serão listadas separadas por empresa.

**As férias de um colaborador não aparecem no relatório. O que verificar?**

Verifique se:

- as férias estão lançadas com a **data de saída** preenchida;
- a data de saída ou a data de término do gozo está dentro do período informado;
- as férias não começam antes da **Dt. Inicial** e terminam depois da **Dt. Final**. Nesse caso, amplie o período de consulta;
- o parâmetro **Empresa** corresponde à empresa do colaborador ou está em branco.

**O Relatório de Férias Gozadas não aparece na lista do Download de Relatórios Padrão. O que fazer?**

O relatório está disponível a partir da versão **5.136**. Verifique se o seu ambiente está atualizado.
