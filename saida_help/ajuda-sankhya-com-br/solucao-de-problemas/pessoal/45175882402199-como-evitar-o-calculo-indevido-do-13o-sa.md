---
id: "45175882402199"
titulo: "Como evitar o cálculo indevido do 13º salário para funcionário com suspensão disciplinar"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175882402199-Como-evitar-o-c%C3%A1lculo-indevido-do-13%C2%BA-sal%C3%A1rio-para-funcion%C3%A1rio-com-suspens%C3%A3o-disciplinar"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T13:33:15Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Como evitar o cálculo indevido do 13º salário para funcionário com suspensão disciplinar

Como calcular o 13º salário de um funcionário com suspensão disciplinar sem gerar o evento indevidamente?

O sistema calcula o 13º salário indevidamente quando o motivo de afastamento usado na suspensão está parametrizado para **gerar direito ao 13º salário**. Para corrigir, desmarque essa opção no cadastro do código de afastamento e recalcule a folha.

### Passo a passo para corrigir o cadastro

Ajuste a configuração do afastamento e recalcule o 13º salário.

**(1)** Acesse a tela **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e localize a ocorrência de afastamento lançada para o funcionário.

**(2)** Identifique as descrições informadas nos campos **"Descrição FGTS"** e **"Descrição RAIS"** da ocorrência.

**(3)** Acesse a tela **"Código de Afastamento"** (Pessoal+ » Cadastros » Código de Afastamento) e localize o código correspondente ao motivo do afastamento.

- Considere apenas os afastamentos vinculados ao tipo de tabela **FGTS**, pois somente eles impactam os avos de direito ao 13º salário.

**(4)** **Desmarque** a opção **"Direito ao Décimo Terceiro"** e salve a alteração.

**(5)** Acesse a tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e **recalcule** a folha do 13º salário do funcionário.

**(6)** Confira o resultado. O sistema não deve mais calcular o evento de 13º salário indevidamente.

### Por que o sistema calcula o evento indevidamente

O cálculo ocorre porque o motivo de afastamento mantém o direito ao 13º salário.

Quando a opção **"Direito ao Décimo Terceiro"** está marcada no código de afastamento, o sistema entende que o funcionário mantém o direito ao benefício durante o afastamento. Por isso, ele calcula o 13º salário e não desconta os avos do período afastado.
