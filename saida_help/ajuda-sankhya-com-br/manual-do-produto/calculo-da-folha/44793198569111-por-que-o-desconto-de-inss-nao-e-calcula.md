---
id: "44793198569111"
titulo: "Por que o desconto de INSS não é calculado na folha de pagamento?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793198569111-Por-que-o-desconto-de-INSS-n%C3%A3o-%C3%A9-calculado-na-folha-de-pagamento"
trilha: "Manual do Produto > Pessoas+ > Folha Mensal > Cálculo da Folha"
atualizado_em: "2026-11-06T18:41:46Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o desconto de INSS não é calculado na folha de pagamento?

O desconto de INSS não é calculado porque o tipo de tabela do colaborador está incorreto?

Quando o desconto de INSS não aparece no cálculo da folha, a causa pode ser o campo **"Tipo de Tabela de INSS/IRRF/SAL.FAM"** do colaborador, preenchido com uma opção que não corresponde ao seu enquadramento. Para colaboradores de **empresas privadas**, o campo deve estar com a opção **A - Empresas Privadas**. Com outra opção, como a **C**, o sistema não localiza a tabela correta e o desconto não é apresentado.

### Como corrigir o tipo de tabela de INSS

Corrija o campo e recalcule a folha para o desconto voltar a aparecer.

**(1)** Acesse a tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários) e localize o colaborador que está sem o desconto.

**(2)** No cadastro do colaborador, abra a aba de configurações e localize o campo **"Tipo de Tabela de INSS/IRRF/SAL.FAM"**.

![Imagem 1: (2) No cadastro do colaborador, abra a aba de configurações e localize o campo "Tipo de Tabela de INSS/IRRF/SAL.FAM" .](https://ajuda.sankhya.com.br/hc/article_attachments/44836103584151)

**(3)** Altere a opção para **"A - Empresas Privadas"** e salve o cadastro.

**(4)** Realize novamente o **cálculo da folha** (Pessoal+ » Rotinas Folha » Cálculos) e confira se o desconto de INSS foi apresentado.

### O que verificar se o campo já estiver correto

Se o campo já estiver com a opção A, revise outros pontos da configuração.

- Na tela **"Tabela de Faixas"** (Pessoal+ » Cadastros » Tabela de Faixas), confirme se os valores de **Limite Inferior**, **Limite Superior**, **Alíquota** e **Parcela a Deduzir** seguem a legislação vigente. Verifique também se a **última faixa** está com o **Limite da Faixa** igual a **9.999.999**.
- Na tela **"Eventos"** (Pessoal+ » Cadastros » Eventos), procure eventos inativos ou duplicados com a identificação **101 - Evento INSS Empregados**. Mantenha essa identificação apenas no evento principal de desconto de INSS.
