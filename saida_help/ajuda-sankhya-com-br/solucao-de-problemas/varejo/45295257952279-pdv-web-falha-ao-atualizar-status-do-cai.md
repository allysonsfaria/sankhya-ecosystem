---
id: "45295257952279"
titulo: "PDV Web: Falha ao atualizar status do caixa. O usuario X não possui caixa aberto!"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295257952279-PDV-Web-Falha-ao-atualizar-status-do-caixa-O-usuario-X-n%C3%A3o-possui-caixa-aberto"
trilha: "Solução de Problemas > Varejo"
atualizado_em: "2026-11-25T19:57:21Z"
rotulos: ["Artigo criado KCS", "Varejo - KCS"]
---

# PDV Web: Falha ao atualizar status do caixa. O usuario X não possui caixa aberto!

**Mensagem**

Falha ao atualizar status do caixa. O usuario X não possui caixa aberto!

**Situação**

A mensagem é exibida quando o usuário tenta realizar a **abertura do caixa**, o que impede a operação de vendas.

#### **(1)**Verifique se a empresa utiliza o PDV Identificado.

Para realizar essa verificação:

1. Acesse a tela **Cadastro de PDV** (Comercial » Arquivo » Cadastro de PDV)
2. Localize o cadastro correspondente ao usuário que apresenta o erro.
3. Verifique se existem informações preenchidas para esse usuário.

**Importante:** se houver informações vinculadas ao usuário no Cadastro de PDV, significa que ele utiliza o PDV Identificado. Nesse caso, a opção **Caixa** não deve estar marcada no cadastro do usuário, pois isso pode gerar conflito na abertura do caixa

**(1)** Acesse **Configurações » Controle de Acesso » Usuários**.
**(2)** Localize o usuário que apresenta o erro.
**(3)** Acesse a aba **Identificação**.

**(4)** Desmarque a opção **Caixa**.

**(5)** Salve as alterações.

**(6)** Realize o login novamente. Acesse o **PDV Web** e tente abrir o caixa.

**Causa:**

Conflito com o PDV Identificado: o usuário estava marcado como **Caixa**, gerando conflito entre a abertura de caixa do PDV Identificado e a rotina tradicional do Sankhya (tabela TGFCAI).
