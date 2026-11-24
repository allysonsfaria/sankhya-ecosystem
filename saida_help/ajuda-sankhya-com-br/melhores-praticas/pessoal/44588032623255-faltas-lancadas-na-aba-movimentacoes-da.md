---
id: "44588032623255"
titulo: "Faltas lançadas na aba Movimentações da rescisão não abatem a periculosidade (evento 11)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44588032623255-Faltas-lan%C3%A7adas-na-aba-Movimenta%C3%A7%C3%B5es-da-rescis%C3%A3o-n%C3%A3o-abatem-a-periculosidade-evento-11"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-17T14:25:01Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Faltas lançadas na aba Movimentações da rescisão não abatem a periculosidade (evento 11)

Por que as faltas lançadas na aba **"Movimentações"** da folha de rescisão não são abatidas no cálculo da periculosidade?

Esse é o **comportamento padrão do sistema**, e não uma falha. O procedimento previsto para lançar faltas é a tela **"Faltas"** (Pessoal+ » Rotinas Folha » Faltas). Ao registrar por ela, o sistema executa **validações e tratamentos específicos**, como os reflexos em férias, DSR e restituição de faltas. Esses tratamentos garantem que as faltas sejam consideradas corretamente nos cálculos, inclusive no abatimento da periculosidade (evento 11) na folha de rescisão.

Quando o evento 102 (Faltas) é informado diretamente na aba **"Movimentações"** do cálculo (Pessoal+ » Rotinas Folha » Cálculos), essas validações **não são executadas**. O mesmo ocorre ao usar as rotinas **"Importador Folha"** e **"Lançamento de Movimento"** (Pessoal+ » Rotinas Folha » Lançamento de Movimento). Por isso, o desconto não aparece na periculosidade da rescisão.

### Por que a folha mensal abate e a rescisão não?

A folha mensal abate por esse caminho, mas ele não é suportado.

Na folha mensal, o abatimento das faltas lançadas diretamente na movimentação pode ocorrer. **Isso não torna o procedimento suportado**: para as duas folhas, o fluxo padrão é a tela **"Faltas"**. Qualquer processo diferente do padrão é considerado **personalização**.

### Como lançar as faltas corretamente

Lance as faltas pela tela **"Faltas"** e recalcule a rescisão.

**(1)** Acesse a tela **"Faltas"** (Pessoal+ » Rotinas Folha » Faltas) e **lance as faltas do colaborador** no período correspondente.

**(2)** **Refaça o cálculo da rescisão** do colaborador.

**(3)** Confira se o evento 11 (Periculosidade) **apresenta o abatimento das faltas**.
