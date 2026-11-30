---
id: "45324629302039"
titulo: "Como excluir uma ocorrência de contrato lançada com data retroativa?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324629302039-Como-excluir-uma-ocorr%C3%AAncia-de-contrato-lan%C3%A7ada-com-data-retroativa"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-30T14:30:44Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Como excluir uma ocorrência de contrato lançada com data retroativa?

O que fazer quando o sistema não permite excluir uma ocorrência de contrato lançada com data retroativa?

Quando uma ocorrência é lançada por engano com uma data muito antiga, ela passa a constar como a **primeira ocorrência** do contrato e a exclusão direta pode não ser permitida. Para corrigir a situação pelo próprio sistema, **exclua as ocorrências posteriores**, remova a ocorrência incorreta e **lance novamente** as ocorrências excluídas. **Não é necessária intervenção via banco de dados.**

### Por que o lançamento retroativo causa o problema?

A data retroativa muda a posição da ocorrência na sequência do contrato.

A tabela responsável por armazenar as ocorrências (**"TCSOCC"**) **não possui trigger nativa** que impeça lançamentos retroativos. Por isso, o sistema aceita o lançamento com a data antiga e a ocorrência passa a constar como a primeira da lista. Para removê-la, é necessário excluir antes as ocorrências lançadas depois dela.

### Como corrigir o lançamento pelo sistema?

Exclua as ocorrências posteriores, remova a incorreta e relance as demais.

**(1)** Acesse a tela **"Contratos"** (Contratos e Serviços » Arquivos » Contratos, aba Produtos/Serviços.) e localize o contrato que contém a ocorrência lançada com data retroativa.

**(2)** Exclua **todas as ocorrências posteriores** à ocorrência incorreta.

![Imagem 1: (2) Exclua todas as ocorrências posteriores à ocorrência incorreta.](https://ajuda.sankhya.com.br/hc/article_attachments/45410841217303)

**(3)** Exclua a **ocorrência lançada com data retroativa**.

**(4)** **Lance novamente** as ocorrências que foram excluídas no passo 2.
 
 **IMPORTANTE:** A exclusão e o relançamento das ocorrências devem ser realizados diretamente pela tela de Contratos, respeitando a sequência dos registros. Dessa forma, a correção é feita com segurança, sem necessidade de intervenção via banco de dados.
