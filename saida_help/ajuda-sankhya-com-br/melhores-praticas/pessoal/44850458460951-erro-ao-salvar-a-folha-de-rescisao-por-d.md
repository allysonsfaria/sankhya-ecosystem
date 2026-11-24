---
id: "44850458460951"
titulo: "Erro ao salvar a folha de rescisão por dependente não cadastrado (ORA-20101)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850458460951-Erro-ao-salvar-a-folha-de-rescis%C3%A3o-por-dependente-n%C3%A3o-cadastrado-ORA-20101"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-09T19:51:48Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro ao salvar a folha de rescisão por dependente não cadastrado (ORA-20101)

**Mensagem**

Não foi possível confirmar a folha de pagamento! 
Motivo: ORA-20101: Dependente 'X' não cadastrado. 
ORA-06512: em 'SANKHYA.TRG\_INC\_TFPVPS', line 16 
ORA-04088: erro durante a execução do gatilho 'SANKHYA.TRG\_INC\_TFPVPS'

**Situação**

Ao calcular a rescisão de um funcionário, o sistema impede salvar e confirmar a folha. A mensagem acima indica erro de trigger por **dependente não cadastrado**, mesmo que o funcionário **não tenha dependentes**.

**Solução**

**(1)** Acesse a tela **"Configuração de Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e, na aba **"Dependentes"**, confirme que o funcionário não possui dependentes cadastrados.

**(2)** Acesse a tela **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento) e localize o lançamento de desconto de plano de saúde do funcionário que usa a sequência de dependente. No caso analisado, ele estava em uma referência posterior à competência da rescisão.

**(3)** **Exclua** esse lançamento pela tela.

**(4)** Retorne ao cálculo da rescisão, **recalcule** a folha e **salve** novamente. Após a exclusão, a folha é salva normalmente.

**Causa**

O sistema tentou gravar um desconto de plano de saúde com sequência destinada a dependente (diferente de 0), para um funcionário **sem dependentes cadastrados**. O desconto do **titular** deve ser sempre informado com a **sequência 0**. As demais sequências são reservadas aos dependentes. Como não havia dependente correspondente, a trigger do banco bloqueou a gravação com o erro **ORA-20101**.
