---
id: "44648024907671"
titulo: "Como lançar o Atestado de Saúde Ocupacional (ASO)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44648024907671-Como-lan%C3%A7ar-o-Atestado-de-Sa%C3%BAde-Ocupacional-ASO"
trilha: "Manual do Produto > Pessoas+ > SST – Saúde e Segurança do Trabalho > Saúde Ocupacional"
atualizado_em: "2026-10-30T11:52:10Z"
rotulos: ["SST", "eSocial", "Atestado de Saúde Ocupacional", "ID: br.com.sankhya.rh.AtestadoSaudeOcupacional", "Central do eSocial", "Pessoal+", "S-2200", "CRM", "Cadastros", "Saúde Ocupacional", "ASO", "Exame Ocupacional", "Exames", "Atestado de Saúde Ocupacional (ASO)", "Lançar ASO", "Cadastrar ASO", "Incluir novo ASO", "Admissional", "Demissional", "Retorno ao trabalho", "Mudança de função", "Monitoração Pontual", "Incluir Exame", "Procedimento Diagnóstico", "Tabela 27", "Médico Responsável", "CNES", "Profissionais Responsáveis pelo Ambiente", "Requisição de Admissão", "Monitoramento da Saúde do Trabalhador", "S-2300", "Tipo de ASO", "Resultado do ASO", "Periódico", "Ordem do Exame", "PCMSO", "S-2220"]
---

# Como lançar o Atestado de Saúde Ocupacional (ASO)

**Módulo:** Pessoal+
**Caminho de Acesso:** Pessoal+ > Cadastros > Atestado de Saúde Ocupacional (ASO)
**ID da Tela:** br.com.sankhya.rh.AtestadoSaudeOcupacional

---

### O que é e para que serve

O **Atestado de Saúde Ocupacional (ASO)** é o documento que registra o resultado da avaliação médica do colaborador durante o vínculo com a empresa: na admissão, nos exames periódicos do PCMSO, no retorno ao trabalho, na mudança de função e no desligamento.

Na tela **Atestado de Saúde Ocupacional (ASO)**, você lança o ASO e os exames realizados pelo colaborador. Com essas informações, o sistema gera o evento **S-2220 - Monitoramento da Saúde do Trabalhador**, enviado ao eSocial pela **Central do eSocial**.

### Antes de começar

Confira se:

- seu usuário faz parte do **Departamento Pessoal** ou é usuário consultor. Os demais usuários não têm acesso à tela;
- o colaborador está cadastrado e o evento de admissão (**S-2200** ou **S-2300**) já foi enviado ao eSocial;
- você tem em mãos o ASO emitido pelo médico, com o tipo, a data, o resultado, os dados do médico e a relação de exames realizados;
- o médico responsável pelo ASO está cadastrado na tela [Profissionais Responsáveis pelo Ambiente](https://ajuda.sankhya.com.br/hc/pt-br/articles/14716151130647), com o CRM. Esse cadastro é opcional, mas permite buscar os dados do médico sem digitá-los.

### Jornada de Uso

#### Localizar o colaborador

1. Acesse a tela **Atestado de Saúde Ocupacional (ASO)** (Pessoal+ > Cadastros).
2. No painel de filtros, informe a **Empresa**.
3. No campo **Tipo de Filtro**, escolha como deseja pesquisar: **Empresa**, **Departamento**, **Funcionário** ou **Sindicato**. Conforme a opção, informe o departamento, o colaborador ou o sindicato.
4. Se quiser, refine a pesquisa pelos campos:

   | Campo | O que informar |
   | --- | --- |
   | **Data de Admissão (De / Até)** | Período de admissão dos colaboradores. |
   | **Possui ASO Cadastrado** | **Todos**, **Sim** ou **Não**. |
   | **Possui ASO Enviado ao eSocial** | **Todos**, **Sim** ou **Não**. |
   | **Situação do Funcionário** | **Todas**, **Demitido**, **Atividade Normal**, **Outros**, **Transferido**, **Aposentadoria por Invalidez** ou **Afastados**. |
5. Clique em **Pesquisar**.

Cada colaborador é apresentado em um card com a **Situação Atual**, a indicação **Possui ASO Cadastrado** ou **Não Possui ASO Cadastrado** e o **Nro. do Recibo** do último ASO enviado ao eSocial.

![Card do colaborador com a indicação Possui ASO Cadastrado](https://ajuda.sankhya.com.br/hc/article_attachments/44648060028823)

Clique no card do colaborador:

- se ele **não tem ASO cadastrado**, a tela de inclusão é aberta diretamente;
- se ele **já tem ASO cadastrado**, é apresentada a **Relação de ASO's** do colaborador. Para lançar um novo, clique em **Incluir novo ASO** (botão **+**), no canto inferior direito.

#### Preencher os dados do ASO

Na seção **ASO**, preencha os campos:

| Campo | O que informar |
| --- | --- |
| **Tipo de ASO** | Motivo do exame. Veja as opções na tabela abaixo. Obrigatório. |
| **Data de Realização** | Data de emissão do ASO. Obrigatório. |
| **Resultado do ASO** | **Apto** ou **Inapto**. Obrigatório. |
| **Vencimento** | Data de vencimento do ASO. |
| **Nome do médico responsável ASO** | Nome do médico que emitiu o ASO. Obrigatório. Para buscar no cadastro de profissionais responsáveis, clique na lupa ao lado do campo. |
| **CRM** e **UF** | Número e estado do CRM do médico que emitiu o ASO. Obrigatórios. |
| **CPF Médico Resp. ASO**, **NIS Médico Resp. ASO** e **Telefone Médico Resp. ASO** | Demais dados do médico que emitiu o ASO. |

![Seção ASO da tela de inclusão](https://ajuda.sankhya.com.br/hc/article_attachments/44648060033303)

Opções do campo **Tipo de ASO**:

| Tipo | Quando usar |
| --- | --- |
| **Admissional** | Exame realizado antes do início das atividades. |
| **Periódico (PCMSO)** | Exame previsto no PCMSO, conforme a periodicidade definida para o colaborador. |
| **Retorno ao trabalho** | Exame realizado no retorno de afastamento. |
| **Mudança de função** | Exame realizado antes da mudança para uma função com riscos diferentes. |
| **Monitoração Pontual** | Exame realizado fora dos demais casos, por indicação médica. |
| **Demissional** | Exame realizado no desligamento. |

Se o médico responsável pelo PCMSO for diferente do médico que emitiu o ASO, ative a marcação **Incluir Médico Responsável pelo PCMSO** e preencha **Nome do médico Responsável pelo PCMSO**, **CRM(PCMSO)** e **UF(PCMSO)**, que passam a ser obrigatórios. Os campos **CPF Médico Resp. PCMSO** e **Telefone Médico Resp. PCMSO** são opcionais.

#### Incluir os exames realizados

Todo ASO precisa ter pelo menos um exame. Sem exame, o sistema não salva o ASO.

1. Na seção **Exames**, clique em **Incluir Exame**.
2. Preencha os campos:

   | Campo | O que informar |
   | --- | --- |
   | **Data da Realização Exame** | Data em que o exame foi realizado. Obrigatório. |
   | **Nome do Exame/Procedimento** | Procedimento realizado, conforme a **Tabela 27 - Procedimentos Diagnósticos** do eSocial. Obrigatório. Digite parte do nome para pesquisar. |
   | **Resultado do Exame** | **1-Normal**, **2-Alterado**, **3-Estável** ou **4-Agravamento**. |
   | **Ordem do Exame** | **1-Inicial** ou **2-Sequencial**. Apresentado e obrigatório somente para o procedimento de código **0281**. |
   | **Observação Sobre o Procedimento Diagnóstico Realizado** | Descrição do procedimento. Apresentado e obrigatório somente para procedimentos genéricos da Tabela 27, como os códigos **0583**, **0998**, **0999**, **1128**, **1230**, **1992** a **1999** e **9999**. |
   | **Dias Vencimento Exame** | Quantidade de dias de validade do exame. O sistema calcula o **Vencimento Exame** a partir da data de realização. |
   | **Vencimento Exame** | Data de vencimento do exame. |
   | **Prefixo Cód. Exame** | Prefixo do código do exame, se houver. |

   ![Inclusão de exame no ASO](https://ajuda.sankhya.com.br/hc/article_attachments/44648060033431)
3. Clique em **Salvar Exame** (ícone de confirmação). Para desistir, clique em **Cancelar**.
4. Repita os passos para cada exame realizado.

Os exames incluídos são listados com a data, o nome, o resultado, o vencimento e a ordem. Use os botões **Editar Exame** e **Excluir Exame** para ajustar a lista.

![Lista de exames do ASO com os botões Editar Exame e Excluir Exame](https://ajuda.sankhya.com.br/hc/article_attachments/44648046368919)

Abaixo da lista, informe, se quiser, os dados da clínica: **Código Unidade Atendimento (CNES)**, **Forma de Contado Unid. Atend.** e **E-mail Unid. Atend.**

#### Salvar o ASO

Clique em **Salvar**, no canto superior direito. O ASO passa a ser apresentado na **Relação de ASO's** do colaborador, com a data, o tipo, o resultado, o vencimento e o número do recibo do eSocial.

Na **Relação de ASO's**, cada ASO tem os botões:

- **Visualizar Exame**: mostra os exames do ASO;
- **Editar ASO**: abre o ASO para alteração;
- **Excluir ASO**: exclui o ASO e os exames dele.

#### Enviar o evento S-2220 ao eSocial

1. Acesse a [Central do eSocial](https://ajuda.sankhya.com.br/hc/pt-br/articles/7064222145175) (Pessoal+ > Rotinas Folha).
2. Localize o evento **S-2220 - Monitoramento da Saúde do Trabalhador** do colaborador e faça o envio.

Após o processamento, o número do recibo é apresentado no card do colaborador e na **Relação de ASO's**.

#### Lançar o ASO a partir da requisição de admissão

Ao concluir uma requisição de admissão, o sistema apresenta uma janela com atalhos para outras telas. Clique em **ASO** para abrir a tela **Atestado de Saúde Ocupacional (ASO)** já filtrada pelo colaborador admitido e siga as etapas **Preencher os dados do ASO**, **Incluir os exames realizados** e **Salvar o ASO**.

![Atalho ASO na conclusão da requisição de admissão](https://ajuda.sankhya.com.br/hc/article_attachments/44648060034327)

### Pontos de Atenção

- O ASO só é salvo com pelo menos um exame. Lance todos os exames que constam no ASO emitido pelo médico.
- O campo **Resultado do ASO** apresenta as opções **Sem resultado** e **Apto com restrições**, mas o sistema aceita somente **Apto** ou **Inapto**.
- O **Resultado do Exame** não é obrigatório. Se o resultado for diferente de **1-Normal**, informe somente com autorização do colaborador, em razão do sigilo médico.
- Ao editar um ASO já salvo, a inclusão, a alteração e a exclusão de exames são gravadas na hora, sem precisar clicar em **Salvar**.
- O procedimento de código **1106** está desatualizado no eSocial e não é aceito. Use o código vigente da Tabela 27.
- Alguns campos opcionais podem estar ocultos. Para exibi-los, clique em **Configurar campos a serem exibidos** (ícone de engrenagem), ao lado do botão **Salvar**, e marque os campos desejados: **Vencimento ASO**, **CPF Médico Resp. ASO**, **NIS Médico Resp. ASO**, **Telefone Médico Resp. ASO**, **CPF Médico Resp. PCMSO**, **Telefone Médico Resp. PCMSO**, **Dias Vencimento Exame**, **Vencimento Exame**, **Prefixo Cód. Exame**, **Código Unidade Atendimento (CNES)**, **E-mail Unid. Atend.** e **Forma de Contado Unid. Atend.**
- O exame toxicológico do motorista profissional não é lançado nesta tela. Veja [Exames Toxicológicos](https://ajuda.sankhya.com.br/hc/pt-br/articles/25025633093783).

### Perguntas frequentes

**Ao salvar o ASO, aparece a mensagem "Para salvar o ASO, um Exame deverá ser cadastrado". O que fazer?**

Inclua pelo menos um exame na seção **Exames**, clique em **Salvar Exame** e depois em **Salvar**.

**Ao salvar o ASO, aparece a mensagem "Resultado ASO inválido". O que fazer?**

No campo **Resultado do ASO**, selecione **Apto** ou **Inapto**. As demais opções não são aceitas.

**O médico não aparece na pesquisa do campo Nome do médico responsável ASO. O que verificar?**

A pesquisa apresenta os profissionais cadastrados na tela **Profissionais Responsáveis pelo Ambiente** com o órgão de classe CRM. Cadastre o médico nessa tela ou digite os dados dele diretamente nos campos do ASO.

**O campo Ordem do Exame não aparece. Por quê?**

O campo é apresentado somente quando o **Nome do Exame/Procedimento** é o de código **0281**.

**Como saber se o ASO já foi enviado ao eSocial?**

Confira o **Nro. do Recibo** no card do colaborador ou na **Relação de ASO's**. Para listar os colaboradores com ou sem ASO enviado, use o filtro **Possui ASO Enviado ao eSocial**.
