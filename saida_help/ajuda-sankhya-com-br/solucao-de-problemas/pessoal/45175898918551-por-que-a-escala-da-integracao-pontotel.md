---
id: "45175898918551"
titulo: "Por que a escala da integração Pontotel x Sankhya aplicou folgas em dias errados e gerou horas extras?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175898918551-Por-que-a-escala-da-integra%C3%A7%C3%A3o-Pontotel-x-Sankhya-aplicou-folgas-em-dias-errados-e-gerou-horas-extras"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-23T13:30:08Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que a escala da integração Pontotel x Sankhya aplicou folgas em dias errados e gerou horas extras?

A fase da escala definida na Pontotel causa folgas em dias errados e horas extras indevidas na folha?

Na integração entre Pontotel e Sankhya, a **fase da escala** definida na Pontotel determina em que dia do revezamento o colaborador começa. Se o colaborador for criado na Pontotel com uma fase diferente da esperada, as folgas ficam em dias errados. A folha então considera uma escala diferente da jornada prevista, por exemplo, de domingo a quinta em vez de segunda a sexta, e calcula **horas extras indevidas**.

### O que é a fase da escala

Cada fase representa um ponto de partida diferente dentro do mesmo revezamento.

As fases (**Fase 1**, **Fase 2**, **Fase 3** etc.) indicam em que ponto do revezamento o colaborador inicia a escala. A definição da fase é configurada **dentro da Pontotel**.

O Sankhya não cria nem altera as regras de folga e revezamento. Ele apenas recebe o código da carga horária e importa o que já foi predefinido na Pontotel. Por isso, uma fase incorreta na Pontotel leva a folgas incorretas na folha.

### Por que as horas extras foram geradas

O colaborador foi criado com a fase incorreta, o que deslocou os dias de folga.

No caso analisado, a colaboradora foi criada na Pontotel na **Fase 3** da escala, e o correto era a **Fase 2**. Com isso, o dia de folga ficou deslocado e a folha considerou uma escala diferente da jornada de segunda a sexta. O resultado foi o pagamento de horas extras indevidas.

### Por que o ajuste não corrigiu a folha já fechada

Referências já travadas não recebem alterações feitas depois do travamento.

A fase foi corrigida para a **Fase 2** diretamente na Pontotel, mas só depois de a folha ser travada. Como a referência já estava fechada, a correção não alterou essa folha. Ela vale apenas para as referências posteriores, que ainda estão destravadas.

### Como corrigir e evitar o problema

Ajuste a fase na Pontotel e confira a escala dos colaboradores novos antes de travar a folha.

- Corrija a **fase** da escala do colaborador diretamente na Pontotel.
- Confira a fase aplicada aos colaboradores recém-criados **antes de travar a folha**. Depois do travamento, a correção não altera a referência fechada.
- Para saber por que a Pontotel atribuiu determinada fase na criação do colaborador, acione o suporte da Pontotel. O Sankhya não tem acesso a esse processo.
