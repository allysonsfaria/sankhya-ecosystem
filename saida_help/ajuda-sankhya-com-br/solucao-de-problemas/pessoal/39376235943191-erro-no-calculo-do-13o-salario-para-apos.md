---
id: "39376235943191"
titulo: "Erro no cálculo do 13º salário para aposentado por invalidez"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/39376235943191-Erro-no-c%C3%A1lculo-do-13%C2%BA-sal%C3%A1rio-para-aposentado-por-invalidez"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-28T09:25:43Z"
rotulos: ["Configuração", "Folha de Pagamento", "13º Salário", "Erro", "Artigo criado KCS", "Artigo atualizado KCS", "Sankhya RH - KCS", "Aposentadoria por Invalidez"]
---

# Erro no cálculo do 13º salário para aposentado por invalidez

**MENSAGEM**

O sistema calculou indevidamente o 13º salário para colaborador que se encontra aposentado por invalidez.

**SITUAÇÃO**

Ao processar a folha de 13º Salário, o sistema realizou o cálculo para um funcionário que possui afastamento por aposentadoria por invalidez, situação na qual não deveria haver direito ao benefício. O mesmo comportamento pode ocorrer com **licença não remunerada**.

**SOLUÇÃO**

Para corrigir esta situação, siga os passos abaixo:

**(1)** Acesse a tela **"Código de Afastamento"** (Pessoal+ » Cadastros » Código de Afastamento).

**(2)** Localize a causa de afastamento **"Aposentadoria por Invalidez"**.

**(3)** Desmarque a opção **"Direito ao Décimo Terceiro"** para esta causa de afastamento.

**(4)** Repita o procedimento para **todas as causas de afastamento de aposentadoria**. Caso existam outras causas de afastamento similares (como **"Licença Sem Remuneração - RAIS"** ou licença não remunerada), verifique e desmarque **"Direito ao Décimo Terceiro"** também para estas causas, se aplicável.

**(5)** **Exclua** a **"Folha de 13º Salário"** que foi calculada indevidamente e **calcule-a novamente**.

**(6)** Verifique se nenhum valor foi calculado para o colaborador aposentado por invalidez, inclusive médias indevidas, conforme esperado.

**Importante:** se o sistema continuar calculando o 13º salário mesmo com a opção **"Direito ao Décimo Terceiro"** desmarcada, verifique o cadastro da ocorrência do afastamento **"Ocorrências"** (Pessoal+ » Rotinas Folha » Ocorrências):

- Confirme se os códigos de afastamento de **"Causa de Afastamento"**, de **"FGTS"** e de **"RAIS"** estão criados e **vinculados ao cadastro da ocorrência**, ou seja, se os campos **"Descrição Causa"**, **"Descrição FGTS"** e **"Descrição RAIS"** estão preenchidos. Em um caso real, a ocorrência **611 (Aposentadoria por Invalidez)** estava com esses três campos em branco e a ocorrência **09 (Licença não Remunerada)** também permitia o cálculo indevido do 13º salário.
- Caso não existam, crie os códigos na tela **"Código de Afastamento"** com a opção **"Direito ao Décimo Terceiro"** desmarcada e vincule-os ao cadastro da ocorrência.
- Depois do ajuste, **exclua a folha de 13º salário e calcule-a novamente**. O colaborador deve ficar sem direito a nenhum avo e sem valores calculados.

**Observação:** Em versões mais recentes do sistema (a partir da versão 5.79.2), este comportamento já foi corrigido automaticamente. Caso o problema persista após a atualização, verifique as configurações das causas de afastamento.

**CAUSA**

O erro ocorre porque a causa de afastamento configurada para **"Aposentadoria por Invalidez"** estava com a opção **"Direito ao Décimo Terceiro"** marcada indevidamente. Esta configuração faz com que o sistema entenda que o colaborador afastado por esta causa ainda possui direito ao recebimento do 13º salário, quando na verdade não deveria.

Ao desmarcar esta opção, o sistema passa a reconhecer corretamente que colaboradores nesta situação de afastamento não têm direito ao benefício, impedindo o cálculo indevido.

O problema também ocorre quando os códigos de afastamento de **"Causa de Afastamento"**, de **"FGTS"** e de **"RAIS"** não estão criados nem vinculados ao cadastro da ocorrência. Sem esse vínculo, o sistema não aplica a configuração de **"Direito ao Décimo Terceiro"** desmarcada e continua calculando os avos de 13º salário.
