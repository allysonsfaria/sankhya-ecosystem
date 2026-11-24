---
id: "44648549666711"
titulo: "Não pode desativar essa tabela! esta sendo referenciada pela tabela : X"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44648549666711-N%C3%A3o-pode-desativar-essa-tabela-esta-sendo-referenciada-pela-tabela-X"
trilha: "Solução de Problemas > Erros Internos"
atualizado_em: "2026-11-01T01:54:18Z"
rotulos: ["CVE - KCS"]
---

# Não pode desativar essa tabela! esta sendo referenciada pela tabela : X

**MENSAGEM:**

ORA-20101: Não pode desativar essa tabela! esta sendo referenciada pela tabela : X
ORA-06512: em "SANKHYA.TRG\_UPD\_TGFNTA", line 24
ORA-04088: erro durante a execução do gatilho 'SANKHYA.TRG\_UPD\_TGFNTA'

**SITUAÇÃO:**

Ao tentar desativar uma tabela de preço, o sistema aciona a trigger 'SANKHYA.TRG\_UPD\_TGFNTA', que impede a desativação quando a tabela está sendo referenciada por outra.

**SOLUÇÃO:**

Se for realmente necessário desativar a tabela de preços, a trigger 'SANKHYA.TRG\_UPD\_TGFNTA' deverá ser desabilitada, pois sua única função é gerar esse erro. Ela não afeta outras rotinas do sistema.

Após desabilitar a trigger, ao tentar desativar uma tabela de preço o sistema apresentará apenas o aviso:

**A tabela de preço: X está sendo referenciada pela tabela: Y,**
**Deseja realmente inativá-la?**

Ao confirmar a operação, a tabela será desativada.

**CAUSA:**

A trigger 'SANKHYA.TRG\_UPD\_TGFNTA' criada para impedir a desativação de tabelas de preços referenciadas por outras tabelas.
