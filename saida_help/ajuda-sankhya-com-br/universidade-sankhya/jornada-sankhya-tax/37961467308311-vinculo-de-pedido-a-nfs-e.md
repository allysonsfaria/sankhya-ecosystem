---
id: "37961467308311"
titulo: "Vínculo de pedido à NFS-e"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/37961467308311-V%C3%ADnculo-de-pedido-%C3%A0-NFS-e"
trilha: "Universidade Sankhya > Jornada Sankhya Tax"
atualizado_em: "2026-11-30T14:21:50Z"
rotulos: ["Configuração", "NFSe", "Contrato", "TOP", "Financeiro"]
---

# Vínculo de pedido à NFS-e

## Vínculo de pedido às notas capturadas

#### Qual a importância dessa funcionalidade?

O vínculo do pedido à nota fiscal de serviço capturada é essencial para garantir controle e rastreabilidade nos processos financeiros e fiscais. Essa funcionalidade conecta o que foi contratado no pedido com o serviço efetivamente faturado, assegurando aderência aos valores, impostos e centros de custo definidos previamente. Com isso, a empresa ganha mais segurança na validação das notas, na liberação de pagamentos e no acompanhamento do status das contratações, mantendo a gestão organizada e confiável dentro do ERP Sankhya.

#### Quais problemas essa funcionalidade resolve?

- Evita pagamento de serviços sem pedido previamente aprovado.
- Reduz lançamentos de notas fora do escopo contratado.
- Impede divergências entre valores negociados e valores faturados.
- Simplifica a conferência fiscal e financeira no recebimento da nota.
- Garante rastreabilidade entre contratação, execução e pagamento.
- Diminui retrabalho na conciliação entre pedidos, notas e títulos financeiros.
- Facilita auditorias com histórico claro das operações.
- Fortalece o controle de orçamento e centro de custo.

#### Cenário de aplicação

A Axis LTDA., empresa do segmento atacado distribuidor, contratou um serviço mensal de manutenção preventiva de empilhadeiras utilizadas no centro de distribuição. O pedido de compra foi registrado no sistema com valor negociado de R$ 8.500, centro de resultado “Logística” e orçamento aprovado para o mês. Após a execução do serviço, o prestador emitiu a NFS-e, que foi capturada automaticamente pelo ERP Sankhya. Durante a conferência, o analista identificou que a nota foi integrada sem vínculo com o pedido de compra, o que faria o serviço aparecer como despesa sem contrato, comprometendo o controle orçamentário e a análise de custos da operação logística.

**Tarefa:** Assista ao vídeo de demonstração prática para entender como realizar o vínculo do pedido à NFS-e capturada. Em seguida, utilize as notas fiscais de serviço já capturadas em sua base, selecione uma NFS-e sem vínculo e realize a associação ao pedido de compra correspondente.

#### É o momento de aplicar o conhecimento adquirido! Execute as movimentações no ERP Sankhya

1. Acesse a tela **“Tipos de Operação - TOP”**
   **Menu:** Comercial » Arquivo » Cadastros » Tipos de Operação - TOP

- Selecione, no menu lateral esquerdo da tela, em **“Tipos de Movimento”**, a opção **“Nota de Compra”**;
- Selecione, com um duplo clique na grade de resultado, o tipo de operação utilizado para a nota de compra;
- Na aba **“Geral”**, selecione a opção **“Exigir algum item”**, no campo **“Exigir Pedido”**;
- **Salve** a alteração.

2. Acesse a tela **“Portal de Importação de XML”**
   **Menu:** Comercial » Rotinas » Portal de Importação de XML

- Utilize os filtros rápidos, localizados na seção esquerda da tela, e clique em **“Aplicar”**;
- Na seção de resultados selecione a NFS-e com o status **“Pendente”** (Utilize a coluna **“Status”** como guia);
- Após selecionada, na aba **“Serviços”**, confira ou vincule o serviço, visto que, sem um serviço vinculado devidamente, a aba **“Pedidos”** não lista os pedidos;
- Agora, na aba **“Pedidos”**, selecione o pedido de compra na seção **“Pedidos disponíveis”**;
  **Obs.:** A grade só traz pedidos confirmados e pendentes do mesmo parceiro, da mesma empresa e com o mesmo serviço.
- Realize o processamento da NFS-e;
  **Obs.:** Informações como Centro de Resultado, Natureza, Projeto, Comprador e Tipo de Negociação, vêm do próprio pedido.
