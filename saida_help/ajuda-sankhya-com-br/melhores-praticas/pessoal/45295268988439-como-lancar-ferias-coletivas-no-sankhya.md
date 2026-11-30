---
id: "45295268988439"
titulo: "Como lançar férias coletivas no Sankhya para funcionários sem período aquisitivo completo e com feriados no período"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295268988439-Como-lan%C3%A7ar-f%C3%A9rias-coletivas-no-Sankhya-para-funcion%C3%A1rios-sem-per%C3%ADodo-aquisitivo-completo-e-com-feriados-no-per%C3%ADodo"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-26T20:04:36Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Como lançar férias coletivas no Sankhya para funcionários sem período aquisitivo completo e com feriados no período

Como lançar férias coletivas direto no Sankhya e tratar os feriados do período, sem depender da integração com o Pontotel?

É possível lançar as férias coletivas direto no Sankhya, mesmo para quem não completou o período aquisitivo. Informe apenas os **dias corridos de férias** que o grupo vai gozar. O sistema **não exclui feriados** da contagem informada: ele acrescenta um dia nas ocorrências para cada feriado encontrado no período.

Siga os passos abaixo:

**(1)** Acesse a tela de cálculo de férias (Pessoal+ » Rotinas Folha » Cálculos) e marque a opção **"Férias Coletivas"**. 

**(2)** Acesse a tela **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo), abra a aba **"Propriedades"** e sub-aba **"Férias"** e configure a opção **"Férias Coletivas>Mantém Período Aquisitivo"**.

- Se a opção estiver marcada, o sistema mantém o período aquisitivo dos funcionários com direito à totalidade das férias.
- Para quem tem direito a menos dias, o sistema quita o período, paga o restante como **licença remunerada** e inicia um novo período.

**(3)** No calculo, use os filtros para selecionar os funcionários que participarão das férias coletivas. É possível filtrar por **empresas, departamentos** ou selecionar individualmente.

**(4)** Informe a **data de início**, a **data de término** e a **quantidade de dias** de férias. 

**(5)** Execute o cálculo.

**(6)** Confira os recibos e as ocorrências para validar os dias de férias, a licença remunerada e a data de retorno ao trabalho.

### Como o sistema trata os feriados no período

O sistema considera as datas exatamente como foram lançadas e acrescenta um dia nas ocorrências para cada feriado.

Considere férias coletivas de **10 dias a partir de 22/12**, com feriado em 25/12:

- **Lançamento incorreto:** o período de 22/12 a 02/01 soma 12 dias, na tentativa de que os feriados fossem excluídos e restassem 10. O sistema calcula 12 dias corridos e ainda acrescenta dias nas ocorrências, que chegam a 14.
- **Lançamento correto:** informe 10 dias corridos, de 22/12 a 31/12. O sistema calcula **10 dias de férias**, acrescenta 1 dia nas ocorrências por causa do feriado de 25/12 e as ocorrências ficam com **11 dias**. O retorno ao trabalho é em **02/01**.

Para definir quais feriados não devem ser considerados no gozo das férias, por política interna ou acordo coletivo, consulte a sub-aba **"Férias"** da aba **"Propriedades"** em **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo) o campo "Feriados não computados nas férias".

### Como o sistema trata funcionários sem período aquisitivo completo

Quem não tem saldo suficiente recebe os dias disponíveis como férias e o restante como licença remunerada.

Ao incluir um funcionário sem dias suficientes nas férias coletivas, o sistema divide o cálculo:

- Os dias disponíveis no período aquisitivo são calculados como **férias normais**, com 1/3 constitucional.
- Os dias restantes até completar o período coletivo são calculados como **licença remunerada**.

Os dois valores aparecem no recibo de férias do funcionário.

Antes de calcular, confira também estes pontos:

- A **programação de férias** dos funcionários deve estar atualizada.
- O sistema usa a **data de admissão** como base para contar o período aquisitivo.
- **Faltas não justificadas** lançadas reduzem os dias de direito.
