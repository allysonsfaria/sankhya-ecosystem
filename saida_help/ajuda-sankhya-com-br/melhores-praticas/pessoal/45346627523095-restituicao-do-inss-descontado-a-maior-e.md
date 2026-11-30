---
id: "45346627523095"
titulo: "Restituição do INSS descontado a maior em férias com dois vínculos empregatícios e teto ultrapassado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45346627523095-Restitui%C3%A7%C3%A3o-do-INSS-descontado-a-maior-em-f%C3%A9rias-com-dois-v%C3%ADnculos-empregat%C3%ADcios-e-teto-ultrapassado"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-27T17:07:25Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Restituição do INSS descontado a maior em férias com dois vínculos empregatícios e teto ultrapassado

Como restituir o INSS descontado a maior nas férias quando o funcionário possui dois vínculos?

Quando o funcionário possui dois cadastros e o cálculo de férias ultrapassa o teto em ambos, o sistema **desconta o INSS integralmente em cada recibo de férias**. A restituição ocorre na **folha mensal**, desde que os valores do outro vínculo sejam informados nos eventos **"505"** e **"506"** antes do cálculo.

### Por que o INSS é descontado integralmente nas férias

O desconto nas férias é provisório e não considera o outro vínculo.

No cálculo de férias, o sistema **não recompõe as bases e os valores de INSS descontados em outros vínculos**. Por isso, cada recibo de férias provisiona o desconto integral, sem considerar o que já foi descontado no outro vínculo.

O INSS é apurado por competência, sobre a remuneração total do mês. O valor definitivo é calculado na folha mensal.

### Como restituir o INSS na folha mensal

Lance os eventos **"505"** e **"506"** antes de calcular a folha mensal.

**(1)** Acesse o lançamento de movimento do funcionário (Pessoal+ » Rotinas Folha » Lançamento de Movimento).

**(2)** Lance o evento **"505 – Base INSS Outras Fontes"** com o valor da **base de INSS do outro vínculo** na competência.

**(3)** Lance o evento **"506 – INSS Retido Outras Fontes"** com o valor de **INSS descontado no outro vínculo** na competência.

**(4)** Calcule a folha mensal em **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos). Se a folha já foi calculada, **recalcule-a** após os lançamentos.

**(5)** Confira no holerite se a restituição foi gerada e se o **desconto total de INSS, somando os vínculos, respeita o teto** da competência.

Com os eventos lançados, o cálculo mensal considera a remuneração total do funcionário e aplica corretamente o teto. Também **restitui automaticamente o valor descontado a maior** no recibo de férias.

### Recomendações

Siga estas orientações para evitar valores incorretos na competência.

- Nos eventos **"505"** e **"506"**, informe **todas as verbas do outro vínculo na competência**, inclusive férias e 1/3, quando houver.
- Quando as férias abrangem dois meses, faça os lançamentos **em cada competência**, de acordo com os valores correspondentes a cada mês.
- Lance os eventos **antes do cálculo da folha mensal**.
- Esse procedimento se aplica **somente ao INSS**. O IRRF sobre férias é calculado no momento do pagamento e não sofre ajuste na folha mensal.
