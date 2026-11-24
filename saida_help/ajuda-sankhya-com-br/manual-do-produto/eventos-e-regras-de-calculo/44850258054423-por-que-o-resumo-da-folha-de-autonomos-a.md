---
id: "44850258054423"
titulo: "Por que o Resumo da Folha de autônomos apresenta valores diferentes dos eventos do holerite?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44850258054423-Por-que-o-Resumo-da-Folha-de-aut%C3%B4nomos-apresenta-valores-diferentes-dos-eventos-do-holerite"
trilha: "Manual do Produto > Pessoas+ > Configurações e Cadastros > Eventos e Regras de Cálculo"
atualizado_em: "2026-11-10T15:33:49Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o Resumo da Folha de autônomos apresenta valores diferentes dos eventos do holerite?

O Resumo da Folha de autônomos diverge dos eventos calculados no holerite do prestador por causa da configuração de impressão dos eventos?

O **Resumo da Folha** de autônomos pode apresentar valores consolidados diferentes dos eventos calculados no holerite do prestador. Isso acontece quando a configuração de impressão dos eventos de líquido e de descontos acumulados não está adequada. Em um caso analisado, o evento **"1002 - DESCONTOS ACUMULADOS AUTÔNOMO"** acumulava o valor total de R$ 3.000,00 e era considerado na consolidação do relatório. Por isso, os valores do resumo ficaram inconsistentes com os eventos da folha.

O problema ocorre **apenas no relatório**. O cálculo da folha e os eventos do holerite estão corretos, mesmo quando a folha já foi encerrada.

### Como corrigir a divergência

Ajuste o cadastro dos eventos e emita o resumo novamente.

**(1)** Acesse a tela **"Eventos"** (Pessoal+ » Cadastros » Eventos).

**(2)** Localize o evento **"516 - Líquido Autônomos"** e configure-o para **imprimir em todos os documentos**.

![Imagem 1: (2) Localize o evento "516 - Líquido Autônomos" e configure-o para imprimir em todos os documentos .](https://ajuda.sankhya.com.br/hc/article_attachments/44918883617431)

**(3)** Localize o evento **"1002 - Descontos Acumulados Autônomo"** e configure-o para **não imprimir**.

![Imagem 2: (3) Localize o evento "1002 - Descontos Acumulados Autônomo" e configure-o para não imprimir .](https://ajuda.sankhya.com.br/hc/article_attachments/44918883618839)

**(4)** Emita novamente o **"Resumo da Folha"** na rotina **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e confira se os valores consolidados correspondem aos eventos do holerite.

Após esses ajustes, o resumo é emitido com os valores esperados.
