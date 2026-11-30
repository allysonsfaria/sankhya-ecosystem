---
id: "45324558465943"
titulo: "Por que o título financeiro apresenta uma conta bancária diferente da utilizada na geração do boleto e do Pix?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324558465943-Por-que-o-t%C3%ADtulo-financeiro-apresenta-uma-conta-banc%C3%A1ria-diferente-da-utilizada-na-gera%C3%A7%C3%A3o-do-boleto-e-do-Pix"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:36:06Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Por que o título financeiro apresenta uma conta bancária diferente da utilizada na geração do boleto e do Pix?

Por que o título aparece com um banco na Movimentação Financeira, mas o boleto foi emitido por outro?

Essa divergência ocorre quando a conta bancária informada na tela **"Impressão de Boletos"** é diferente da conta vinculada ao título na **"Movimentação Financeira"**.

Ao realizar a impressão, o sistema utiliza os dados da conta bancária selecionada na própria tela de impressão para gerar o boleto, como código de barras e linha digitável. Entretanto, os dados bancários registrados no título permanecem vinculados à conta originalmente informada.

Dessa forma, o boleto é gerado com os dados de um banco, enquanto o título continua apresentando os dados de outro, causando divergência entre as informações.

### Como a divergência acontece

Veja um exemplo considerando duas contas bancárias: Santander e Bradesco.

- O título está vinculado à conta bancária do **Santander** na tela **"Movimentação Financeira"**.
- Ao acessar a tela **"Impressão de Boletos"**, é informada a conta bancária do **Bradesco** na seleção dos parâmetros.
- Ao gerar o boleto, o sistema utiliza os dados bancários do **Bradesco**, conforme a conta selecionada na impressão.
- Entretanto, na tela **"Movimentação Financeira"**, o título continua apresentando a conta do **Santander**.

Nesse cenário, o código de barras e a linha digitável do boleto são gerados com os dados do Bradesco (código 237), enquanto o registro bancário do título permanece associado ao Santander.

Portanto, a divergência ocorre porque a conta utilizada para gerar o boleto não corresponde à conta bancária vinculada ao título.

### Como evitar que a divergência se repita

Habilite o parâmetro que impede a emissão do boleto em uma conta diferente da conta do título.

**(1)** Acesse a tela de parâmetros do sistema (Preferências) e localize o parâmetro **"Gerar boleto apenas para conta do financeiro? - BOLCONTAFIN"**.

**(2)** **Habilite** o parâmetro **"BOLCONTAFIN"** e salve a alteração.

**(3)** Na impressão do boleto, informe na aba **"Parâmetros Boleto"** a **mesma conta bancária do título**.

Com o parâmetro **"BOLCONTAFIN"** habilitado, o sistema só permite a impressão se a conta informada for a mesma do título. Se a conta for diferente, ele exibe a mensagem **"[CORE\_E01376] Conta bancária do título diferente da conta bancária 'XX' para gerar nosso número"**.

Com o parâmetro desabilitado, o sistema permite imprimir o boleto com contas diferentes da conta do título, e a divergência pode ocorrer.
