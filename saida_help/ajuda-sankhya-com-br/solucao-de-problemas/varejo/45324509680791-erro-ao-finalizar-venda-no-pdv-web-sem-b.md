---
id: "45324509680791"
titulo: "Erro ao finalizar venda no PDV Web sem baixa automática da nota (Usuário logado sem conta cadastrada)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324509680791-Erro-ao-finalizar-venda-no-PDV-Web-sem-baixa-autom%C3%A1tica-da-nota-Usu%C3%A1rio-logado-sem-conta-cadastrada"
trilha: "Solução de Problemas > Varejo"
atualizado_em: "2026-11-27T17:31:59Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# Erro ao finalizar venda no PDV Web sem baixa automática da nota (Usuário logado sem conta cadastrada)

**Mensagem**

Usuário logado sem conta cadastrada

**Situação**

Ao finalizar uma venda no PDV Web, o sistema exibe a mensagem e **não baixa a nota automaticamente**. O erro ocorre mesmo quando a **Conta PDV** já está criada e a conta para baixa está informada nas configurações do usuário.

**Solução**

**(1)** Acesse Configurações » Controle de Acesso » Usuários. Localize e abra o cadastro do usuário caixa utilizado no PDV Web.

**(2)** Na aba **Contas** **p/** **Baixa**, vincule a conta bancária que será utilizada pelo operador.

**(3)** No botão **Outras** **Opções**, confira se o campo **Número** **da** **conta** **padrão** na baixa está preenchido com a mesma conta.

**(4)** No cadastro da conta bancária, confirme:

- **"Tipo de Conta"**, selecione **"Caixa (PDV)"**.
- **"Operador Exclusivo"**, marque o **operador caixa** correspondente.

**Causa**

A baixa automática não acontece porque o sistema não consegue identificar uma conta válida vinculada ao usuário logado no PDV Web. 

Mesmo que a Conta PDV já esteja criada, é necessário garantir os três vínculos:

- Conta associada ao usuário na aba Contas p/ Baixa.
- Conta padrão na baixa configurada corretamente.
- Tipo de conta e operador exclusivo definidos corretamente.

**Após** **os** **ajustes**: realize um novo teste de venda no PDV Web para verificar se a baixa da nota ocorre automaticamente.
