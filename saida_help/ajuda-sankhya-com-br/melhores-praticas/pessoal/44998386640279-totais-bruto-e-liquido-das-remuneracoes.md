---
id: "44998386640279"
titulo: "Totais bruto e líquido das remunerações divergentes no TRCT da rescisão: causa e correção"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44998386640279-Totais-bruto-e-l%C3%ADquido-das-remunera%C3%A7%C3%B5es-divergentes-no-TRCT-da-rescis%C3%A3o-causa-e-corre%C3%A7%C3%A3o"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-17T20:20:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Totais bruto e líquido das remunerações divergentes no TRCT da rescisão: causa e correção

Por que os totais bruto e líquido das remunerações no TRCT da rescisão estão divergentes?

Quando o Termo de Rescisão do Contrato de Trabalho (TRCT) apresenta **totais bruto e líquido divergentes**, uma das causas é um **evento vinculado a mais de um cadastro** na regra de cálculo. Em um caso analisado, o **total bruto ficou menor que o total de deduções** e o **valor líquido foi apresentado como R$ 0,00**. Essa duplicidade de vínculo faz o sistema apresentar os valores de forma incorreta na geração do TRCT.

### Como corrigir o vínculo duplicado do evento

Mantenha o evento vinculado a apenas um cadastro na regra de cálculo e gere o TRCT novamente.

**(1)** Acesse a tela **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo) e abra a regra usada pela empresa do funcionário.

**(2)** Na aba **"TRCT"**, verifique se algum evento calculado na rescisão está vinculado a mais de um cadastro.

- No caso analisado, o evento **519** estava vinculado aos cadastros **115** e **115.41**.

**(3)** Remova o vínculo do evento do cadastro indevido e **mantenha-o em apenas um cadastro**.

**(4)** Salve a regra e gere o TRCT novamente.

**(5)** Confira se os totais bruto e líquido das remunerações foram apresentados corretamente.

### Outras verificações no TRCT

Se a divergência continuar, verifique se os eventos calculados na rescisão estão associados corretamente aos campos de proventos e descontos.

Na tela **"Regras de Cálculo"** (INSERIR CAMINHO DA TELA), aba **"TRCT"**, sub-aba **"Eventos"**, confirme que cada evento calculado está no local correto, **provento** ou **desconto**. Confirme também que o funcionário tem o **sindicato** informado na tela **"Configuração Funcionários"** (Pessoal+ » Cadastros » Configuração Funcionários), pois sem esse vínculo o sistema pode não preencher corretamente as verbas no documento.
