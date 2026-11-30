---
id: "45265264013079"
titulo: "Por que o S-5002 apresenta divergência entre eSocial e sistema quando falta o S-1210 do funcionário?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45265264013079-Por-que-o-S-5002-apresenta-diverg%C3%AAncia-entre-eSocial-e-sistema-quando-falta-o-S-1210-do-funcion%C3%A1rio"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T13:22:47Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o S-5002 apresenta divergência entre eSocial e sistema quando falta o S-1210 do funcionário?

Por que o relatório S-5002 mostra valores zerados no eSocial e preenchidos no sistema para um funcionário?

A divergência ocorre quando o **evento S-1210 (Pagamentos de Rendimentos do Trabalho) do funcionário não foi enviado** para a competência analisada. Sem o recibo do S-1210 no Portal do eSocial, não há valores apurados pelo eSocial para aquele funcionário. O relatório **"S-5002 - Conferência IRRF"** (Pessoal+ » Consultas » S-5002 - Conferência IRRF) passa a mostrar **"Valor eSocial" zerado**, enquanto o **"Valor Sistema"** traz o que a folha calculou.

### Como a divergência aparece no relatório

A diferença se repete em todos os tipos de valor do funcionário.

Nesse cenário, o "Valor eSocial" fica **0,00** em todos os tipos, e o "Valor Sistema" fica preenchido. Os tipos afetados são:

- Remuneração Mensal (11);
- 13º Salário (12);
- Previdência Social (41);
- PSO 13º (42);
- Plano Privado (67);
- Verba Transitada pela Folha (7900).

A competência do S-1210 segue o mês do pagamento. Por exemplo, a folha mensal de 12/2025 paga em 07/01/2026 exige o S-1210 na competência **01/2026**. Se esse evento não foi enviado, o relatório de 01/2026 apresenta a divergência.

### Como identificar e corrigir

Confirme se o S-1210 existe e, se não existir, envie-o e reprocesse a consolidação.

**(1)** Abra o relatório **"S-5002 - Conferência IRRF"** (Pessoal+ » Consultas » S-5002 - Conferência IRRF), informe a empresa e o período e identifique o funcionário com **"Valor eSocial"** zerado.

**(2)** Confira se o funcionário tem **S-1210 com recibo** na competência do pagamento. Faça a consulta na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e no Portal do eSocial.

**(3)** Se o evento não constar, **envie o S-1210** do funcionário na competência.

**(4)** Informe a **"Empresa Matriz"** e o **"Período"**, clique em **"Reprocessar Consolidação"** e confirme. Para ver o andamento, clique em **"Clique aqui para acompanhar"**.

**(5)** Quando o reprocessamento terminar, clique em **"Fechar"** e consulte o relatório novamente. A divergência do funcionário não deve mais aparecer.

### Quando a causa for outra

Se o S-1210 já foi enviado e a diferença continua, a origem está em outro ponto.

Nesse caso, compare os painéis do detalhamento do relatório e verifique, por exemplo, o cadastro da rubrica ou dos dependentes do funcionário. Também confira se a divergência está só em um tipo de valor, como a **"Dedução de Dependentes"**. Corrija a origem, reenvie os eventos e reprocesse a consolidação.
