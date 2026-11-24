---
id: "43546443117079"
titulo: "Erro no saldo de férias com faltas na requisição e cálculo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43546443117079-Erro-no-saldo-de-f%C3%A9rias-com-faltas-na-requisi%C3%A7%C3%A3o-e-c%C3%A1lculo"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-19T17:34:28Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Erro no saldo de férias com faltas na requisição e cálculo

**MENSAGEM**

O saldo de férias apresentado na requisição ou no cálculo não está considerando corretamente as faltas injustificadas do período aquisitivo, resultando em divergência no número de dias de férias a que o colaborador tem direito.

**SITUAÇÃO**

Ao realizar a requisição ou o cálculo de férias para um colaborador que possui faltas injustificadas registradas no período aquisitivo, o sistema não reduz corretamente o saldo de dias de férias conforme determina o artigo 130 da CLT. Em alguns casos, o sistema pode não gerar o demonstrativo correto, não permitir a quitação do período ou apresentar inconsistências no recibo de férias.

**SOLUÇÃO**

Siga o passo a passo para corrigir o erro no saldo de férias com faltas:

1. **(1)**  Acesse a tela **"Faltas"** (Pessoal+ » Rotinas Folha » Faltas) e confira se todas as faltas injustificadas do colaborador estão devidamente lançadas no período aquisitivo correspondente.
2. **(2)**  Verifique se o evento de falta utilizado está corretamente parametrizado para descontar dias de férias, conforme o artigo 130 da CLT. O evento padrão é o **"Evento 228 – Art. 130"**.
3. **(3)**  Confira a tabela de direito de férias conforme a quantidade de faltas injustificadas:

   | Faltas Injustificadas no Período Aquisitivo | Dias de Férias a que o Empregado tem Direito |
   | --- | --- |
   | De 0 a 5 faltas | 30 dias |
   | De 6 a 14 faltas | 24 dias |
   | De 15 a 23 faltas | 18 dias |
   | De 24 a 32 faltas | 12 dias |
   | Acima de 32 faltas | Perde o direito às férias |
4. **(4)**  Se o colaborador perdeu o direito às férias por excesso de faltas, realize manualmente a quitação do período aquisitivo na tela **"Cálculo Individual de Férias"** (Pessoal+ » Rotinas Folha » Cálculos), informando o período a ser quitado.
5. **(5)**  Prossiga com o cálculo normalmente. O sistema irá gerar o demonstrativo **"Quitação de Férias por Falta"**, zerando o cálculo caso o direito tenha sido perdido.
6. **(6)**  Caso o saldo de férias ainda esteja incorreto, revise os lançamentos de faltas e, se necessário, exclua e recalcule as férias para garantir que o sistema reconheça as faltas no período correto.

Observação: O sistema não realiza automaticamente a quitação de períodos de férias perdidos por faltas. É necessário efetuar o cálculo manualmente para registrar a quitação.

**CAUSA**

O erro ocorre quando as faltas injustificadas não são corretamente lançadas ou parametrizadas no sistema, ou quando o evento de falta não está vinculado ao desconto de férias conforme o artigo 130 da CLT. Isso impede que o sistema faça a dedução automática dos dias de direito de férias, gerando divergências no saldo apresentado na requisição e no cálculo.
