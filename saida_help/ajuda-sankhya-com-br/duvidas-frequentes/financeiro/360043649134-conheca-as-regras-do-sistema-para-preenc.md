---
id: "360043649134"
titulo: "Conheça as regras do sistema para preenchimento da informação 'Conta Bancária' da aba 'Financeiro' das centrais"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/360043649134-Conhe%C3%A7a-as-regras-do-sistema-para-preenchimento-da-informa%C3%A7%C3%A3o-Conta-Banc%C3%A1ria-da-aba-Financeiro-das-centrais"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-25T17:13:17Z"
rotulos: ["#PUBLIFER", "Configuração", "Contas", "Parceiro", "Preferências", "Financeiro", "Tipo de Negociação: Verifique banco e conta", "Parceiros: Verifique conta bancária empresa", "Preferências: Confira conta padrão", "Artigo atualizado KCS", "Financeiro - KCS"]
---

# Conheça as regras do sistema para preenchimento da informação 'Conta Bancária' da aba 'Financeiro' das centrais

O sistema preenche automaticamente a conta bancária no título financeiro seguindo uma hierarquia de validação. A busca ocorre na seguinte sequência:

- **Tipo de negociação:** Verifica primeiro se há uma conta vinculada diretamente ao tipo de negociação utilizado no lançamento.
- **Conta padrão para financeiro - CONTAPADRAOFIN:** Caso o tipo de negociação não possua conta definida, consulta o valor configurado neste parâmetro (em Configurações » Avançado » Preferências).
- **Cadastro do parceiro:** Se o parâmetro estiver vazio, a busca segue para a conta bancária informada no cadastro do parceiro do título.
- **Banco do tipo de negociação:** Não havendo definição no parceiro, verifica o banco vinculado ao tipo de negociação que possua uma conta padrão configurada para emissão.
- **Conta exclusiva da empresa:** Por fim, busca uma conta marcada como exclusiva da empresa vinculada à movimentação.

Caso nenhum desses critérios seja atendido, o campo da conta bancária no lançamento permanece em branco.

Acompanhe abaixo como verificar e configurar cada uma dessas etapas no sistema:

**(1)** Verifique se existe conta bancária vinculada na aba parcelas do tipo de negociação utilizado:

- Tela [**"Tipos de Negociação"**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045109173) (Comercial » Arquivo » Cadastros » Tipo de Negociação), aba **Parcelas**:

  - Campo **"Banco"**
  - Campo **"Conta Bancária"**

![Imagem 1: Campo "Conta Bancária"](https://ajuda.sankhya.com.br/hc/article_attachments/14556449271319)

Caso as informações acima não estejam preenchidas, siga para a próxima análise:

**(2)** Tela **"Preferências"** (Configurações » Avançado » Preferências):

- Chave **"CONTAPADRAOFIN"**

![Imagem 2: Chave "CONTAPADRAOFIN"](https://ajuda.sankhya.com.br/hc/article_attachments/12299566695703)

Caso a informação acima não esteja preenchida, siga para a próxima análise:

**(3)** Tela **"Parceiros"** (Configurações » Cadastros » Parceiros), aba **Identificação**:

- Campo **"Conta bancária empresa"**

Caso a informação acima não esteja preenchida, siga para a próxima análise:

**(4)** Verifique se existe **"Banco"** vinculado na aba parcelas do tipo de negociação.
Em caso positivo, verifique na tela [**"Contas"**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045115113) se existe alguma conta vinculada para esse banco marcada como **"Conta padrão para emissão"**. Quando existir mais de uma conta nessa situação, para esse banco, será utilizada a de menor código, preferindo a conta que seja exclusiva da empresa, mas aceitando contas não exclusivas.

**OBSERVAÇÃO:**

**(2)** Se a conta estiver marcada para emitir boleto (Configurações » Cadastros » Bancários » Contas, aba **"Boleto(s)/Duplicatas"**, campo **"Emite"** = Sim), o sistema só aplica essa regra quando o campo **"Imprimir boleto/duplicata?"** do tipo de negociação estiver como **Manual** ou **Na confirmação**.

**(2)** Se o campo estiver como **Proibido**, a conta deve estar com o campo **"Emite"** desmarcado.

**(5)** Se a conta não for preenchida pelos requisitos acima o sistema verifica na tela **"Contas"** se existe alguma conta marcada como **"Exclusiva da empresa"** e vinculada para a respectiva empresa do lançamento.

**(6)** Se nenhuma das opções acima atender o preenchimento, o financeiro da nota não terá informações bancárias.
