---
id: "44309955184663"
titulo: "Limites e perguntas frequentes"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44309955184663-Limites-e-perguntas-frequentes"
trilha: "Manual do Produto > Inteligência e Análise > Deploy Agent"
atualizado_em: "2026-10-27T19:29:30Z"
---

# Limites e perguntas frequentes

[← Voltar para Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/sections/43952492055703)

Este artigo reúne os limites de funcionamento do Deploy Agent e as perguntas mais comuns sobre o processamento. Para conhecer o módulo, confira o artigo [Conheça o Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/43952524117911).

## Limites

| Item | Limite | O que acontece |
| --- | --- | --- |
| Arquivo XML ou outro que não é EFD | 50 MB | Acima disso, o arquivo não é processado, e o log informa que ele é muito grande. |
| Arquivo EFD | 50 MB | Acima disso, o arquivo é dividido automaticamente em partes de até 10.000 registros por tipo de registro. |
| Memória do ambiente | 8 GB a cada 100 mil arquivos, até 100 GB | Abaixo disso, aparece uma barra vermelha. O processamento continua. |
| Ocupação do ambiente | Sem prazo | A ocupação não expira. Depois de 30 dias sem processamento, quem ocupa o ambiente recebe uma notificação. |

---

## Pontos de atenção

### Ordem de processamento

Os cadastros são gerados um arquivo por vez, nesta ordem de tipo de documento:

1. EFD
2. NF-e canceladas
3. NF-e: as de emissão própria antes, por data de emissão
4. e-Social
5. CT-e
6. CF-e
7. MDF-e
8. NFS-e

Depois, notas e movimentos são gerados em paralelo. Por isso, você pode enviar todos os tipos no mesmo lote.

### EFD com erro interrompe a fila

Como a EFD é processada primeiro, se algum arquivo EFD não terminar com sucesso, os demais arquivos não são processados e ficam **Pendente**. O log mostra: "Um ou mais dos arquivos do tipo EFD não foram processados com sucesso, faça os ajustes necessários antes de seguir para os demais."

Corrija ou exclua a EFD com erro e use **Reprocessar**.

### Divisão da EFD

Quando um arquivo EFD passa de 50 MB e é dividido:

- cada parte vira um registro próprio na aba **Arquivos processados** e é processada em sequência;
- os dados de uma parte (produtos, parceiros, impostos) ficam disponíveis para as seguintes;
- se uma parte falhar, reprocesse só ela.

Na divisão, são mantidos os registros de abertura, participantes, produtos, notas (C100 e C170) e inventário (H005, H010 e H020). Os demais registros, como os dos blocos D, E e K, não entram nas partes.

### Impostos e correções

Os impostos são lidos do documento e gravados como vieram, sem recálculo. Se um documento estava incorreto, a correção não é automática: enquanto a nota existir no Sankhya Om, reenviar o arquivo corrigido resulta em **Processado em Duplicidade**. Ajuste a nota diretamente no Sankhya Om.

### Memória do ambiente

Quando a memória está abaixo da recomendada para o volume enviado, a barra vermelha mostra: "Ambiente insuficiente - [memória] RAM para [quantidade] notas (mínimo recomendado: [quantidade] GB)". Ela não interrompe o processamento e pode ser fechada.

### Ambiente em uso por outra pessoa

Fora do ambiente de produção, quem inicia um processamento ocupa o ambiente, e a ocupação continua depois que o processamento termina, até ser liberada. Enquanto isso, as outras pessoas veem "Ambiente em uso por:", seguido do e-mail de quem ocupa, e não conseguem **Iniciar processamento**, **Reprocessar** nem fazer a **Limpeza de Base**. O **Cancelar** não é bloqueado.

| Quem | Como liberar |
| --- | --- |
| Quem ocupa o ambiente | **Liberar ambiente** |
| Outra pessoa | **Liberação forçada**, que pede o **Segredo de liberação** |

Quando você mesmo ocupa o ambiente e inicia uma nova ação, o sistema confirma antes, com a mensagem **Sobrescrever o próprio ambiente**: "Você está sobrescrevendo o ambiente que você mesmo ocupou. Deseja continuar?"

---

## Perguntas frequentes

### Envio e arquivos

**Reenviei um arquivo corrigido com o mesmo nome e nada mudou. Por quê?**

Na busca de novos arquivos, um arquivo cujo nome já está registrado é descartado e não vira um novo registro. Para que o arquivo corrigido seja lido, envie-o com outro nome ou, se o registro existente estiver com status **Erro**, use **Excluir Registro** na aba **Arquivos processados** e faça uma nova busca de arquivos.

**Quais arquivos vão para Outros documentos e quais nem aparecem?**

- **Não aparecem na lista:** arquivos que não são .xml nem .txt, como .zip e .pdf, e arquivos vazios.
- **Entram em Outros documentos, com status Erro:** inutilização, carta de correção, retorno da SEFAZ, arquivo com erro de codificação e conteúdo não reconhecido.
- **EFD Contribuições:** não é importada, mas segue para a auditoria no Sankhya Tax.

Antes de ir para **Outros documentos**, todo XML não reconhecido passa pela conversão de NFS-e por IA, porque pode ser uma NFS-e num formato municipal.

**Enviei a EFD e os XMLs do mesmo período. As notas ficam duplicadas?**

Não. O XML completa a nota que veio pela EFD, com IPI e substituição tributária, e o financeiro não é gerado de novo. Se a quantidade de itens do XML for diferente da nota da EFD, o XML não é aplicado e o log registra a divergência de itens.

**Quanto tempo leva para processar os arquivos?**

Depende do volume, do tipo dos arquivos e da memória do ambiente. A tela do Deploy Agent mostra o tempo restante estimado, ao lado da barra de progresso, e atualiza a estimativa durante o processamento.

### Status e resultados

**O que significa Processado em Duplicidade?**

A nota já existe e nada novo foi gerado. Isso acontece quando a mesma chave aparece em mais de um arquivo no mesmo processamento, ou quando a NF-e, NFC-e, NFCom ou NFS-e já foi importada antes para a mesma empresa. O log mostra "Nota já cadastrada: [nº único] - [nº da nota]".

Não é preciso fazer nada. Esses arquivos aparecem no cartão **Duplicados**, e o **Reprocessar** não os processa de novo.

**O que significa Reprocessamento Automático?**

Indica um arquivo que o próprio Deploy Agent vai processar de novo, no mesmo processamento. Acontece com o código do produto: por padrão, o produto recebe o menor código livre. Com a preferência **Usar CProd (Int) do XML NFe direto como CODPROD** ligada, o produto da nota própria usa o código do XML, se ele for numérico, tiver até 10 dígitos e estiver livre. Quando não é possível usar esse código, o arquivo fica com status **Reprocessamento Automático** e é processado de novo com um código sequencial.

**O que significa Ignorado? Todo evento do e-Social é importado?**

Eventos do e-Social que não estão na preferência **Deploy Agent: Eventos para processamento (eSocial)** ficam com status **Ignorado**.

Alguns eventos, como S-1260, S-2400 e S-5001, não têm importação: eles aparecem como **Processado**, mas o log informa "O evento foi ignorado pois nao existe processador implementado." Os eventos do e-Social seguem uma ordem fixa por tipo de evento, e não pela data.

**Por que um arquivo aparece como Cancelado na aba Arquivos processados?**

No arquivo, **Cancelado** indica uma nota cancelada na SEFAZ. Os eventos de cancelamento são processados antes das notas, e o XML autorizado de uma nota cancelada não é importado: o log mostra "Nota consta como cancelada: [chave]". Um evento de cancelamento sem justificativa, protocolo ou data de registro fica com status **Erro**.

**O status no topo ficou Cancelado, mas ninguém cancelou. O que houve?**

Quando o processamento para e sobra arquivo **Pendente** ou **Processando**, o topo mostra **Cancelado**. As causas mais comuns são:

- uma EFD com erro, que interrompe a fila (confira **Pontos de atenção**);
- a versão do ERPCore abaixo da 5.16.7, que também interrompe a fila;
- uma interrupção no processamento.

Arquivos que ficam presos em **Processando** passam para **Erro**, com a mensagem "Evento travado em execução ao final do deploy (possível falha de conexão com o banco de dados). Reprocesse manualmente." Filtre por **Erro**, leia o log do primeiro arquivo e reprocesse.

**Como sei se um documento fiscal foi processado corretamente?**

Verifique o status na aba **Arquivos processados** e use **Ver Notas** para abrir as notas geradas a partir do arquivo. Para mais detalhes, confira o artigo [Conheça o Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/43952524117911).

### Empresas, notas e cadastros

**Quais empresas são consideradas? E a nota de uma empresa não cadastrada?**

As empresas vêm dos CNPJs do processamento, informados na oportunidade ou no repositório do cliente. Em base cliente sem essa lista, são usados os CNPJs licenciados. Nenhuma empresa é criada a partir das notas.

Um mesmo processamento pode ter várias empresas: cada nota é associada à empresa cadastrada pelo CNPJ do emitente ou do destinatário. A nota de uma empresa não cadastrada fica com status **Erro**, com a mensagem "Não existem arquivos válidos para as empresas cadastradas".

**Como ficam as notas próprias, de terceiros e as transferências entre empresas do grupo?**

- **Nota própria (saída):** o emitente é uma empresa cadastrada.
- **Nota de terceiros (entrada):** só o destinatário é uma empresa cadastrada.
- **Transferência entre empresas do grupo:** quando emitente e destinatário são empresas cadastradas e o CFOP é de operação entre empresas do grupo, a mesma nota gera dois registros: a saída na empresa emitente e a entrada na destinatária. Por isso, o mesmo XML aparece duas vezes na aba **Arquivos processados**. O mesmo vale para NFS-e.

As notas próprias são processadas antes das de terceiros, em ordem de emissão.

**De onde vêm o estoque e os preços na demonstração?**

Em base de prospecção, o estoque é recalculado ao final do processamento a partir das notas: entradas menos saídas. Se o cliente enviou só notas de venda, o estoque fica negativo.

O preço é a média do valor unitário das vendas na data mais recente. Ele é gravado só para produtos que ainda não têm preço.

### Ambiente, limpeza e suporte

**Como limpo os dados para refazer a implantação?**

Use a **Limpeza de Base**, disponível só em ambientes de prospecção. Em produção, a limpeza é bloqueada com a mensagem "Ambiente não liberado para limpeza de dados". O passo a passo está no artigo [Enviar e reprocessar documentos fiscais](https://ajuda.sankhya.com.br/hc/pt-br/articles/44309970843159), em **Limpar a base de prospecção**.

A limpeza é permanente e apaga os dados gerados na implantação, não só configurações: notas, financeiro, impostos, livro fiscal, dados de WMS, produtos, parceiros cadastrados a partir de 01/07/2025, empresas (exceto a empresa 1), vendedores, dados de folha e os registros do Deploy Agent. Os tipos de operação são inativados. Com o escopo **Sankhya e BUs**, os dados do Sankhya Tax também são apagados.

**Posso cancelar um processamento em andamento?**

Sim, enquanto o status for **Processando**. O passo a passo está no artigo [Enviar e reprocessar documentos fiscais](https://ajuda.sankhya.com.br/hc/pt-br/articles/44309970843159), em **Cancelar o processamento**. Os cadastros já realizados até o cancelamento permanecem no sistema, e você pode retomar depois pelo reprocessamento.

**Por que o sistema me bloqueia de instalar um artefato?**

As causas mais comuns são dados inválidos no arquivo, como CPF ou CNPJ inválido, colunas obrigatórias não preenchidas, a máscara do WMS não configurada, ou um artefato que já foi instalado e não pode ser reinstalado. Consulte o log para identificar a causa exata.

**Como peço suporte quando algo dá errado?**

Antes de abrir o chamado, consulte o log do arquivo com **Ver Log**, na aba **Arquivos processados**. Ao contatar o suporte da Sankhya, reúna o arquivo original (quando a privacidade permitir), a mensagem do log, capturas da tela onde ocorreu o problema e a versão do módulo em uso. Confira [Canais de atendimento e abertura de chamados](https://ajuda.sankhya.com.br/hc/pt-br/articles/360059840413-Canais-de-atendimento-e-abertura-de-chamados).

---

#### Documentação do Deploy Agent

1. [Conheça o Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/43952524117911)
2. [Processar documentos fiscais no Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/sections/44425067451159)
   - [Enviar e reprocessar documentos fiscais](https://ajuda.sankhya.com.br/hc/pt-br/articles/44309970843159)
   - [Regras de importação de MDF-e no Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/44309950201623)
   - [Regras de importação de NFS-e no Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/articles/44309955264919)
3. **Limites e perguntas frequentes** (você está aqui)

[← Voltar para Deploy Agent](https://ajuda.sankhya.com.br/hc/pt-br/sections/43952492055703)
