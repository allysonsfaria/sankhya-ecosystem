---
id: "45324492426775"
titulo: "Erro ao registrar funcionário na Configuração Funcionários (ORA-00001: restrição exclusiva (SANKHYA.PK_TFPFUN) violada)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324492426775-Erro-ao-registrar-funcion%C3%A1rio-na-Configura%C3%A7%C3%A3o-Funcion%C3%A1rios-ORA-00001-restri%C3%A7%C3%A3o-exclusiva-SANKHYA-PK-TFPFUN-violada"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T15:29:24Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao registrar funcionário na Configuração Funcionários (ORA-00001: restrição exclusiva (SANKHYA.PK_TFPFUN) violada)

**Mensagem**

ORA-00001: restrição exclusiva (SANKHYA.PK\_TFPFUN) violada

**Situação**

O erro aparece ao registrar um novo funcionário na tela **"Configuração Funcionários"** (Configurações » Cadastros » Pessoal » Configuração Funcionários). O sistema exibe a mensagem e **impede a conclusão do cadastro**.

**Solução**

**(1)** Na tela **"Configuração Funcionários"**, pesquise o **código** que seria usado na admissão e verifique se ele **já pertence a outro funcionário**.

**(2)** Se o código já estiver em uso, **não o reutilize**. Registre o novo funcionário com um **código ainda não utilizado**.

**(3)** Salve o registro e confirme que o funcionário foi cadastrado sem a exibição do erro.

**Causa**

A admissão foi realizada com um **código que já havia sido utilizado**. A chave primária **"PK\_TFPFUN"**, da tabela **TFPFUN** (funcionários), não permite registros duplicados. Por isso, o banco de dados rejeita a inclusão e retorna o erro **ORA-00001**.
