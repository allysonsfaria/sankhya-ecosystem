---
id: "44822745680151"
titulo: "Por que o Valor Sistema do S-5012 não reconhece mensalidades de plano de saúde?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44822745680151-Por-que-o-Valor-Sistema-do-S-5012-n%C3%A3o-reconhece-mensalidades-de-plano-de-sa%C3%BAde"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-10T15:44:21Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o Valor Sistema do S-5012 não reconhece mensalidades de plano de saúde?

Por que o Valor Sistema do S-5012 não considera as mensalidades do plano de saúde e diverge do Valor eSocial?

O **Valor Sistema** da tela **"S-5012 - Conferência Individualizada: Plano de Saúde e Reembolsos"** Pessoal+ » Consultas » S-5012 – Informações do IRRF consolidadas por contribuinte pode não somar as mensalidades de plano de saúde, mesmo com o plano, os beneficiários e o **S-1210** corretos. Nesse caso, o **Valor eSocial** aparece maior que o **Valor Sistema**, e a diferença coincide com as mensalidades descontadas em folha.

A causa pode estar na **natureza da rubrica** dos eventos de desconto do plano. Se os eventos de mensalidade (titular, dependente e odonto) estiverem com uma natureza diferente de **9219**, o sistema não os reconhece como plano de saúde e não os soma no **Valor Sistema**. Isso ocorre mesmo que o IRRF total esteja correto e que os **S-1210** tenham sido aceitos pelo eSocial.

### Como identificar a divergência

Compare a diferença com as mensalidades descontadas em folha.

Se o valor da diferença for igual à soma das mensalidades descontadas na competência, o problema está na configuração dos eventos. Considere esta hipótese quando:

- O **Valor eSocial** confere com os **S-1210** transmitidos e aceitos.
- O reprocessamento da consolidação não altera o resultado.
- O **Valor Sistema** mostra apenas valores que não são mensalidade, como coparticipação.

### Como corrigir a natureza da rubrica

Ajuste a natureza dos eventos e reenvie a tabela de rubricas ao eSocial.

**(1)** Acesse a tela **"Eventos"** (Pessoal+ » Cadastros » Eventos) e localize os eventos de mensalidade do plano de saúde, como titular, dependente e odonto.

**(2)** Confira o campo da **natureza da rubrica** de cada evento. Os descontos de plano de saúde devem ter a natureza **9219**. Se estiver com outro código (por exemplo, **9912**), altere para **9219**.

![Imagem 1: (2) Confira o campo da natureza da rubrica de cada evento. Os descontos de plano de saúde devem ter a natureza 9219 .…](https://ajuda.sankhya.com.br/hc/article_attachments/44919174268951)

**(3)** Confirme que o **Código de Incidência de IRRF** dos eventos está como **67**.

![Imagem 2: (3) Confirme que o Código de Incidência de IRRF dos eventos está como 67 .](https://ajuda.sankhya.com.br/hc/article_attachments/44919179900311)

**(4)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), gere o evento **S-1010** dos eventos alterados e envie-o ao eSocial.

**(5)** Aguarde a **recepção com sucesso** do **S-1010**.

**(6)** Consulte novamente a tela **"S-5012"** da competência e confirme que o **Valor Sistema** agora considera as mensalidades e que a diferença foi corrigida.

###
