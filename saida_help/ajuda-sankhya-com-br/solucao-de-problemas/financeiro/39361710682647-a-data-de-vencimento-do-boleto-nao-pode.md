---
id: "39361710682647"
titulo: "A data de vencimento do boleto não pode ser anterior à data atual."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39361710682647-A-data-de-vencimento-do-boleto-n%C3%A3o-pode-ser-anterior-%C3%A0-data-atual"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-08T19:23:08Z"
rotulos: ["Configuração", "TOP", "Boleto", "Financeiro", "Erro", "Artigo criado KCS", "Financeiro - KCS", "Data de Vencimento"]
---

# A data de vencimento do boleto não pode ser anterior à data atual.

**MENSAGEM**

A data de vencimento do boleto não pode ser anterior à data atual.

**SITUAÇÃO**

O erro ocorre ao tentar registrar ao emitir um boleto e ao consultar na tela **"Acompanhamento de Boletos - API"** (Financeiro » Consultas » Acompanhamento de Boletos - API), quando a data definida para o vencimento do título é menor que a data do sistema.

**SOLUÇÃO**

Para solucionar esta ocorrência, siga os passos abaixo:

Acesse a tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira) e localize o título em questão.

No campo **"Data de Vencimento"**, verifique se a data inserida é anterior à data atual do sistema.

Altere o vencimento para uma data superior à data atual.

Clique no **"Botão Confirmar"** para salvar as alterações realizadas no registro.

**(5)** Após realizar a alteração, será necessário emitir um novo boleto para registro junto à instituição financeira ou, caso o boleto já tenha apresentado falha no registro, acessar a tela **"Acompanhamento de Boletos - API"** (Financeiro » Consultas » Acompanhamento de Boletos - API), selecionar o título e utilizar a opção **"Reprocessar registro"** para efetuar uma nova tentativa de registro.

![Imagem 1: Clique no "Botão Confirmar" para salvar as alterações realizadas no registro. (5) Após realizar a alteração, será…](https://ajuda.sankhya.com.br/hc/article_attachments/44872756477207)

Após o procedimento, consulte o status do boleto na mesma tela para confirmar se o registro foi realizado com sucesso.

 **CAUSA**

Essa validação considera as regras de registro de boletos estabelecidas pela instituição financeira. O vencimento pode ser definido para o **mesmo dia da emissão (D+0)** ou para uma data posterior, como o próximo dia útil (D+1), conforme as condições e os prazos de processamento adotados pelo banco.

O objetivo é garantir que a data de vencimento esteja de acordo com as regras bancárias aplicáveis, evitando inconsistências no registro de títulos com vencimento retroativo ou fora das condições permitidas pela instituição financeira.
