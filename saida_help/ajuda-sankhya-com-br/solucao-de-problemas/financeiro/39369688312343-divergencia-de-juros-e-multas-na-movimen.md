---
id: "39369688312343"
titulo: "Divergência de juros e multas na Movimentação Financeira em boletos emitidos via API"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39369688312343-Diverg%C3%AAncia-de-juros-e-multas-na-Movimenta%C3%A7%C3%A3o-Financeira-em-boletos-emitidos-via-API"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-24T13:50:02Z"
rotulos: ["Movimentação Financeira", "Juros", "Atualização", "Boleto", "Financeiro", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# Divergência de juros e multas na Movimentação Financeira em boletos emitidos via API

**MENSAGEM**

Após o pagamento em atraso de um boleto emitido por conta integrada via API (Boleto Rápido API), a “Movimentação Financeira” mostra no campo de juros um valor maior que o cobrado pelo banco. Parece duplicado ou somado com a multa, mas na tela “Acompanhamento de Boleto API” o valor recebido pelo banco está correto.

**SITUAÇÃO**

A conta bancária está integrada via API e as instruções de cobrança estão na própria conta (por exemplo, juros de 0,03% ao dia e multa de 2%). O cliente paga o boleto com atraso, e o banco cobra os encargos corretamente, conforme essas instruções. Mesmo assim, na tela “Movimentação Financeira” (Financeiro > Consultas > Movimentação Financeira), o título baixado aparece com juros e multa diferentes do valor de fato recebido. Isso acontece mesmo sem nenhum usuário preencher esses campos manualmente.

**SOLUÇÃO**

**(1)** Abra a tela “Agendador de Cálculo de Juros e Multa” e veja se há agendamentos ativos. Essa rotina, quando executada, calcula os encargos e grava os valores direto nos títulos da Movimentação Financeira.

**(2)** Crie um filtro no Agendador para tirar da rotina os títulos de contas integradas via API. Se não houver outra necessidade, desative o agendamento para esses títulos. O banco já recebe as instruções de juros e multa no processo de credenciamento da conta API, então o cálculo interno é desnecessário e causa a divergência.

**(3)** Não use a tela “Cálculo de Juros e Multa” não preencha juros e multa à mão nos títulos de boletos via API. Esses valores não são enviados ao banco e não substituem os que vêm no retorno da API.

**(4)** Para corrigir títulos que já foram afetados, limpe manualmente os valores de juros e multa gravados pelo cálculo interno da tela da Movimentação financeira.

**(5)** Para conferir o valor que o banco recebeu de fato, use a tela “Acompanhamento de Boleto API” (Financeiro > Consultas > Acompanhamento de Boleto API).

**Importante:** Conforme a documentação do Boleto Rápido API, o retorno bancário devolve as informações de juros e multa somados no campo “Vlr Juros”. Nesses casos, o sistema grava o total no campo de juros da Movimentação Financeira e não separa juros de multa automaticamente. Esse é o comportamento padrão da integração, não um erro. Se a empresa precisa dos valores separados, isso só pode ser feito por personalização, e a viabilidade depende de análise técnica.

- Os campos de percentual de juros e multa aceitam no máximo duas casas decimais. Essa limitação vem do formato dos dados trocados com as instituições financeiras.

**(6)** Se o **banco cobrar percentuais diferentes** dos configurados na conta (por exemplo, juros e multa invertidos, como 60% de juros e 0,03% de multa), confira o credenciamento da conta API. Os juros e a multa enviados ao banco seguem as instruções informadas no credenciamento, feito na tela **"Assistente Melhores Práticas"** (Configurações » Rotinas » Assistente de Melhores Práticas).

- Abra o **"Assistente Melhores Práticas"** e corrija as instruções de cobrança da conta, informando os percentuais corretos (por exemplo, **0,03% de juros** e **2% de multa**). As próximas emissões de boletos já serão enviadas ao banco com as instruções corretas.
- Para os **boletos já emitidos**, consulte o banco sobre a possibilidade de alterar os percentuais sem cancelar os títulos. Se o banco não permitir, cancele os boletos anteriores e emita-os novamente pelo Sankhya.

**CAUSA**

A divergência tem três causas principais:

- **Agendador de Cálculo de Juros e Multa ativo:** a rotina calcula os encargos e grava os valores nos títulos de contas integradas via API. Depois que o retorno do banco é processado, esses valores não são apagados automaticamente, pois a API não possui autonomia de limpeza desses dados, somente popular nos campos da Movimentação Financeira os dados disponibilizados pelo banco.
- **Inserção manual** de juros e multa ou utilização da rotina **Cálculo de Juros e Multas.**
- **Credenciamento da conta API com percentuais incorretos:** as instruções de juros e multa cadastradas no **"Assistente Melhores Práticas"** estão trocadas ou erradas (por exemplo, invertidas), e o banco cobra o que recebeu nesse credenciamento, mesmo que a conta esteja correta em outras telas.

O resultado é que os encargos calculados pelo sistema ficam somados aos recebidos pelo banco, ou o banco cobra encargos diferentes dos esperados.
