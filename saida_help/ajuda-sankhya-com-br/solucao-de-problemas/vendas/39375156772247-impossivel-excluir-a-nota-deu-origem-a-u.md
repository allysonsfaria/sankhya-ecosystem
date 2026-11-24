---
id: "39375156772247"
titulo: "Impossível excluir. A nota deu origem a uma ou várias outras notas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39375156772247-Imposs%C3%ADvel-excluir-A-nota-deu-origem-a-uma-ou-v%C3%A1rias-outras-notas"
trilha: "Solução de Problemas > Vendas"
atualizado_em: "2026-11-22T19:39:06Z"
rotulos: ["Fiscal", "NF-e", "Movimentação Financeira", "Portal de Vendas", "ORA-20101", "ORA-06512", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "CVE - KCS", "Plataforma - KCS"]
---

# Impossível excluir. A nota deu origem a uma ou várias outras notas

#### Imagem 1: MENSAGEM MENSAGEM

**[ORA-20101] Impossível excluir. A nota deu origem a uma ou várias outras notas.** ORA-06512: em "SANKHYA.TRG\_DLT\_TGFCAB" / ORA-04088: erro durante a execução do gatilho 'SANKHYA.TRG\_DLT\_TGFCAB'

#### SITUAÇÃO

Ao excluir ou cancelar um documento (nota, pedido ou orçamento), o sistema mostra a mensagem acima e não conclui a operação. O erro pode aparecer em qualquer tela que exclua ou cancele documentos, como a Central de Notas, o Portal de Vendas e o Portal de Compras.

#### SOLUÇÃO

Para resolver essa situação, siga o procedimento abaixo:

**(1)** Abra o documento que você quer excluir ou cancelar.

**(2)** Na grade de itens, clique em **Outras opções » Documentos relacionados**.

**(3)** Marque a opção **Todos os itens**. Por padrão, a tela mostra só o item selecionado.

**(4)** Na lista **Documento de Destino** estão todos os documentos gerados a partir deste. Dê um duplo clique em um deles para abri-lo.

**(5)** Exclua ou cancele cada documento da lista. Se um deles também tiver gerado outros documentos, comece por esses. A ordem é sempre do último documento gerado até o original.

**(6)** Quando a lista **Documento de Destino** estiver vazia, exclua ou cancele o documento original.

**Exemplo:** para excluir um pedido já faturado, exclua ou cancele primeiro a nota gerada. Assim o pedido volta a ficar pendente e pode ser excluído.

**Atenção:** se o documento gerado for uma nota já autorizada (NF-e, NFS-e etc.), removê-la significa cancelá-la, e o cancelamento tem prazo legal. Confirme com o responsável fiscal antes de continuar.

### CAUSA

O documento já foi usado para gerar outro documento. Exemplos: um pedido que já foi faturado em nota, ou uma nota que já teve devolução. Enquanto existir algum documento gerado a partir dele, o sistema impede a exclusão e o cancelamento. Assim, o documento gerado nunca fica sem a sua origem. No cancelamento de NF-e, NFS-e ou CT-e, essa verificação acontece antes do envio à SEFAZ ou à prefeitura. Por isso, a nota **não é cancelada** e continua como estava.
