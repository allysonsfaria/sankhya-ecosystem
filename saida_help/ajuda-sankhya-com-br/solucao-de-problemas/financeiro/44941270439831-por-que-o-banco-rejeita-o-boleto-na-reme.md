---
id: "44941270439831"
titulo: "Por que o banco rejeita o boleto na remessa quando o título está com desdobramento 0?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941270439831-Por-que-o-banco-rejeita-o-boleto-na-remessa-quando-o-t%C3%ADtulo-est%C3%A1-com-desdobramento-0"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-19T17:54:39Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o banco rejeita o boleto na remessa quando o título está com desdobramento 0?

Ao enviar o arquivo de remessa, o banco pode rejeitar o registro de um boleto específico, enquanto os demais títulos da mesma remessa são registrados normalmente. Isso acontece quando o título rejeitado está com o campo **"Desdob."** igual a **0** na tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira).

### Por que acontece

O arquivo de remessa leva o número da parcela a partir do campo "Desdob." do título. O banco exige que essa numeração comece em 01. Quando o título está com desdobramento 0, a remessa é gerada com a parcela **00** e o banco não registra o boleto.

O título pode ficar com desdobramento 0 em duas situações:

- **Tipo de negociação com prazo 0 na primeira parcela:** o sistema trata essa parcela como entrada à vista e grava o título com desdobramento 0. Por exemplo, uma venda com o tipo de negociação 0/30/60 gera os títulos com desdobramento 0, 1 e 2, e o título de desdobramento 0 vence na própria data da venda.
- **Lançamento manual na Movimentação Financeira:** o campo "Desdob." fica na aba **"Outras informações"** do lançamento e aceita o valor 0. O sistema não possui bloqueio nativo nem parâmetro que impeça esse preenchimento.

### Como identificar e corrigir

**(1)** Abra o título rejeitado na tela **"Movimentação Financeira"**, acesse a aba **"Outras informações"** e confira se o campo **"Desdob."** está com o valor 0.

**(2)** Se o título foi gerado por uma nota, identifique o **tipo de negociação** utilizado e verifique o prazo da primeira parcela na tela **"Tipos de Negociação"** (Comercial » Arquivo » Cadastros » Tipos de Negociação), aba **"Parcelas"**.

**(3)** Se a primeira parcela tiver prazo 0 e deva ser cobrada por boleto, ajuste o tipo de negociação conforme o processo da empresa. Por exemplo, informe um prazo maior que 0 para essa parcela ou utilize, na parcela de entrada, um tipo de título que não seja boleto.

**(4)** Se o título foi lançado manualmente, informe no campo "Desdob." uma numeração a partir de 1 antes de gerar o boleto.

**(5)** Gere um novo título e um novo boleto com a configuração corrigida e, em seguida, gere um novo arquivo de remessa e envie ao banco.

### Observações

- Como o sistema não bloqueia o desdobramento 0 no lançamento manual, confira o campo "Desdob." antes de gerar boletos para títulos lançados diretamente na Movimentação Financeira.
- O sistema não gera boletos para títulos com data de vencimento igual à data de negociação, característica de vendas à vista. Por isso, a parcela de entrada com prazo 0 normalmente não deve ser cobrada por boleto.

### Artigos relacionados

- [Tipos de Negociação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173)
