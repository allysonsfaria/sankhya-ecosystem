---
id: "45147379131543"
titulo: "Provisão de colaborador transferido entre empresas: por que ela não aparece junto à da empresa atual"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45147379131543-Provis%C3%A3o-de-colaborador-transferido-entre-empresas-por-que-ela-n%C3%A3o-aparece-junto-%C3%A0-da-empresa-atual"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-19T15:16:38Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Provisão de colaborador transferido entre empresas: por que ela não aparece junto à da empresa atual

Por que a provisão de um colaborador transferido não aparece junto à da empresa atual após a transferência?

Após a transferência, as provisões ficam divididas entre as duas empresas. Os valores até a competência anterior à transferência permanecem na **empresa de origem**. A **empresa de destino** passa a contabilizar as provisões apenas a partir da competência em que a transferência foi efetivada. Por isso, o sistema não reúne os valores em uma única empresa. Esse comportamento está correto.

Exemplo: em uma transferência **sem ônus** efetivada no mês 5, o valor referente ao mês 4 permanece na empresa de origem. A partir do mês 5, as provisões são contabilizadas na empresa de destino.

### Como o tipo de ônus afeta a provisão

O sistema trata a provisão de forma diferente em cada tipo de transferência:

- **Transferência com ônus:** a empresa de origem continua responsável pela provisão acumulada até a data da transferência. A empresa de destino continua a contagem dos novos períodos.
- **Transferência sem ônus:** a empresa de destino assume toda a responsabilidade pela provisão e passa a realizar todo o provisionamento a partir da transferência.

### Como conferir se a provisão está correta

Para validar os valores, siga os passos:

**(1)** Confirme o **tipo de ônus** (com ou sem ônus) e a **competência** em que a transferência foi efetivada. A efetivação ocorre sempre no dia 1º do mês.

**(2)** Confira se o **cálculo da provisão da competência anterior** foi realizado na empresa de origem **antes** da efetivação da transferência. Por exemplo, para uma transferência no mês 11, o cálculo do mês 10 já deve estar feito. Assim, o sistema tem a base necessária para movimentar os saldos e continuar o provisionamento na empresa de destino.

**(3)** Compare os valores de cada empresa **por competência**. A empresa de origem deve apresentar as competências anteriores à transferência, e a empresa de destino, as competências a partir dela.

### Quando há divergência

Se a transferência foi efetivada com o **tipo de ônus incorreto**, exclua os cálculos das provisões e a transferência para ajustar a parte de ônus e sem ônus.

Se o colaborador aparece na empresa de destino em uma competência **anterior** à transferência, o relatório emitido provavelmente não é o padrão do sistema. Verifique se os parâmetros **"ALLRELATPROVDEC"** e **"RELATPROVDECRES"** estão preenchidos com um relatório personalizado. Nesse caso, o sistema emite o relatório personalizado no lugar do padrão.
