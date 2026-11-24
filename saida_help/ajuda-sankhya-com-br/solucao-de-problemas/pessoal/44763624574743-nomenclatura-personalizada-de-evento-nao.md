---
id: "44763624574743"
titulo: "Nomenclatura personalizada de evento não aparece no TRCT e sai como \"Outros Descontos\""
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44763624574743-Nomenclatura-personalizada-de-evento-n%C3%A3o-aparece-no-TRCT-e-sai-como-Outros-Descontos"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-10T19:22:05Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Nomenclatura personalizada de evento não aparece no TRCT e sai como "Outros Descontos"

Por que o TRCT exibe "Outros Descontos" em vez do nome que configurei para o evento?

O **TRCT** só exibe o nome personalizado de um evento se ele estiver vinculado a um campo da aba **"TRCT"** da tela **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo), na regra usada pela empresa do funcionário. Quando o evento não está vinculado nessa aba, o relatório mostra a descrição padrão do campo, como **"Outros Descontos"**. Ajustar apenas a tela **"Padronização de Eventos"** não resolve.

### Como corrigir a exibição do evento

Vincule o evento ao campo correto da aba "TRCT" na regra de cálculo em uso.

**(1)** Acesse a tela **"Regras de Cálculo"** (Pessoal+ » Cadastros » Regras de Cálculo).

**(2)** Selecione a **regra de cálculo utilizada pela empresa do funcionário** e clique em **"Editar"**.

**(3)** Clique na aba **"TRCT"**, que reúne os campos configuráveis do relatório de rescisão.

**(4)** Identifique se o evento é um **provento** ou um **desconto** e localize um campo livre na seção correspondente.

- Se o evento for inserido na seção errada (provento em desconto, ou o contrário), o sistema emite um alerta.

**(5)** Dê um duplo clique no campo desejado e, no quadro de eventos, clique em **"+"** para adicionar o evento personalizado.

**(6)** Salve as alterações e emita o **TRCT** novamente para conferir a nomenclatura.

### Pontos de atenção

Confira o tipo do evento e a regra de cálculo antes de emitir o TRCT novamente.

- **Tipo do evento:** vincule o evento à seção que corresponde ao seu tipo, **provento** ou **desconto**. Em um caso analisado, o evento personalizado não estava vinculado na aba **"TRCT"** da regra utilizada. O relatório saiu como esperado depois que o evento foi cadastrado como provento.
- **Regra de cálculo:** ajuste a regra que o funcionário de fato utiliza. Se houver mais de uma regra, o ajuste em outra não altera o relatório.
- **Campos com descrição padrão:** alguns campos do TRCT seguem a **Portaria 1057 do Ministério do Trabalho** e não aceitam alteração. Use os **campos em branco** para eventos personalizados.
- **Emissões anteriores:** os TRCTs já emitidos não mudam. Emita o documento novamente após o ajuste.
