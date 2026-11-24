---
id: "44971076339223"
titulo: "Recebimento PDV Web (Não existe Tipo de Título configurado para o PDV Web com este Subtipo)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971076339223-Recebimento-PDV-Web-N%C3%A3o-existe-Tipo-de-T%C3%ADtulo-configurado-para-o-PDV-Web-com-este-Subtipo"
trilha: "Solução de Problemas > Varejo"
atualizado_em: "2026-11-24T14:00:45Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# Recebimento PDV Web (Não existe Tipo de Título configurado para o PDV Web com este Subtipo)

**Mensagem**

Não existe Tipo de Título configurado para o PDV Web com este Subtipo

**Situação**

O erro aparece quando o usuário tenta receber via **QR Code PIX** na aba **"Portal de Caixa"** do PDV Web.

**Solução**

**(1)** Acesse a tela **Tipos de Título** (Financeiro » Arquivos » Cadastros » Tipos de Título » Tipos de Título), localize o tipo de título PIX e verifique se o campo **Subtipo** está preenchido corretamente.

**(2)** Na aba **"Geral"**, confira se o campo **"Tipo de pgto para NFC-e/NF-e/CF-e"** está preenchido com o subtipo do PIX (**"17-Pagamento Instantâneo (PIX) - Dinâmico"**).

**(3)** Na aba **Fast Service**, verifique se a opção **Utiliza no Fast Service?** está marcada. Caso não esteja, marque-a e salve as alterações.

**(4)** Acesse a tela **Contas** (Configurações » Cadastros » Bancários) e marque a opção **Utiliza PIX PDV** na conta que será utilizada para receber o PIX.

**(5)** Acesse **Preferências da Empresa** (Financeiro » Preferências), abra a aba **PIX** e vincule a conta bancária configurada anteriormente. Ela deverá estar disponível na pesquisa.

**(6)** Feche completamente o PDV Web, reabra-o e refaça o recebimento via QR Code.

**Observação:** o Portal de Vendas (Central de Vendas) ainda não possui recebimento via PIX. Para notas geradas nele, acesse o título pela **"Movimentação Financeira"** e use o botão de recebimento da própria tela para gerar o QR Code.

**Causa**

O erro ocorre porque o tipo de título usado no PDV Web não tem a opção **"Utiliza no Fast Service?"** marcada. Sem ela, o sistema não reconhece o título nas operações de frente de caixa.

Além disso, se as contas bancárias estiverem sem a marcação **"Utiliza PIX PDV"**, elas não aparecem para vinculação na aba **"PIX"** das **"Preferências da Empresa"**. Nesse caso, o recebimento via QR Code no PDV Web não funciona.
