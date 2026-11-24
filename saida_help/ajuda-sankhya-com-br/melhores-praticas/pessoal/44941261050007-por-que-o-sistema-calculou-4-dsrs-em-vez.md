---
id: "44941261050007"
titulo: "Por que o sistema calculou 4 DSRs em vez de 5 na apuração da folha?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44941261050007-Por-que-o-sistema-calculou-4-DSRs-em-vez-de-5-na-apura%C3%A7%C3%A3o-da-folha"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-11T19:17:32Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o sistema calculou 4 DSRs em vez de 5 na apuração da folha?

Por que o DSR da folha considerou apenas 4 dias quando o esperado eram 5?

O sistema calcula o **DSR (Descanso Semanal Remunerado)** com base nos dias úteis e não úteis do período de apuração. Para identificar os dias não úteis, ele considera os **feriados cadastrados**. Se um feriado do período não estiver cadastrado, o sistema não o contabiliza e o DSR pode resultar em quantidade menor que a esperada.

Por exemplo, com a apuração configurada no dia 21 e o feriado de 12/10 sem cadastro, a folha calculou **4 DSRs** para todos os colaboradores, em vez de **5**.

### Como o período de apuração influencia o DSR

O período considerado no cálculo é definido pelo campo **"Dia de apuração do ponto"**, na tela **"Empresas"** (Pessoal+ » Cadastros » Empresas).

Com o dia de apuração configurado como 21, o sistema considera o período do **dia 22 do mês anterior ao dia 21 do mês atual**. Esse período não corresponde, necessariamente, ao primeiro e ao último dia do mês.

### Como identificar e corrigir a divergência

Verifique se o feriado do período está cadastrado e ajuste o que for necessário:

**(1)** Acesse a tela **"Empresas"** (Pessoal+ » Cadastros » Empresas), selecione a empresa e confirme o valor do campo **"Dia de apuração do ponto"**, para saber qual período a folha considera.

**(2)** Acesse a tela **"Feriados"** (Pessoal+ » Cadastros » Feriados) e verifique se todos os feriados do período de apuração estão cadastrados.

**(3)** Cadastre os feriados que estiverem faltando e remova os que foram incluídos indevidamente.

**(4)** Recalcule a folha para que o sistema considere a configuração atualizada de feriados e confira se a quantidade de DSRs está correta.
