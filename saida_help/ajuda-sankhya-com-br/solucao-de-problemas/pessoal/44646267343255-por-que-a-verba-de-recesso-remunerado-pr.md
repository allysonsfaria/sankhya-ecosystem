---
id: "44646267343255"
titulo: "Por que a verba de recesso remunerado proporcional não é calculada na rescisão de estagiário"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646267343255-Por-que-a-verba-de-recesso-remunerado-proporcional-n%C3%A3o-%C3%A9-calculada-na-rescis%C3%A3o-de-estagi%C3%A1rio"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T20:34:03Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a verba de recesso remunerado proporcional não é calculada na rescisão de estagiário

Por que o recesso remunerado proporcional não aparece no cálculo de rescisão do estagiário?

Na rescisão de estagiário, o sistema deve gerar automaticamente a verba **"Recesso Remunerado Proporcional"** (evento 235). Quando nenhum valor é apresentado, a causa pode estar no parâmetro **"FPSEMFERIAS"**, configurado na tela **"Preferências"** (INSERIR CAMINHO DA TELA). Com a marcação **02**, referente aos estagiários, o parâmetro **impede que esse vínculo tenha férias**. Sem o recesso, o sistema não calcula a verba proporcional na rescisão.

### Como corrigir o cálculo do recesso proporcional

Ajuste o parâmetro e recalcule o recesso do estagiário.

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências) e localize o parâmetro **"FPSEMFERIAS"**.

**(2)** Verifique se a marcação **02** (estagiários) está selecionada e, em caso afirmativo, **remova-a**.

**(3)** **Exclua o recesso** do estagiário que não foi considerado no cálculo.

**(4)** **Recalcule o recesso** e, em seguida, **refaça o cálculo da rescisão**.

**(5)** Confira se a verba **"Recesso Remunerado Proporcional"** foi apresentada corretamente no cálculo da rescisão.
