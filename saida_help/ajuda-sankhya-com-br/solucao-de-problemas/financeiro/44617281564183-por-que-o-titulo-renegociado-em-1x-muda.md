---
id: "44617281564183"
titulo: "Por que o título renegociado em 1x muda para 2x após a compensação financeira com desconto?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44617281564183-Por-que-o-t%C3%ADtulo-renegociado-em-1x-muda-para-2x-ap%C3%B3s-a-compensa%C3%A7%C3%A3o-financeira-com-desconto"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-30T14:48:18Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o título renegociado em 1x muda para 2x após a compensação financeira com desconto?

Por que a compensação financeira gera um título com o valor do desconto aplicado na renegociação?

Quando o usuário renegocia um título **com desconto** na tela **"Renegociação de Títulos"** (Financeiro » Rotinas » Renegociação de Títulos) e depois faz a compensação usando essa renegociação, o sistema pode gerar um **título com o valor correspondente ao desconto**. Com isso, a renegociação feita em 1x passa a apresentar valores e parcelas diferentes dos originais.

Esse comportamento ocorre quando a rotina **"Compensação Financeira"** (Financeiro » Rotinas » Compensação Financeira) não está configurada para **manter os descontos** calculados no título.

### Como corrigir o comportamento

Habilite a manutenção dos descontos nas preferências da compensação financeira.

**(1)** Acesse a tela **"Compensação Financeira"** (Financeiro » Rotinas » Compensação Financeira).

**(2)** Clique em **"Preferências"**, no painel de filtros à esquerda da tela.

![Imagem 1: (2) Clique em "Preferências" , no painel de filtros à esquerda da tela.](https://ajuda.sankhya.com.br/hc/article_attachments/45411389830167)

**(3)** Nas abas **"Receitas"** e **"Despesas"**, habilite a opção **"Manter Descontos?"** nos grupos **"Antes do vencimento"** e **"No vencimento"** e clique em **"Salvar"**.

![Imagem 2: (3) Nas abas "Receitas" e "Despesas" , habilite a opção "Manter Descontos?" nos grupos "Antes do vencimento" e "No…](https://ajuda.sankhya.com.br/hc/article_attachments/45411420564375)

Com as opções ativadas, os **descontos calculados no título são preservados** durante a compensação financeira e o sistema deixa de gerar o título com o valor do desconto. Após o ajuste, faça um novo teste de renegociação seguido de compensação para validar o resultado.

 **IMPORTANTE:** O desconto só é mantido até o vencimento do título, após o vencimento, aconselha-se a utilizar a opção "Zerar Descontos" nas preferências da Compensação Financeira. 

### Como o desconto é tratado em baixas parciais

Nas baixas parciais, o desconto é proporcional ao valor baixado.

Com **"Manter Descontos"** habilitada, em uma baixa parcial na compensação financeira o valor do desconto é **proporcionalizado conforme o valor baixado**.

**Observação:** Com a opção habilitada, a compensação de títulos com desconto pode exigir liberação de limites (evento **"Desconto no Financeiro"**). Nesse caso, o liberador deve aprovar a solicitação na tela **"Liberação de Limites"** (Configurações » Avançado » Liberação de Limites) e, em seguida, a compensação deve ser refeita.
