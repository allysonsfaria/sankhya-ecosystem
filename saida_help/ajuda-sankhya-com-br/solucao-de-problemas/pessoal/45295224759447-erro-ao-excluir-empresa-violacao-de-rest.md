---
id: "45295224759447"
titulo: "Erro ao excluir empresa (violação de restrição de integridade referencial)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295224759447-Erro-ao-excluir-empresa-viola%C3%A7%C3%A3o-de-restri%C3%A7%C3%A3o-de-integridade-referencial"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T11:07:29Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao excluir empresa (violação de restrição de integridade referencial)

**Mensagem**

Violação de restrição de integridade referencial: foram encontrados registros filhos na tabela TFPPGE.

**Situação**

A mensagem é apresentada quando o usuário tenta **excluir uma empresa** já cadastrada no sistema.

**Solução**

Não é possível apagar uma empresa depois que ela é criada. O procedimento correto é **desativar o cadastro** da empresa que não será mais utilizada. Para isso, siga os passos abaixo:

**(1)** Acesse a tela **"Empresa"** (Comercial » Preferências » Empresa).

**(2)** Localize a empresa que você tentava excluir.

**(3)** **Desative o cadastro** da empresa, em vez de excluí-la, e salve a alteração.

**Causa**

Depois de criada, a empresa passa a ter **ligações com diversas outras tabelas** do sistema, como a TFPPGE, que possui registros filhos vinculados a ela. Por causa dessa restrição de integridade referencial, o sistema impede a exclusão.
