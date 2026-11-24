---
id: "39370002021143"
titulo: "Como resolver quando o saldo de orçamento não aparece após confirmação manual do planejamento?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39370002021143-Como-resolver-quando-o-saldo-de-or%C3%A7amento-n%C3%A3o-aparece-ap%C3%B3s-confirma%C3%A7%C3%A3o-manual-do-planejamento"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-10-23T16:46:41Z"
rotulos: ["Configuração", "Movimentação Financeira", "Financeiro", "Orçamento", "REMANSALNAT", "Artigo criado KCS", "Financeiro - KCS"]
---

# Como resolver quando o saldo de orçamento não aparece após confirmação manual do planejamento?

Ao confirmar manualmente o planejamento orçamentário para um novo exercício, é esperado que o saldo implantado seja exibido na tela “Transferência Orçamentária” (Metas Orçamento » Transferência Orçamentária). No entanto, em algumas situações, mesmo após a confirmação, o saldo não é apresentado, impedindo a movimentação de valores entre as dotações orçamentárias.

Este problema pode estar relacionado à configuração do parâmetro **"Remaneja Saldo Natureza - REMANSALNAT"**, que interfere diretamente na visualização e no funcionamento das transferências orçamentárias.

### Verificação do parâmetro REMANSALNAT

O parâmetro **“Remanejamento de saldos entre naturezas - REMANSALNAT”** define como o sistema valida as transferências orçamentárias entre naturezas:

- **Habilitado:** o sistema permite transferir saldo para naturezas que **não possuem valor definido** no planejamento.
- **Desabilitado:** o sistema mantém o comportamento padrão e **valida se existe saldo** para a natureza de destino antes de permitir a transferência.

Para conferir a configuração, siga os passos abaixo:

**(1)** Acesse a tela “Preferências” (Configurações » Avançado » Preferências).

**(2)** Localize o parâmetro **“Remanejamento de saldos entre naturezas - REMANSALNAT”**.

**(3)** Verifique se ele está habilitado ou desabilitado.

**(4)** Ajuste conforme a necessidade:

- Para transferir saldo para naturezas **sem valor definido**, **habilite** o parâmetro.
- Para que o sistema **valide a existência de saldo** na natureza de destino, mantenha o parâmetro **desabilitado**.

**(5)** Salve as alterações realizadas.

### Validação da solução

Após Habilitar o parâmetro **REMANSALNAT**, realize os testes para confirmar que os valores passaram a ser apresentados corretamente:

**(1)** Acesse a tela **"Transferência Orçamentária"** (Metas Orçamento »  Transferência Orçamentária).

**(2)** Verifique se os saldos implantados estão sendo exibidos corretamente.

**(3)** Realize uma transferência orçamentária de teste para confirmar o funcionamento.

### Visualização dos movimentos no planejamento

É importante destacar que as transferências orçamentárias não são visualizadas diretamente nas linhas do planejamento. Trata-se de um comportamento padrão do sistema. Para visualizar esses movimentos, siga o procedimento abaixo:

**(1)** Acesse a tela **"Planejamento Orçamentário"** (Metas Orçamento » Planejamento Orçamentário).

**(2)** Clique no botão **"Outras Opções"**.

**(3)** Selecione a opção **"Ver Movimentos Orçamento/Meta"**.

**(4)** Visualize todas as transferências realizadas para a dotação orçamentária selecionada.

Seguindo esses procedimentos, o saldo de orçamento será exibido corretamente e as transferências orçamentárias poderão ser realizadas sem impedimentos.
