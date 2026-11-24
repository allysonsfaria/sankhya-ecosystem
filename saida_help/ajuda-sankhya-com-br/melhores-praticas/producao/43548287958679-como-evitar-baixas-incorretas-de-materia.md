---
id: "43548287958679"
titulo: "Como evitar baixas incorretas de materiais não marcados para consumo por refugo na produção?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548287958679-Como-evitar-baixas-incorretas-de-materiais-n%C3%A3o-marcados-para-consumo-por-refugo-na-produ%C3%A7%C3%A3o"
trilha: "Melhores Práticas > Produção"
atualizado_em: "2026-10-26T14:26:07Z"
rotulos: ["Perda", "Artigo criado KCS", "Produção - KCS", "baixa indevida", "consumo incorreto"]
---

# Como evitar baixas incorretas de materiais não marcados para consumo por refugo na produção?

A correta configuração dos materiais na produção é fundamental para garantir que apenas os insumos realmente consumidos em perdas ou refugos sejam baixados do estoque de forma proporcional. Quando materiais não estão devidamente marcados como **"Material consumido por refugo"**, o sistema pode realizar baixas incorretas, afetando o controle de estoque, o custo dos produtos e a rastreabilidade dos processos produtivos.

Este artigo apresenta as melhores práticas para evitar a baixa indevida de materiais não marcados para consumo por refugo, detalhando como configurar corretamente o processo produtivo e os impactos de uma configuração inadequada.

### Configuração correta dos materiais na produção

Para garantir que apenas os materiais realmente consumidos em perdas ou refugos sejam baixados do estoque, acione a marcação **"Material consumido por refugo"** na configuração da **"Composição do Produto"** (Produção » Cadastros » Composição do Produto) aba Matérias-Primas. Essa marcação determina que o consumo do material será proporcionalizado entre o produto acabado bom e o refugo, conforme a quantidade apontada em cada situação.

Caso a marcação não seja realizada, o sistema irá considerar todo o consumo do material apenas para o produto acabado bom, mesmo que parte da produção tenha sido perdida ou refugada. Isso pode gerar inconsistências no estoque e no custo dos produtos.

### Impactos da baixa incorreta de materiais

Quando um material não está marcado como **"Material consumido por refugo"**, mas ocorre perda ou refugo na produção, o sistema não realiza a baixa proporcional desse insumo para a nota de refugo(TOP de produção devidamente configurada no processo produtivo). Assim, todo o consumo é alocado apenas ao produto acabado bom, desconsiderando o consumo real do material nas unidades perdidas.

Isso pode resultar em:

- **Estoque irreal de matérias-primas**: o saldo do material não reflete o consumo real, pois parte dele foi utilizada em produtos refugados.
- **Custo do produto acabado distorcido**: o custo das perdas não é apropriado corretamente, afetando a apuração de resultados e a precificação.
- **Risco de auditoria e rastreabilidade**: a baixa incorreta pode dificultar a identificação de desvios e perdas no processo produtivo.

### Melhores práticas para evitar baixas indevidas

Para evitar a baixa incorreta de materiais não marcados como consumidos por refugo, siga as orientações abaixo:

**(1)** Na tela Composição do Produto aba Matérias-Primas, acione a marcação **"Material consumido por refugo"** apenas para os insumos que realmente devem ser baixados proporcionalmente entre produtos bons e refugados.
**(2)** Revise periodicamente a **"Composição do Produto"** de cada atividade para garantir que a marcação está correta, principalmente em processos com alto índice de perdas.
**(3)** Ao realizar apontamentos de produção com perdas, confira se a nota de refugo está consumindo apenas os materiais marcados para esse fim.
**(4)** Evite marcar como **"Material consumido por refugo"** insumos que não devem ser apropriados ao refugo, para não distorcer o custo do produto acabado.
**(5)** Em caso de dúvidas, utilize relatórios de movimentação de estoque e análise de custos para validar se as baixas estão ocorrendo conforme o esperado.

Seguindo essas práticas, é possível garantir o correto controle de estoque, a apuração precisa dos custos e a rastreabilidade das perdas no processo produtivo.

**Observação:** Caso seja necessário executar o processo produtivo contemplando **todas as atividades**, cada uma delas deverá ser **devidamente configurada com sua respectiva nota de refugo**, garantindo o correto registro das movimentações durante a execução do processo.
