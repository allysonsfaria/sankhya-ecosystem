---
id: "45308554777111"
titulo: "Ajuste de Plano de Contas (CPC 51)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51"
trilha: "Manual do Produto > Fiscal e Contábil > Contábil > Contabilização"
atualizado_em: "2026-11-27T13:44:50Z"
---

# Ajuste de Plano de Contas (CPC 51)

**Módulo:** Contabilidade
**Caminho de acesso:** Menu Principal › Contabilidade › Cadastros › Ajuste de Plano de Contas
**Versão mínima:** Módulo Contábil 5.29.3

**Neste artigo**

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#oque)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#antes)
- [Como funciona a virada na data de corte](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#virada)
- [Como usar a tela](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#usar)
- [Lista de ajustes](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#lista)
- [Etapa 1 — Seleção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#selecao)
- [Etapa 2 — Desmembramento](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#desmembramento)
- [Etapa 3 — Prévia e varredura](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#previa-varredura)
- [Etapa 4 — Efetivação](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#efetivacao)
- [Etapa 5 — Trilha](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#trilha)
- [Quando a virada fica travada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#travada)
- [Reverter um ajuste](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#reverter)
- [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#faq)
- [O CPC 51 e o desmembramento de contas](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#conceito)

## O que é e para que serve

A tela **Ajuste de Plano de Contas** permite adequar o plano de contas da empresa ao CPC 51 de forma controlada: uma conta contábil existente (a **conta-mãe**) é desmembrada em duas ou mais novas contas (as **contas-filhas**) a partir de uma **data de corte**. Na data de corte, a conta-mãe deixa de receber lançamentos, as contas-filhas passam a valer e o saldo da conta-mãe é transposto automaticamente para as contas-filhas, sem que você precise fazer lançamentos manuais.

Todo o histórico anterior ao corte é preservado: a conta-mãe nunca é excluída, apenas inativada a partir da data de corte, e continua aparecendo nos relatórios dos períodos anteriores.

O processo é conduzido em cinco etapas, sempre na mesma ordem:

| Etapa | O que você faz |
| --- | --- |
| 1. Seleção | Escolhe a empresa, as contas-mãe e a data de corte. |
| 2. Desmembramento | Define as contas-filhas e, se necessário, a distribuição do saldo. |
| 3. Prévia e varredura | Simula o resultado e confere onde as contas-mãe são usadas no sistema. |
| 4. Efetivação | Revalida o saldo e efetiva o ajuste. |
| 5. Trilha | Consulta o registro completo do que foi feito (disponível após a efetivação). |

| **🚨 Risco operacional**  Este processo altera o plano de contas e gera lançamentos contábeis. Leia este artigo por completo antes do primeiro uso e faça a primeira execução com acompanhamento da controladoria. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## Antes de começar

Confira os pré-requisitos abaixo antes de criar um ajuste.

| Pré-requisito | O que verificar |
| --- | --- |
| Plano de contas | A conta-mãe deve ser uma conta **analítica** e estar ativa. |
| Período contábil | O mês da data de corte deve estar aberto para lançamentos. |
| Referência da empresa | A referência contábil da empresa deve ser anterior ou igual à data de corte no momento da virada. |
| Lançamentos | Os lançamentos da conta-mãe até a data de corte devem estar liberados. |
| Cópia de segurança | Antes de efetivar, é necessário realizar a cópia de segurança do banco de dados e declarar que ela foi feita (veja [Etapa 4 — Efetivação](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#efetivacao)). |
| Permissão | Usuário com acesso à tela e permissão para alterar o plano de contas. |

![Busca do sistema com o termo Ajuste de Plano de Contas e o resultado Contabilidade » Cadastros](https://ajuda.sankhya.com.br/hc/article_attachments/45308652437015)

Caminho de acesso à tela. Captura: 11/2026

| **⚠️ Atenção**  **Um ajuste em andamento por empresa e data de corte.** Não é possível manter dois ajustes abertos para a mesma empresa e a mesma data de corte. Conclua ou exclua o rascunho existente antes de iniciar outro. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## Como funciona a virada na data de corte

Depois que o ajuste é efetivado, o sistema executa automaticamente a **virada** quando a data de corte é alcançada. A rotina automática verifica os ajustes uma vez por dia. Na virada, o sistema:

- inativa a conta-mãe a partir do dia anterior à data de corte (a conta continua existindo, com todo o histórico);
- ativa as contas-filhas na data de corte;
- cria um lote contábil de transposição no mês da data de corte, transferindo o saldo da conta-mãe para as contas-filhas.

A transposição segue a natureza da conta-mãe:

| Natureza da conta-mãe | Lançamento gerado na transposição |
| --- | --- |
| Devedora | Débito na conta-filha e crédito na conta-mãe. |
| Credora | Crédito na conta-filha e débito na conta-mãe. |

Quando há saldo distribuído por Centro de Resultado ou por projeto, o saldo é rateado proporcionalmente, mantendo essas dimensões em cada conta-filha. Quando a conta-mãe é uma conta de resultado, a transposição afeta a DRE do mês do corte.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## Como usar a tela

### Lista de ajustes

Ao abrir a tela, são exibidos todos os ajustes da empresa, com a situação de cada um, a data da última atualização, a data de corte e o status da virada.

![Tela Ajuste de Plano de Contas com a lista de ajustes e as colunas Situação, Atualizado em, Data de Corte e Status da…](https://ajuda.sankhya.com.br/hc/article_attachments/45308669182615)

Lista de ajustes. Captura: 11/2026

**Situação do ajuste**

| Situação | Significado |
| --- | --- |
| Rascunho | Ajuste iniciado, ainda sem contas-filhas completas. Pode ser editado ou excluído. |
| Em ajuste | Ajuste em construção, com alguma etapa já preenchida. |
| Pronto pra finalizar | Todas as etapas foram concluídas; falta apenas efetivar. |
| Concluído | Ajuste efetivado. A virada ocorre na data de corte. |

**Status da virada** (apenas para ajustes concluídos)

| Status | Significado |
| --- | --- |
| Agendada | A data de corte ainda não chegou. |
| Concluída | A virada foi executada: conta-mãe inativada, contas-filhas ativas e saldo transposto. |
| Travada | A virada encontrou uma condição que impede a execução. A conta-mãe continua ativa. Veja o motivo na Trilha, em [Quando a virada fica travada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#travada). |

![Lista de ajustes com ajustes Concluídos e Pronto pra finalizar, e o Status da virada Travada ou Concluída](https://ajuda.sankhya.com.br/hc/article_attachments/45308669311127)

Situações e status da virada. Captura: 11/2026

Use o filtro **Situação** para localizar ajustes por situação.

![Filtro Situação aberto sobre a lista de ajustes, com o campo Situação e os botões Limpar e Aplicar](https://ajuda.sankhya.com.br/hc/article_attachments/45308669433623)

Filtro de situação. Captura: 11/2026

![Opções do filtro Situação: Rascunho, Em ajuste e Pronto pra finalizar](https://ajuda.sankhya.com.br/hc/article_attachments/45308652961943)

Opções do filtro de situação. Captura: 11/2026

| Campo / Ação | Descrição |
| --- | --- |
| + (Novo) | Inicia um novo ajuste. |
| Excluir | Exclui o rascunho selecionado, com confirmação. Ajustes concluídos não podem ser excluídos. |
| Atualizar | Recarrega a lista. |
| Configuração da grade | Permite escolher quais colunas exibir e em que ordem. |
| Filtros | Filtra a lista por situação e outros campos. |

### Etapa 1 — Seleção

Clique em **+ Novo** para iniciar um ajuste. Na etapa **Seleção** você define o escopo do ajuste.

![Etapa Seleção de um novo ajuste, com os campos Empresa e Buscar conta contábil e as referências da data de corte](https://ajuda.sankhya.com.br/hc/article_attachments/45308653034391)

Seleção de um novo ajuste. Captura: 11/2026

**Passo a passo**

1. Selecione a **Empresa**. A busca de contas só fica disponível depois que você escolhe a empresa.
2. Clique no campo **Buscar conta contábil** para abrir a pesquisa de contas.

![Janela de pesquisa de contas com o campo Buscar e o botão Pesquisar](https://ajuda.sankhya.com.br/hc/article_attachments/45308653094167)

Pesquisa de conta. Captura: 11/2026

A lista mostra as contas elegíveis com seus atributos (tipo analítica, aceita lançamento manual, exige Projeto ou Centro de Resultado, bem original, entre outros), para ajudar na escolha.

![Lista de contas contábeis com os atributos Conta contábil, Aceita lançamento manual, Analítica, Projeto obrigatório,…](https://ajuda.sankhya.com.br/hc/article_attachments/45308669817879)

Lista de contas com atributos. Captura: 11/2026

Digite parte do código ou da descrição para localizar a conta.

![Pesquisa de conta com o termo CAIXA GERAL e um registro encontrado](https://ajuda.sankhya.com.br/hc/article_attachments/45308669943959)

Busca de conta. Captura: 11/2026

Ao selecionar, a conta aparece na lista do ajuste com o **Saldo**, a **Natureza** e a ação para removê-la.

![Etapa Seleção com a conta 1.01.01.01.0001 CAIXA GERAL na lista do ajuste, com as colunas Saldo, Natureza e Ação](https://ajuda.sankhya.com.br/hc/article_attachments/45308670091543)

Conta selecionada. Captura: 11/2026

3. Informe a **Data de corte**. O sistema calcula e exibe as referências de inativação da conta-mãe (dia anterior ao corte) e de ativação das contas-filhas (data de corte). O título do ajuste é gerado sozinho a partir da data de corte, por exemplo, "Ajuste CPC51 - Corte em 01/12/2026".

![Etapa Seleção com a data de corte 01/12/2026, as referências de inativação e ativação e os avisos de conta-mãe…](https://ajuda.sankhya.com.br/hc/article_attachments/45308670174231)

Data de corte e avisos. Captura: 11/2026

4. Clique em **Continuar**. O primeiro clique salva as informações; o seguinte avança para a próxima etapa.

| **⚠️ Atenção**  **A data de corte deve ser o primeiro dia de um mês.** O saldo transposto é o saldo da conta-mãe no fechamento do mês anterior ao corte. |
| --- |

| **⚠️ Atenção**  **Cópia de segurança.** O sistema exibe um aviso lembrando que o ajuste altera o plano de contas e que é necessário ter a cópia de segurança do banco de dados antes de efetivar. A cópia é de responsabilidade do cliente: o sistema não a gera nem verifica. |
| --- |

| **⚠️ Atenção**  **Corte fora da virada do ano.** Quando a data de corte não coincide com a virada do exercício, o sistema exibe um aviso. Nesse caso, confirme com a controladoria o impacto nos relatórios e demonstrativos do exercício corrente antes de prosseguir. |
| --- |

| **⚠️ Atenção**  **Saldo exibido.** O saldo considera apenas lançamentos liberados. Se houver lançamentos não liberados em lote até a data do saldo, o número pode divergir do Balancete. Libere esses lançamentos antes de efetivar. |
| --- |

### Etapa 2 — Desmembramento

Nesta etapa você desenha como cada conta-mãe será dividida em contas-filhas.

![Etapa Desmembramento com a conta-mãe 1.01.01.01.0001 CAIXA GERAL, o indicador Soma confere e o botão Adicionar filha](https://ajuda.sankhya.com.br/hc/article_attachments/45308670263063)

Tela de desmembramento. Captura: 11/2026

No cabeçalho de cada conta-mãe são exibidos o grupo, o tipo, se exige Centro de Resultado, a natureza, o saldo e o indicador de conferência (**Soma confere** ou **Soma diverge**), com os valores das filhas, da mãe e a diferença.

**Passo a passo**

1. Clique em **Adicionar filha**. O sistema sugere o código da nova conta (próxima numeração livre).

![Conta-mãe com uma nova conta-filha de código sugerido e os campos Descrição, categoria e Saldo orientativo vazios](https://ajuda.sankhya.com.br/hc/article_attachments/45308653815959)

Adicionar conta-filha. Captura: 11/2026

2. Informe a **Descrição** da conta-filha (obrigatória).
3. Escolha a **Categoria CPC 51** (obrigatória): Operacional, Investimento ou Financiamento.

![Lista de categorias da conta-filha com as opções Operacional, Investimento e Financiamento](https://ajuda.sankhya.com.br/hc/article_attachments/45308670492695)

Categorias do CPC 51. Captura: 11/2026

4. Se desejar, informe o **Saldo orientativo**, o valor que você espera destinar a essa conta-filha.

![Conta-filha com a descrição CAIXA GERAL - FILIAL SUL e a categoria Operacional preenchidas](https://ajuda.sankhya.com.br/hc/article_attachments/45308654014103)

Conta-filha preenchida. Captura: 11/2026

5. Repita para cada conta-filha. Para remover uma conta-filha, use **Remover**.
6. Clique em **Continuar**.

| Campo / Ação | Descrição |
| --- | --- |
| Descrição | Nome da conta-filha. Obrigatório. |
| Categoria CPC 51 | Classificação da conta-filha nos fluxos do CPC 51. Obrigatória. |
| Saldo orientativo | Valor esperado para a conta-filha. Serve de conferência; não gera lançamento. |
| Adicionar filha / Remover | Inclui ou retira contas-filhas da conta-mãe. |
| Natureza e Centro de Resultado | Permite direcionar os vínculos de Natureza por Centro de Resultado para as contas-filhas, quando a conta-mãe os possui. |

| **⚠️ Atenção**  **Cada conta-mãe precisa de ao menos uma conta-filha, e todas as contas-filhas precisam de descrição e categoria.** Enquanto houver pendência, o sistema exibe um aviso em amarelo e não permite avançar. |
| --- |

| **⚠️ Atenção**  **A soma das contas-filhas deve fechar com o saldo da conta-mãe.** Se os saldos orientativos informados não fecharem com o saldo da conta-mãe, o indicador mostra "Soma diverge" e a diferença. Ajuste os valores antes de efetivar. Se a soma divergir na data da virada, a virada é travada (veja [Quando a virada fica travada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#travada)). |
| --- |

| **⚠️ Atenção**  **Vínculos de Natureza por Centro de Resultado.** Se a conta-mãe possui esses vínculos, defina para qual conta-filha cada vínculo será direcionado. Vínculos não direcionados não migram automaticamente. |
| --- |

### Etapa 3 — Prévia e varredura

A etapa possui duas abas: **Prévia** e **Varredura**. À esquerda, a lista de contas-mãe permite conferir uma a uma.

#### Prévia

Mostra a simulação da contabilização por conta-mãe, com saldo antes e depois, natureza e situação de cada conta (por exemplo, "Inativada em 30/11/2026" para a mãe e "Ativada em 01/12/2026" para a filha). O rodapé mostra o total antes e depois e se o resultado confere.

![Aba Prévia com a simulação da contabilização da conta-mãe CAIXA GERAL e da conta-filha, com saldo antes, saldo depois e…](https://ajuda.sankhya.com.br/hc/article_attachments/45308670686487)

Prévia da contabilização. Captura: 11/2026

Use **Atualizar prévia** para recalcular após qualquer alteração.

| **ℹ️ Nota**  **A prévia é uma simulação.** Nada é gravado e o saldo real das contas não é alterado nesta etapa. |
| --- |

#### Varredura de impacto

A varredura verifica em quais processos do sistema a conta-mãe é utilizada e que, portanto, podem ser afetados pela mudança.

![Aba Varredura com a tabela de processos verificados e as colunas Pode ser alterado, Situação e Usos](https://ajuda.sankhya.com.br/hc/article_attachments/45308670787991)

Varredura de impacto. Captura: 11/2026

Processos verificados: Regras de Contabilização, Financeiro, Demonstrativos, Orçamento, Folha de Pagamento, Imobilizado, Encerramento de Resultado, Estorno e IFRS. Para cada um, a tabela mostra:

| Coluna | Descrição |
| --- | --- |
| Processo | Área do sistema verificada. |
| Pode ser alterado | **Sim**: o ajuste do cadastro pode ser feito por você. **Não**: o sistema não permite a mudança, exigindo decisão. **Depende do uso**: depende de como o processo usa a conta. |
| Situação | **Limpo**: sem uso da conta. **Aparece**: a conta é usada neste processo. **Ignorado**: o ponto foi ignorado com justificativa. |
| Usos | Quantidade de registros que usam a conta. |

**Ações disponíveis**

| Ação | O que faz |
| --- | --- |
| Ver registros | Lista os registros que usam a conta e onde estão. |
| Abrir tela e ajustar | Abre a tela do processo para que você ajuste o cadastro. |
| Criar nova operação / Confirmar nova operação | Para casos em que o processo exige uma nova operação para as contas-filhas. |
| Marcar como ajustado | Indica que você já ajustou o uso da conta no processo. |
| Ignorar | Mantém o ponto como está, mediante motivo obrigatório. |
| Desfazer ignorar | Reabre um ponto que havia sido ignorado. |
| Nova varredura | Executa a verificação novamente. |

Selecione a linha do processo e clique em **Ver registros** para conferir onde a conta é usada.

![Janela Registros que usam a conta, com o código do registro e a coluna Onde está](https://ajuda.sankhya.com.br/hc/article_attachments/45308654315543)

Registros que usam a conta. Captura: 11/2026

Quando o ponto não puder ou não precisar ser ajustado, clique em **Ignorar** e informe o **motivo**. O motivo é obrigatório e fica registrado na Trilha, com o usuário e a data.

![Janela Ignorar ponto com o campo Motivo (obrigatório) e os botões Confirmar ignorar e Cancelar](https://ajuda.sankhya.com.br/hc/article_attachments/45308670991639)

Ignorar ponto. Captura: 11/2026

Depois de ignorar e executar **Nova varredura**, a situação do ponto passa a **Ignorado**.

![Aba Varredura com o processo Demonstrativos na situação Ignorado](https://ajuda.sankhya.com.br/hc/article_attachments/45308654524567)

Ponto ignorado. Captura: 11/2026

| **⚠️ Atenção**  **Pontos impeditivos precisam ser tratados.** Processos marcados como "Não" em **Pode ser alterado** e com situação **Aparece** são impeditivos: o sistema exibe "N ponto(s) impeditivo(s). Ignore cada um com motivo para avançar" e só libera a próxima etapa quando todos forem ajustados ou ignorados com motivo. |
| --- |

| **⚠️ Atenção**  **Ignorar é uma decisão registrada.** Ignore apenas quando tiver certeza de que o uso da conta nesse processo não será prejudicado. O motivo informado aparece na Trilha e pode ser consultado por auditoria. |
| --- |

| **⚠️ Atenção**  **Uma nova varredura gera uma nova execução.** O ponto que você ignorou ou confirmou como nova operação volta na mesma situação, com o mesmo motivo, se ainda aparecer. Se o uso sumiu, ele volta como Limpo. Para reavaliar um desses pontos, desfaça o ignorar antes de reexecutar. |
| --- |

| **⚠️ Atenção**  **Customizações e integrações externas.** Personalizações e integrações do cliente ficam fora do controle do módulo e não são verificadas automaticamente. Confira manualmente se existem relatórios, integrações ou rotinas próprias que utilizam a conta-mãe. |
| --- |

Se tentar avançar com pendências, o sistema exibe o aviso "Conclua o passo atual para avançar para o próximo".

![Aba Varredura com a mensagem Conclua o passo atual para avançar para o próximo no canto inferior da tela](https://ajuda.sankhya.com.br/hc/article_attachments/45308671178903)

Aviso de conclusão do passo atual. Captura: 11/2026

### Etapa 4 — Efetivação

Na **Efetivação** você confere o resumo final e efetiva o ajuste.

![Etapa Efetivação com a revalidação do saldo, a conta-filha e sua categoria, o quadro O que vai acontecer e o botão…](https://ajuda.sankhya.com.br/hc/article_attachments/45308654713367)

Efetivação. Captura: 11/2026

**Revalidação do saldo**

O saldo das contas pode mudar enquanto o ajuste é desenhado (novos lançamentos, estornos, liberações). Por isso, esta etapa mostra o **saldo antes do desmembramento**, o **saldo na efetivação** e a **diferença** para cada conta-mãe, com o indicador **Sem mudança** quando nada foi alterado. Clique em **Revalidar saldo** para recalcular com os valores mais recentes.

O botão **Composição** detalha o saldo por dimensão (Centro de Resultado, projeto etc.).

![Janela Composição do saldo por dimensão, com a mensagem Sem lançamentos nesta dimensão](https://ajuda.sankhya.com.br/hc/article_attachments/45308654800407)

Composição do saldo. Captura: 11/2026

**O que vai acontecer**

O quadro resume o efeito da efetivação: quantidade de contas-mãe que serão inativadas (e em que data), contas-filhas que serão ativadas (e em que data), vínculos de Natureza por Centro de Resultado direcionados e o saldo estimado a transpor para as filhas na data de corte.

**Efetivar lote**

Ao clicar em **Efetivar lote**, o sistema:

1. Revalida o saldo de todas as contas-mãe;
2. Solicita a **declaração de cópia de segurança** e o **motivo da efetivação**;
3. Cria as contas-filhas no plano de contas, com a vigência da data de corte;
4. Programa a inativação da conta-mãe e a transposição do saldo para a data de corte;
5. Muda a situação do ajuste para **Concluído**.

| **⚠️ Atenção**  **Declaração de cópia de segurança.** Marque a declaração apenas depois de ter realizado a cópia de segurança do banco de dados. Essa declaração fica registrada na Trilha com o usuário e a data. |
| --- |

| **⚠️ Atenção**  **Revalide o saldo imediatamente antes de efetivar.** Se o saldo de alguma conta-mãe mudou desde o desenho do ajuste, o sistema alerta e pode exigir nova conferência da distribuição. |
| --- |

| **⚠️ Atenção**  **Após a efetivação, as contas-filhas passam a existir no plano de contas.** A efetivação não pode ser desfeita pela exclusão do ajuste. Concluído o ajuste, o tratamento de qualquer correção segue o que está em [Quando a virada fica travada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#travada) (Reajustar distribuição) ou em [Reverter um ajuste](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#reverter). |
| --- |

| **⚠️ Atenção**  **Efetive com antecedência da data de corte.** A virada é executada pela rotina automática diária a partir da data de corte; como uma trava só é reprocessada na execução seguinte (no dia seguinte), efetivar com folga permite corrigir eventuais travas antes do fechamento do período. |
| --- |

### Etapa 5 — Trilha

A **Trilha** reúne, em uma única tela, o registro completo do ajuste para consulta e auditoria. Fica disponível depois que o ajuste é concluído; antes disso, o sistema exibe "Conclua o passo atual para avançar para o próximo".

![Etapa Trilha de um ajuste concluído, com os dados do ajuste, a declaração de cópia de segurança, as execuções da…](https://ajuda.sankhya.com.br/hc/article_attachments/45308671426455)

Trilha de um ajuste concluído. Captura: 11/2026

| Bloco | O que mostra |
| --- | --- |
| Dados do ajuste | Número, descrição, empresa, data de corte, situação, quem criou e quando, quando foi efetivado e o motivo da efetivação. |
| Declaração de cópia de segurança | Registro de que o usuário declarou ter feito a cópia antes de efetivar. |
| Execuções da varredura | Todas as varreduras realizadas, por conta-mãe, com status, início e fim. |
| Pontos ignorados | Cada ponto ignorado, com o motivo, o usuário e a data. |
| Histórico de reversões | Reversões do ajuste, se houver. |
| Vínculos de Natureza por Centro de Resultado alterados | Vínculos direcionados para contas-filhas neste ajuste. Use **Exportar lista** para extrair. |

Use **Exportar trilha** para extrair o registro completo do ajuste.

### Quando a virada fica travada

Se, na data de corte, alguma condição impedir a virada, o ajuste fica com status **Travada** e a **conta-mãe continua ativa**. A Trilha exibe um banner vermelho com a data da trava e o motivo detalhado.

![Trilha de um ajuste com a virada travada, com o banner vermelho que informa a data da trava e o motivo, e os botões…](https://ajuda.sankhya.com.br/hc/article_attachments/45308671516439)

Trilha com virada travada. Captura: 11/2026

**Causas de trava e como resolver**

| Causa | O que fazer |
| --- | --- |
| Saldo da conta-mãe diferente da distribuição do ajuste | Use **Reajustar distribuição** para redistribuir o saldo entre as contas-filhas. |
| Lançamento não liberado na conta-mãe até a data de corte | Libere os lançamentos pendentes. |
| Referência contábil da empresa posterior à data de corte | Ajuste a referência da empresa ou escolha uma data de corte compatível. |
| Período contábil do mês de corte fechado | Reabra o período. |
| Lote ou plano de contas indisponível | Verifique a disponibilidade do lote e do plano de contas da empresa. |

#### Reajustar distribuição

Disponível na Trilha de ajustes com virada travada por diferença de saldo. Mostra o saldo da conta-mãe no corte, os valores de cada conta-filha e a soma das contas-filhas. Informe os novos valores de modo que a soma feche com o saldo, registre o **motivo do reajuste** e clique em **Reajustar**.

![Janela Reajustar distribuição com o saldo da conta-mãe no corte, os valores de cada conta-filha, a soma das…](https://ajuda.sankhya.com.br/hc/article_attachments/45308655048471)

Reajustar distribuição. Captura: 11/2026

| **ℹ️ Nota**  **Reajustar não altera as contas nem os vínculos.** Apenas os valores da distribuição são alterados. Após o reajuste, a rotina automática conclui a virada sozinha na próxima execução diária. |
| --- |

| **ℹ️ Nota**  **A reexecução da virada não duplica lançamentos.** Se a rotina for executada novamente, ela não gera nova transposição para uma conta que já foi transposta. |
| --- |

### Reverter um ajuste

Enquanto a virada ainda não foi executada (status **Agendada**), o ajuste concluído pode ser revertido pela opção **Reverter ajuste**, que exige o motivo. A reversão cancela a programação: a conta-mãe permanece ativa e as contas-filhas deixam de ser ativadas. O registro da reversão fica no **Histórico de reversões** da Trilha.

| **🚨 Risco operacional**  **Depois que a virada é concluída, o ajuste não deve ser revertido pela tela.** O saldo já foi transposto e há lançamentos contábeis gerados. Para correções após a virada, consulte a controladoria e utilize lançamentos contábeis de ajuste. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## Pontos de atenção

- Faça a **cópia de segurança do banco de dados** antes de efetivar. A responsabilidade é do cliente.
- Use **datas de corte no primeiro dia do mês**, de preferência na virada do exercício.
- Antes de efetivar, **libere todos os lançamentos** da conta-mãe até a data de corte e confirme que o período do mês de corte está aberto.
- Rode a **varredura** e trate todos os pontos impeditivos. Ignore apenas com motivo claro.
- Confira manualmente **customizações e integrações externas** que usem a conta-mãe; o sistema não as verifica.
- **Revalide o saldo** imediatamente antes de efetivar.
- Defina a **Categoria CPC 51** de todas as contas-filhas; ela é obrigatória.
- Direcione os **vínculos de Natureza por Centro de Resultado** para as contas-filhas; vínculos não direcionados não migram.
- Contas de resultado: a transposição **afeta a DRE** do mês do corte.
- Mantenha **apenas um ajuste em andamento** por empresa e data de corte.
- A conta-mãe **nunca é excluída**: ela é inativada na data de corte e mantém todo o histórico.
- Acompanhe o **status da virada** na lista. Se estiver Travada, abra a Trilha e siga o motivo informado.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## Perguntas frequentes

### A conta-mãe será excluída?

Não. Ela é inativada a partir da data de corte e continua aparecendo nos relatórios dos períodos anteriores.

### Quando o saldo da conta-mãe é transferido para as contas-filhas?

Automaticamente na virada, por meio de um lote contábil de transposição no mês da data de corte. A rotina verifica os ajustes uma vez por dia, portanto a virada acontece na primeira execução a partir da data de corte.

### Posso lançar na conta-mãe depois do corte?

Não. A partir da data de corte a conta-mãe fica inativa. Lançamentos anteriores ao corte continuam consultáveis.

### O que acontece se existirem lançamentos não liberados na conta-mãe?

O saldo exibido considera apenas lançamentos liberados e pode divergir do Balancete. Se restarem lançamentos não liberados até o corte, a virada é travada.

### A virada ficou Travada. O que fazer?

Abra a Trilha do ajuste, leia o motivo no banner vermelho e siga as orientações de [Quando a virada fica travada](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#travada). Enquanto estiver travada, a conta-mãe continua ativa e nada é transposto.

### Posso executar a virada duas vezes?

A reexecução não duplica os lançamentos.

### Como o saldo é distribuído quando há Centro de Resultado ou projeto?

O saldo é rateado proporcionalmente, mantendo essas dimensões em cada conta-filha.

### Posso criar dois ajustes para a mesma empresa e data de corte?

Não. Conclua ou exclua o ajuste existente.

### Posso excluir um ajuste?

Apenas rascunhos. Ajustes concluídos ficam registrados para auditoria.

### O sistema faz a cópia de segurança?

Não. A cópia é de responsabilidade do cliente; o sistema apenas registra a declaração de que ela foi feita.

### Onde consulto quem ignorou um ponto da varredura?

Na Trilha, no bloco **Pontos ignorados**, com o motivo, o usuário e a data.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)

## O CPC 51 e o desmembramento de contas

O CPC 51 trata do alinhamento da contabilidade às exigências de classificação e divulgação das informações da entidade. Na prática, isso exige que determinadas contas sejam detalhadas em contas mais específicas, classificadas por natureza (Operacional, Investimento ou Financiamento), para que os relatórios reflitam essa leitura.

O desmembramento consiste em dividir uma conta existente em novas contas, preservando o histórico anterior e iniciando a nova estrutura em uma data definida. Por isso o processo trabalha com vigência: a conta-mãe vale até o dia anterior ao corte e as contas-filhas valem a partir dele. A transposição do saldo no mês do corte garante que o total contábil seja mantido, apenas redistribuído entre as novas contas.

A conferência do ajuste consiste em comparar, após a virada, o saldo das contas-filhas com o saldo da conta-mãe antes do corte, validando que a soma é igual, e em verificar no Balancete e no Razão que a conta-mãe está zerada no mês do corte e as contas-filhas carregam o saldo transposto.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/45308554777111-Ajuste-de-Plano-de-Contas-CPC-51#sumario)
