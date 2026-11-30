---
id: "44850344468503"
titulo: "Erro ao baixar despesas do Portal de Compras com negociação por recibo ([ORA-20101] O financeiro está vinculado a uma NF-e)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850344468503-Erro-ao-baixar-despesas-do-Portal-de-Compras-com-negocia%C3%A7%C3%A3o-por-recibo-ORA-20101-O-financeiro-est%C3%A1-vinculado-a-uma-NF-e"
trilha: "Solução de Problemas > Financeiro"
atualizado_em: "2026-11-30T14:40:48Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Erro ao baixar despesas do Portal de Compras com negociação por recibo ([ORA-20101] O financeiro está vinculado a uma NF-e)

**Mensagem**

[ORA-20101] O financeiro está vinculado a uma NF-e. Não é possível realizar a baixa.

**Situação**

A mensagem aparece ao **baixar os títulos** de despesas lançadas pelo **"Portal de Compras"** (Comercial » Rotinas » Portal de Compras) com tipos de negociação por recibo, como compra de uso e consumo ou de serviços. Essas operações não exigem nota fiscal e não pedem chave de acesso no lançamento. Os títulos são gerados normalmente, mas o sistema bloqueia a baixa pelo gatilho **"TRG\_INC\_UPT\_TGFFIN\_STATUSNFE"**, que aponta vínculo com uma NF-e não autorizada pela Sefaz.

**Solução**

**(1)** Acesse a tela **"Tipos de Operação - TOP"** (Comercial » Arquivo » Cadastros » Tipos de Operação - TOP) e localize a TOP utilizada no lançamento da despesa.

**(2)** Na aba **"NF-e/NFC-e/CF-e"**, altere o campo **"NF-e"** de "Normal" para **"Convencional (Não Usa NF-e)"**.

**(3)** **Salve** a alteração da TOP.

**(4)** Lance uma **nova despesa** com a TOP ajustada e realize a baixa normalmente.

**IMPORTANTE:** a alteração vale apenas para os **próximos lançamentos**. Os títulos de notas já lançadas com a configuração anterior continuam bloqueados. Para regularizá-los, **exclua o lançamento** e refaça-o com a TOP corrigida.

**Causa**

A TOP estava configurada como **nota fiscal eletrônica normal**, então o sistema passou a tratar o financeiro como vinculado a uma NF-e que precisa ser autorizada pela Sefaz. Como as operações por recibo não são enviadas à Sefaz, a nota nunca é aprovada e a validação impede a baixa dos títulos. Essa validação ocorre quando a empresa utiliza NF-e e a nota não está aprovada pela Sefaz.

**Observação:** Se a operação realmente utiliza NF-e e a nota está aguardando autorização, o bloqueio da baixa é esperado. Nesse caso, consulte o artigo [Título só pode ser baixado se a nota estiver Aprovada ou enviada EPEC ou ser Danfe de Segurança ou ser Conting.Off-Line NFC-e](https://ajuda.sankhya.com.br/hc/pt-br/articles/360043603434).
