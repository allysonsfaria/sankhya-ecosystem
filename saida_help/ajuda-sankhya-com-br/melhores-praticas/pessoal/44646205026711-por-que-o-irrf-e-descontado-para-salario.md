---
id: "44646205026711"
titulo: "Por que o IRRF é descontado para salários abaixo de R$ 5.000,00 se a tabela de isenção não está cadastrada na referência?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646205026711-Por-que-o-IRRF-%C3%A9-descontado-para-sal%C3%A1rios-abaixo-de-R-5-000-00-se-a-tabela-de-isen%C3%A7%C3%A3o-n%C3%A3o-est%C3%A1-cadastrada-na-refer%C3%AAncia"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-18T20:32:25Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o IRRF é descontado para salários abaixo de R$ 5.000,00 se a tabela de isenção não está cadastrada na referência?

Por que o sistema desconta IRRF de salários abaixo de R$ 5.000,00 em uma referência se, na anterior, o cálculo estava correto?

O desconto indevido ocorre quando a **tabela de faixas 7542 - Isenção IRRF** não está cadastrada na referência do cálculo. A fórmula do evento de IRRF consulta essa tabela para aplicar a isenção prevista na Lei nº 15.270/2025. Sem os valores da tabela naquela referência, o sistema **não aplica a isenção** e o IRRF é descontado normalmente no holerite, com o evento **9040 - IRRF**. O cálculo estava correto na referência anterior porque a tabela só havia sido cadastrada até ela e não foi replicada para as referências seguintes.

### Como corrigir o cálculo do IRRF

Replique a tabela de isenção para as referências que estão sem valores e recalcule a folha.

**(1)** Acesse a tela **"Tabela de Faixas"** (Pessoal+ » Cadastros » Tabela de Faixas) e localize a tabela **"7542 - Isenção IRRF"**.

**(2)** Confira se existem valores cadastrados para a **referência do cálculo** com o problema e para as referências seguintes.

**(3)** Se a tabela não estiver replicada, use o botão **"Duplicar valores"** para copiar os dados da última referência cadastrada até a **última referência do ano**.

**(4)** Acesse a tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos) e **recalcule a folha** da referência afetada.

**(5)** Consulte o **"Holerite"** e confirme que o evento **9040 - IRRF** deixou de ser descontado para os salários com base inferior a R$ 5.000,00.

### O que conferir se o problema persistir

Verifique outros pontos que também impedem a aplicação da isenção.

- **Data de pagamento:** a nova regra vale para folhas com data de pagamento a partir de **01/01/2026**. Pagamentos com data até 31/12/2025 seguem a regra anterior, mesmo que a competência seja de 2026.
- **Versão do módulo:** o cálculo do IRRF 2026 está disponível a partir da versão **5.72.4** do Pessoal+. Atualize o módulo, se necessário.
