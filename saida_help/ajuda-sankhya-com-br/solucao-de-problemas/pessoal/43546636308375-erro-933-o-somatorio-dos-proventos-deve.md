---
id: "43546636308375"
titulo: "Erro 933 - O somatório dos Proventos deve ser maior ou igual ao somatório dos Descontos no Demonstrativo de Pagamento"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43546636308375-Erro-933-O-somat%C3%B3rio-dos-Proventos-deve-ser-maior-ou-igual-ao-somat%C3%B3rio-dos-Descontos-no-Demonstrativo-de-Pagamento"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-04T22:16:53Z"
rotulos: ["Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS", "KCS OUT_26"]
---

# Erro 933 - O somatório dos Proventos deve ser maior ou igual ao somatório dos Descontos no Demonstrativo de Pagamento

**MENSAGEM**

[933] O somatório dos Proventos deve ser maior ou igual ao somatório dos Descontos no Demonstrativo de Pagamento

**SITUAÇÃO**

O erro 933 ocorre quando, ao processar a folha de pagamento ou enviar informações ao eSocial, o sistema identifica que o total dos proventos (valores a receber, como salários, adicionais, etc.) é menor do que o total dos descontos (valores a pagar, como INSS, IRRF, pensão, etc.) no demonstrativo de pagamento do colaborador. Isso faz com que a remuneração líquida fique negativa, o que não é permitido pelas regras do eSocial e da legislação trabalhista.

**Por que isso acontece?**

- Algum evento de provento não está sendo considerado corretamente no eSocial.
- Algum evento de desconto está sendo considerado indevidamente.
- A soma de dois ou mais eventos resulta em diferença negativa.
- Eventos de provento não estão marcados para compõem eSocial.
- Evento de ressarcimento (por exemplo, de férias) sem a marcação **"Compõe eSocial"** e sem as configurações de incidência necessárias, o que gera diferença no demonstrativo.
- A rescisão complementar não possui valores de proventos e apresenta apenas descontos, o que impede o envio do evento S-2299 (desligamento) ou S-1200 (Remuneração).

**SOLUÇÃO**

**(1)** Acesse o cálculo da folha do colaborador na tela **"Gerenciador de Folhas"** (Pessoal+ » Rotinas Folha » Gerenciador de Folhas) e confira se existe algum evento com valor que justifique a diferença entre proventos e descontos.

**(2)** Verifique se a soma de dois ou mais eventos resulta no valor da diferença apresentada, caso não localize a divergência em um único item.

**(3)** Analise evento por evento, conferindo valores, incidências e se estão corretamente classificados como provento ou desconto. Para isso acesse a tela **"Eventos"** (Pessoal+ » Cadastros » Eventos)

- Localize cada evento utilizado no calculo do colaborador.
- Na aba **"Propriedades"**, confira se a opção **"Compõe eSocial"** está marcada para todos os eventos de provento e descontos que devem ser considerados.
- Confira também os **eventos de ressarcimento** (como o ressarcimento de férias): eles precisam ter a opção **"Compõe eSocial"** marcada e as **incidências necessárias configuradas**. Sem essa configuração, o valor não é considerado e surge a diferença que gera o erro 933.
- Caso algum evento de provento e/ou desconto seja ajustado no processo de avaliação e enviar o S-1010 para o evento ajustado dentro do e-social.

**(4)** Recalcule a folha quando houver ajuste no evento nas abas Avançado e Bases de cálculo

- Após ajustar os eventos, recalcule a folha de pagamento do colaborador.
- Verifique se o erro persiste.

**(5)** Gere novamente o evento S-1200 ou S-2299 e envie ao eSocial. Se o evento não for gerado novamente após os ajustes, **bloqueie e libere a folha do colaborador** no **"Gerenciador de Folhas"** e gere outra vez. Caso o erro persista, revise a tabela de rubricas no portal do eSocial e, se necessário, envie uma retificação do evento S-1010 para corrigir a natureza da rubrica.

**Erro no envio do evento S-2299 (desligamento) com rescisão complementar**

Se o erro ocorrer no envio do evento **S-2299**, verifique se esta sendo enviado somente a rescisão ou a rescisão e uma **rescisão complementar**. Pois se existir uma rescisão complementar e a mesma não possui valores de proventos e apresenta **apenas descontos**, o valor fica negativo e o evento S-2299 **não é enviado** ao eSocial.

Para corrigir, **lance um evento de provento na folha que apresenta somente desconto**, de modo que o cálculo fique **zerado, sem saldo negativo**. Depois, envie novamente o evento S-2299.

**Resumo dos Pontos de Atenção**

- O total de proventos deve ser sempre maior ou igual ao total de descontos.
- Todos os eventos de provento precisam estar configurados para compor o eSocial.
- Analise evento por evento para identificar possíveis inconsistências.
- Manter a integridade dos dados evita rejeições e problemas legais.
