---
id: "44640589004823"
titulo: "Impossível alterar apontamento, pois foram realizadas transferências de repositório cujas quantidades transferidas superariam as quantidades apontadas"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44640589004823-Imposs%C3%ADvel-alterar-apontamento-pois-foram-realizadas-transfer%C3%AAncias-de-reposit%C3%B3rio-cujas-quantidades-transferidas-superariam-as-quantidades-apontadas"
trilha: "Solução de Problemas > Produção"
atualizado_em: "2026-11-03T12:22:29Z"
rotulos: ["Passos para resolver", "Razão do erro", "Detalhe do erro", "Erro", "PROD_E00320", "excluir apontamento"]
---

# Impossível alterar apontamento, pois foram realizadas transferências de repositório cujas quantidades transferidas superariam as quantidades apontadas

![Imagem 1: MENSAGEM:](https://ajuda.sankhya.com.br/hc/article_attachments/44640616259351) **MENSAGEM:**

[PROD\_E00320] Impossível alterar apontamento, pois foram realizadas transferências de repositório cujas quantidades transferidas superariam as quantidades apontadas

**![Imagem 2: SOLUÇÃO:](https://ajuda.sankhya.com.br/hc/article_attachments/44640616259607)SOLUÇÃO:**

Para **regularizar o processo na produção**, avalie a melhor solução através das seguintes orientações:

**(1)** Acesse **"Ordens de Produção - NOVA"** (Produção » Rotinas » Ordens de Produção - Nova), localize as notas de **transferência/reserva** geradas pela OP e realize o cancelamento/exclusão das movimentações, permitindo **Cancelar a OP.**

**(2)** Caso não seja possível desfazer as movimentações e exista estoque do **Produto Acabado (PA)**, realize uma **OP de desmonte** para baixar o PA e dar entrada nas respectivas **Matérias-Primas (MPs).**

**(3)** Se o desmonte também não for viável, será necessário realizar um **ajuste de estoque**.

**(4)** Após a melhor solução aplicada, será possível **gerar uma nova OP**.

**Importante:** Tenha atenção aos **apontamentos parciais**. Ao marcar um apontamento como o último, o sistema poderá considerar a quantidade restante como **perda** e movimenta as quantidades nos repositórios para o repostiório de destino.

**![Imagem 3: CAUSA:](https://ajuda.sankhya.com.br/hc/article_attachments/44640616260119)CAUSA:**

A mensagem ocorre ao tentar excluir um apontamento cujo **PA já foi transferido entre repositórios**, como nas movimentações entre atividades, pois a exclusão deixaria as quantidades transferidas superiores às apontadas.

Também pode ocorrer quando a **OP é finalizada e posteriormente reaberta por personalizações**, procedimento que não faz parte do fluxo padrão do sistema.
