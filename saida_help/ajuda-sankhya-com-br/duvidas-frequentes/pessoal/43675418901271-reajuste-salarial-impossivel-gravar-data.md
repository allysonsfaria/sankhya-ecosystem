---
id: "43675418901271"
titulo: "Reajuste Salarial - Impossível gravar data de alteração posterior à competência de efeito com folha calculada"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43675418901271-Reajuste-Salarial-Imposs%C3%ADvel-gravar-data-de-altera%C3%A7%C3%A3o-posterior-%C3%A0-compet%C3%AAncia-de-efeito-com-folha-calculada"
trilha: "Dúvidas Frequentes > Pessoal+"
atualizado_em: "2026-11-26T13:37:40Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Reajuste Salarial - Impossível gravar data de alteração posterior à competência de efeito com folha calculada

**MENSAGEM**

Impossível gravar data de alteração posterior à competência de efeito com folha calculada.

Na alteração salarial por promoção, o sistema também pode exibir a mensagem: "Existem folhas de pagamento para o respectivo funcionário na referência ou posterior da data de alteração definida, há a necessidade de exclusão das folhas para concluir as alterações."

**SITUAÇÃO**

Ao tentar lançar um reajuste salarial retroativo, por exemplo, com vigência em 01/06, o sistema impede o salvamento da alteração salarial quando já existe folha mensal ou rescisão calculada para a competência de efeito ou para competências posteriores. Isso ocorre, por exemplo, quando a folha do mês seguinte já foi processada.

**SOLUÇÃO**

Para realizar o reajuste salarial quando já existe folha calculada para a competência de efeito ou posteriores, siga o passo a passo abaixo:

**(1)** Acesse a tela **"Folha de Pagamento"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas)

**(2)** Exclua as folhas já calculadas para as competências a partir da data de vigência do reajuste.

**(3)** Realize o lançamento do reajuste salarial na tela **"Reajuste Salarial"** (Pessoal+ » Rotinas Folha » Reajuste Salarial).

**(4)** Recalcule as folhas das competências excluídas, garantindo que o novo salário seja considerado.

**(5)** Após o ajuste, gere e envie novamente o evento **"S-2206"** ao eSocial, certificando-se de que a data de vigência informada seja a correta.

**Observação:** É necessário calcular a folha de dissídio para apurar e pagar as diferenças salariais retroativas referentes ao período entre a data-base e a referência em que o reajuste foi aplicado.

**CAUSA**

O sistema bloqueia o lançamento de alterações salariais retroativas quando já existem folhas calculadas para a competência de efeito ou posteriores, para evitar inconsistências nos cálculos e divergências de informações enviadas ao eSocial. Isso ocorre porque, ao calcular a folha, o sistema grava o histórico salarial do colaborador. Para salvar a alteração em uma referência anterior, é necessário excluir os cálculos. Isso garante que o histórico salarial e os eventos enviados estejam alinhados com a folha processada, evitando retrabalho e possíveis advertências no eSocial.
