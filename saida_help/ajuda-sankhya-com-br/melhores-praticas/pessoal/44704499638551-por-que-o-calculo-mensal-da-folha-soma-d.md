---
id: "44704499638551"
titulo: "Por que o cálculo mensal da folha soma dias de atestado a mais que o afastamento esperado?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44704499638551-Por-que-o-c%C3%A1lculo-mensal-da-folha-soma-dias-de-atestado-a-mais-que-o-afastamento-esperado"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-18T14:37:43Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o cálculo mensal da folha soma dias de atestado a mais que o afastamento esperado?

Por que o cálculo da folha considera dias de atestado divergentes do período de afastamento lançado?

Essa divergência costuma ocorrer quando o afastamento é lançado com o **tipo de ocorrência incorreto**. Por exemplo, o afastamento é cadastrado como atestado médico, mas na verdade se trata de acidente de trabalho. Nesse caso, a folha mensal pode somar **dias de salário base e dias de afastamento acima do total esperado** para o mês.

O sistema trata o afastamento de acordo com o **tipo de ocorrência** e com as **datas de início e término** lançadas. Por isso, confira esses dois itens antes de qualquer outro ajuste.

Para corrigir o lançamento, siga os passos:

**(1)** Acesse a tela **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e localize o funcionário com o afastamento.

**(2)** Confira o **tipo de ocorrência** e as **datas de início e término** do afastamento lançado.

**(3)** Se o afastamento foi cadastrado como atestado, mas é um acidente de trabalho, **exclua o registro incorreto**.

**(4)** Cadastre o afastamento novamente, selecionando o **tipo de ocorrência correto** (acidente de trabalho) e informando as datas do período.

**(5)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e calcule novamente a folha mensal do funcionário.

**(6)** Valide se os dias de salário base e de afastamento agora estão corretos.

### Como evitar sobreposição de datas entre afastamentos

Lance os afastamentos de forma sequencial, sem repetir datas.

Quando há coincidência de datas entre dois lançamentos de afastamento, o sistema pode contabilizar **dias indevidos** no cálculo. Um novo afastamento deve começar, no mínimo, **no dia seguinte ao término do anterior**.

- Exemplo incorreto: atestado médico de 30/04 a 13/05 e acidente de trabalho a partir de 10/05.
- Exemplo correto: atestado médico de 30/04 a 13/05 e acidente de trabalho a partir de 14/05.

O campo **"Descrição"** da ocorrência é apenas informativo e não altera o cálculo da folha.
