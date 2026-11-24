---
id: "44971112886039"
titulo: "Por que o desconto da antecipação do 13º paga nas férias não ocorre na 1ª parcela do 13º salário?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44971112886039-Por-que-o-desconto-da-antecipa%C3%A7%C3%A3o-do-13%C2%BA-paga-nas-f%C3%A9rias-n%C3%A3o-ocorre-na-1%C2%AA-parcela-do-13%C2%BA-sal%C3%A1rio"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T18:57:44Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o desconto da antecipação do 13º paga nas férias não ocorre na 1ª parcela do 13º salário?

O evento 301 não desconta a antecipação do 13º paga nas férias e a 1ª parcela sai em duplicidade?

Quando o funcionário recebe a antecipação do 13º salário nas férias (evento **"3000 - Antecipação 13º Salário"**) e a **1ª parcela do 13º** é calculada depois, o evento **"301 - DESC ANTECIP 13 SALARIO"** deve descontar o valor já pago. Se o desconto não acontece, a 1ª parcela é paga novamente por inteiro. Isso pode ocorrer na condição onde a **fórmula do evento 301** está **personalizada** e a condição dela só permite o desconto na **2ª parcela** do 13º.

### Como identificar o problema

O cálculo gera o valor integral da 1ª parcela, mesmo com a antecipação já paga nas férias.

Na fórmula personalizada do evento **"301 - DESC ANTECIP 13 SALARIO"**, a condição só permite descontar a antecipação na **2ª parcela**. Como a folha calculada é da **1ª parcela**, o desconto não é aplicado e o valor sai em duplicidade.

### Como corrigir a fórmula do evento 301

Ajuste a condição da fórmula para que o desconto também ocorra na 1ª parcela.

**(1)** Acesse o cadastro do evento **"301 - DESC ANTECIP 13 SALARIO"** (Pessoal+ » Cadastros » Eventos).

**(2)** Confira se a **fórmula** do evento é **personalizada** e se a condição restringe o desconto à 2ª parcela do 13º.

**(3)** Ajuste a fórmula para que a condição considere a **1ª parcela** (`&PAR13S= 1`). 

**(4)** Reprocesse o cálculo da folha da 1ª parcela do 13º e confirme que o evento **301** foi calculado com o desconto da antecipação.
