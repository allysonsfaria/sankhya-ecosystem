---
id: "44793210565015"
titulo: "Por que a folha paga como trabalhados os dias após o início do auxílio-doença INSS?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44793210565015-Por-que-a-folha-paga-como-trabalhados-os-dias-ap%C3%B3s-o-in%C3%ADcio-do-aux%C3%ADlio-doen%C3%A7a-INSS"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-10T19:57:27Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a folha paga como trabalhados os dias após o início do auxílio-doença INSS?

A folha pode pagar dias após o início do afastamento INSS quando a ocorrência está lançada com dados incorretos?

Mesmo com o afastamento lançado, a folha mensal pode gerar proventos para o período de afastamento. Isso acontece quando o lançamento na tela **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) não está configurado corretamente. O sistema trata o afastamento conforme o **tipo de ocorrência**, as **datas de início e término** e a **recorrência** informada. Se algum desses itens estiver incorreto, o cálculo não respeita o afastamento, e o holerite exibe proventos para dias que a empresa não deveria pagar.

### Como corrigir o lançamento do afastamento

Confira o lançamento, ajuste o que for necessário e recalcule a folha.

**(1)** Acesse a tela **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e localize o funcionário afastado.

**(2)** Confira o **tipo de ocorrência** e as **datas de início e término** do lançamento.

- Lance os primeiros 15 dias, de responsabilidade da empresa, como **"Atestado Médico - Dias"**.
- Se o afastamento continuar após esse período, lance a continuação como **"Auxílio-Doença (INSS)"**.
- Mantenha os lançamentos sequenciais, sem sobreposição de datas. Um novo afastamento deve começar, no mínimo, no dia seguinte ao término do anterior.

**(3)** Verifique a **recorrência** do lançamento. Se estiver incorreta, **exclua** o atestado e **cadastre-o novamente**, configurando a recorrência como **"Recorrente de outro"**.

**(4)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e calcule novamente a folha mensal do funcionário.

**(5)** Consulte a tela **"Holerite"** (INSERIR CAMINHO DA TELA) e valide se os dias de afastamento não geram mais proventos e se o salário está proporcional aos dias trabalhados.

### Por que o campo descrição não resolve

O campo **"Descrição"** da ocorrência é apenas informativo e **não altera o cálculo**. Para a folha respeitar o afastamento, ajuste o tipo de ocorrência, as datas e a recorrência.
