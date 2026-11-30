---
id: "45295202171543"
titulo: "Avos do 13º salário de colaboradora afastada no período aquisitivo não são contados corretamente"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45295202171543-Avos-do-13%C2%BA-sal%C3%A1rio-de-colaboradora-afastada-no-per%C3%ADodo-aquisitivo-n%C3%A3o-s%C3%A3o-contados-corretamente"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-11-30T13:11:35Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Avos do 13º salário de colaboradora afastada no período aquisitivo não são contados corretamente

Por que o 13º salário desconsidera avos de uma colaboradora afastada durante o período aquisitivo?

O sistema define os avos de direito pela configuração do **código de afastamento** lançado nas ocorrências da colaboradora. Se o campo **"Direito ao Décimo Terceiro"** está desmarcado nesse código, os meses do afastamento **não contam como avos** de 13º. Isso gera a divergência no cálculo, como a falta de vários meses.

Em um caso atendido, a ocorrência de licença maternidade estava vinculada ao código **"Afast. temp. p/ licença gestante"**, sem o campo **"Direito ao Décimo Terceiro"** marcado. Depois que o campo foi marcado, os avos foram calculados corretamente.

### Como corrigir a contagem de avos

Ajuste o código de afastamento e recalcule a folha do 13º salário.

**(1)** Acesse **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências) e identifique o **código de afastamento** lançado para a colaboradora .

**(2)** Acesse **"Código de Afastamento"** (Pessoal+ » Cadastros » Código de Afastamento) e localize o código identificado.

**(3)** Marque o campo **"Direito ao Décimo Terceiro"** e salve a alteração.

![Imagem 1: (3) Marque o campo "Direito ao Décimo Terceiro" e salve a alteração.](https://ajuda.sankhya.com.br/hc/article_attachments/45298043009559)

**(4)** Acesse **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e recalcule a folha do **13º salário** da colaboradora.

**(5)** Confira se os **avos de direito** foram calculados corretamente.

### Quando marcar ou desmarcar o campo "Direito ao Décimo Terceiro"

O campo deve refletir se o tipo de afastamento dá direito ao 13º salário.

- **Marque** o campo nos códigos de afastamento cujos meses devem contar como avos de 13º, como no caso da licença maternidade.
- **Desmarque** o campo nos códigos que não concedem esse direito. Se o campo estiver marcado indevidamente, o sistema calcula avos a mais.
- Ao analisar os códigos, considere apenas os vinculados ao tipo de tabela **FGTS**, pois somente eles impactam o cálculo dos avos de direito ao 13º salário.

**Atenção:** o código de afastamento pode ser usado por outros funcionários. Antes de alterar o campo, confirme se a mudança vale para todos que usam esse código.
