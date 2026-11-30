---
id: "45175897144599"
titulo: "Botão \"Mais opções\" vazio na tela Ratear Título (Design System): comportamento esperado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175897144599-Bot%C3%A3o-Mais-op%C3%A7%C3%B5es-vazio-na-tela-Ratear-T%C3%ADtulo-Design-System-comportamento-esperado"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:50:28Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Botão "Mais opções" vazio na tela Ratear Título (Design System): comportamento esperado

Por que o botão **"Mais opções"** (três pontos) não exibe nenhuma opção na tela de rateio do título, no layout Design System?

### Situação

Na tela **"Movimentação Financeira"** (Financeiro » Rotinas » Movimentação Financeira), no layout Design System, o usuário seleciona um título e clica em **"Ratear"**. Na tela **"Ratear Título"**, ao clicar no botão **"Mais opções"** da barra da grade, o menu abre vazio.

![Prévia da imagem](https://ajuda.sankhya.com.br/hc/article_attachments/45411486626455)

### Explicação

Esse é o **comportamento esperado** e não indica falha. No Design System, o botão "Mais opções" faz parte do padrão visual das grades e aparece em todas as telas, reunindo ações extras que cada tela pode oferecer.

A tela "Ratear Título" não possui ações extras além das que já ficam na própria barra e no rodapé da tela. Por isso, o menu é exibido sem opções. Nenhuma função do rateio deixou de existir.

### Onde ficam as ações do rateio

- **Critério de rateio:** campo no topo da tela, para aplicar um rateio pré-definido;
- **Incluir (+):** adiciona uma linha de rateio manual, com % Rateio, Centro de Resultado, Natureza, Projeto, Conta Contábil, Site e Valor;
- **Exportar** e **configuração da grade**: botões ao lado do "Mais opções";
- **Rateado / A ratear:** rodapé com o percentual e o valor já distribuídos e o que falta distribuir;
- **Confirmar / Cancelar:** botões no canto superior direito para gravar ou descartar o rateio.

### Diferença entre os layouts

No layout HTML5, a tela de rateio não possui o botão "Mais opções". As operações de rateio disponíveis no HTML5 continuam disponíveis no Design System pelos botões da tela. A diferença entre os layouts é apenas visual.
