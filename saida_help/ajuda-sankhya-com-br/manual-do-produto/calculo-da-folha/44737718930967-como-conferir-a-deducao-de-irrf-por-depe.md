---
id: "44737718930967"
titulo: "Como conferir a dedução de IRRF por dependente no cálculo da folha"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44737718930967-Como-conferir-a-dedu%C3%A7%C3%A3o-de-IRRF-por-dependente-no-c%C3%A1lculo-da-folha"
trilha: "Manual do Produto > Pessoas+ > Folha Mensal > Cálculo da Folha"
atualizado_em: "2026-11-06T18:04:51Z"
rotulos: ["Dependentes", "eSocial", "ID: br.com.sankhya.rh.CalculoIndFolha", "Autônomo", "Férias", "Configuração Funcionários", "Cálculos", "13º Salário", "Cálculo da Folha", "Imposto de Renda", "Regras de Cálculo", "Pessoal+", "S-1210", "Folha Mensal", "IRRF", "Relatório S-5002", "Cadastro de Dependentes", "Arredondamento", "Rotinas Folha", "Resumo da Folha", "S-5002", "Dedução de Dependentes", "Imposto de Renda Retido na Fonte", "Décimo Terceiro", "Pagamento a Autônomos", "Dedução de IRRF", "Dedução por Dependente", "Elegibilidade", "Tela de Cálculo", "Acumulado do Ano", "Folha Complementar", "Valor Digitado", "Competência", "Dependente de IRRF", "Sequência do Dependente", "Conferência eSocial", "Data Inicial da Dependência", "Data Limite do IRRF", "Dia Limite", "Data de Pagamento"]
---

# Como conferir a dedução de IRRF por dependente no cálculo da folha

**Módulo:** Pessoal+
**Versão Mínima:** 5.123
**Caminho de Acesso:** Pessoal+ > Rotinas Folha > Cálculos
**ID da Tela:** br.com.sankhya.rh.CalculoIndFolha

---

### O que é e para que serve

Quando o colaborador tem dependentes que dão direito à **dedução do IRRF**, o cálculo da folha mostra **uma linha de dedução de dependentes para cada dependente elegível**. Cada linha é identificada pela **sequência** do dependente no cadastro e traz o valor que corresponde a ele.

Antes, a folha mostrava **uma única linha** com a soma da dedução de todos os dependentes, e não dava para saber quanto daquele valor vinha de cada um.

**O valor total da dedução não muda.** Ele apenas passa a ser apresentado de forma detalhada, o que deixa a informação rastreável até o dependente específico.

Este recurso é voltado aos analistas de Departamento Pessoal que calculam e conferem a folha de pagamento.

| Antes | Agora |
| --- | --- |
| Dedução de dependentes: R$ 568,77 | Dedução de dependentes, sequência 1: R$ 189,59 |
|  | Dedução de dependentes, sequência 2: R$ 189,59 |
|  | Dedução de dependentes, sequência 3: R$ 189,59 |
| **Total: R$ 568,77** | **Total: R$ 568,77** |

Os valores acima são apenas um exemplo. Os valores reais seguem a tabela do IRRF vigente.

#### Entenda os termos

- **IRRF:** Imposto de Renda Retido na Fonte. É o imposto que a empresa desconta do salário do colaborador e repassa ao governo. Cada dependente declarado dá direito a uma dedução, que diminui a base sobre a qual o imposto é calculado.
- **Dependente elegível:** dependente que, pela regra do cadastro, dá direito à dedução do IRRF no mês da data de pagamento da folha.
- **Sequência:** número que identifica o dependente no cadastro do colaborador.
- **Competência:** mês de referência da folha, por exemplo, setembro de 2026. A elegibilidade dos dependentes não segue a competência, e sim o mês da data de pagamento.

### Antes de começar

- **Não é preciso configurar nada**. A divisão por dependente acontece sozinha a cada novo cálculo.
- Vale o cadastro de dependentes que já existe, com a mesma regra de elegibilidade. Consulte [Cadastro de Dependentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/41686771632791).

### Jornada de Uso

#### Conferir as linhas por dependente no cálculo

1. Escolha um colaborador que tenha **mais de um dependente** marcado para dedução de IRRF.
2. Acesse a tela **Cálculos** (Pessoal+ > Rotinas Folha) e calcule a folha da competência desejada.
3. Abra o cálculo desse colaborador e localize a **dedução de dependentes**.
4. Confira que há **uma linha para cada dependente elegível**, identificada pela sequência.
5. Some os valores das linhas. O resultado deve ser igual ao total da dedução que a folha apurava antes.
6. Abra o **Resumo da folha** e confirme que a dedução aparece **agrupada em uma única linha**, com o mesmo total.

#### Em quais cálculos vale

A divisão por dependente acontece em todo cálculo que apure a dedução de IRRF de dependentes:

- folha mensal;
- férias;
- 13º salário;
- pagamento a autônomos.

Quando o mesmo colaborador tem cálculos de tipos diferentes na mesma competência, por exemplo, folha mensal e férias, cada tipo gera as suas próprias linhas por dependente, **sem misturar os valores**.

Quando o colaborador não tem dependente elegível, nenhuma linha de dedução de dependentes é gerada.

#### Quais dependentes entram na dedução

O sistema avalia os dependentes pela **data de pagamento** da folha, e não pela competência. Para cada dependente marcado como **Dependente de IRRF**, o cálculo considera:

- **Data Inicial da Dependência:** o sistema confere, pela data de pagamento, se a dependência já estava em vigor.
- **Data limite do IRRF:** depois dessa data, o dependente deixa de ser considerado.
- **Dia limite para considerar dependentes no imposto de renda:** definido na Regra de Cálculo. O sistema monta uma data com esse dia e o mês e o ano da data de pagamento. Consulte [Configuração das Regras de Cálculos](https://ajuda.sankhya.com.br/hc/pt-br/articles/39936375428503).

Exemplo: a folha da competência 08/2026 é paga em 04/09/2026. O sistema avalia os dependentes pelo mês 09/2026. Um dependente com **Data Inicial da Dependência** em 01/09/2026 entra na dedução dessa folha, mesmo que a competência seja agosto.

Os dados do dependente ficam na tela **Configuração Funcionários**, aba **Dependentes**. Consulte [Configuração Funcionários](https://ajuda.sankhya.com.br/hc/pt-br/articles/21069685487639).

#### Como o valor é dividido entre os dependentes

- O valor total da dedução é **dividido igualmente** entre os dependentes elegíveis.
- Os valores são arredondados em centavos. Se sobrar ou faltar algum centavo na divisão, a diferença fica **no último dependente**, para que a soma das linhas seja sempre **exatamente igual** ao total.

Exemplo: dedução total de R$ 100,00 para 3 dependentes.

| Dependente | Valor |
| --- | --- |
| 1º | R$ 33,33 |
| 2º | R$ 33,33 |
| 3º | R$ 33,34 |
| **Total** | **R$ 100,00** |

#### Como fica nas telas

| Onde | O que você vê |
| --- | --- |
| **Tela de cálculo do colaborador** | A linha de dedução de dependentes aparece **uma vez para cada dependente elegível**. |
| **Resumo da folha** | A dedução continua **agrupada em uma única linha**, somando os valores e os índices, como já acontecia. |
| **Acumulado do ano** | A dedução de dependentes passa a ser acumulada **por dependente**, também identificada pela sequência. |

#### Conferir os valores com o eSocial

A conferência entre os valores da folha e os valores do eSocial **soma todas as linhas** de dedução de dependentes antes de comparar. Assim, não aparece diferença só porque a dedução agora está dividida em várias linhas.

Para fazer essa conferência, use o **Relatório S-5002**. Consulte [Relatório S-5002 (IRRF por trabalhador)](https://ajuda.sankhya.com.br/hc/pt-br/articles/43192710620567).

#### Dependentes no S-1210

Hoje, o evento **S-1210** não usa as linhas de dedução calculadas na folha. Ao gerar o evento, o sistema lê o **cadastro atual** dos dependentes e aplica a mesma regra do mês da data de pagamento.

Por isso, se o cadastro de dependentes mudar entre o cálculo da folha e a geração do S-1210, os dois podem considerar dependentes diferentes.

Exemplo: a folha da competência 08/2026, paga em 04/09/2026, é calculada com 2 dependentes. Antes da geração do S-1210, um terceiro dependente é incluído com **Data Inicial da Dependência** em 01/09/2026. O S-1210 desse pagamento leva os 3 dependentes, e o **Relatório S-5002** mostra diferença na dedução de dependentes.

Se o dependente não deve ser considerado nesse pagamento:

1. Na tela **Configuração Funcionários**, aba **Dependentes**, altere a **Data Inicial da Dependência** para um mês posterior ao da data de pagamento.
2. Retifique o evento **S-1210** do pagamento.
3. No **Relatório S-5002**, clique em **Reprocessar Consolidação**.

### Pontos de Atenção

- **O que continua igual:**
  - a regra que define **quem é dependente elegível** para o IRRF. O que muda é apenas como o valor já apurado é apresentado;
  - o **valor total** da dedução e o **valor do imposto** do colaborador;
  - o envio e a retificação do evento **S-1210** ao eSocial, que continuam exatamente como antes. A mudança fica restrita ao cálculo e à apresentação da folha por um período de observação. Em uma etapa seguinte, o envio ao eSocial passará a identificar cada dependente com a dedução calculada na folha.
- **Cadastro alterado depois do cálculo.** O S-1210 lê o cadastro atual dos dependentes. Um dependente incluído ou alterado depois do cálculo pode aparecer no S-1210 e não na folha. Consulte a seção **Dependentes no S-1210**.
- **Valores digitados manualmente.** Se o valor da dedução de dependentes foi digitado diretamente na folha, ele **não é dividido** por dependente. Apenas o valor calculado pelo sistema é dividido.
- **Folha complementar.** Na folha complementar, o sistema compara o valor recalculado com o valor da folha original e mantém o maior, para que as bases fiquem corretas. Essa comparação usa a **soma das linhas** por dependente da folha original.
- **Proteção do cálculo.** Se o sistema encontrar divergência entre a quantidade de dependentes elegíveis e o que foi calculado, ele **mantém a linha única**, como era antes. Nada é perdido, e o valor do imposto permanece o mesmo.
- **Mudanças no cadastro depois do cálculo.** As linhas por dependente das folhas já calculadas **não são alteradas** se, depois, um dependente for incluído, excluído ou deixar de ser elegível. Se um dependente for removido do cadastro, a linha dele continua disponível para consulta na folha já calculada.
- **Folhas calculadas antes desta mudança.** Os cálculos feitos antes de a dedução passar a ser dividida por dependente continuam como estavam, com a linha única.

### Perguntas frequentes

**O imposto do colaborador vai mudar?**

Não. O valor total da dedução e o valor do imposto continuam os mesmos.

**Preciso cadastrar ou ajustar algo nos dependentes?**

Não. Vale o cadastro de dependentes que já existe, com a mesma regra de elegibilidade.

**O que acontece se o colaborador não tem dependente elegível?**

Nenhuma linha de dedução de dependentes é gerada na folha.

**O eSocial vai receber informação diferente?**

Não nesta entrega. O envio do S-1210 segue exatamente como antes.

**Preciso recalcular folhas antigas?**

Não. Folhas já calculadas permanecem como estão. O novo formato vale para os novos cálculos.

**Por que a tela de cálculo mostra várias linhas e o Resumo da folha mostra uma só?**

A tela de cálculo mostra o detalhe por dependente. O Resumo da folha agrupa tudo, como sempre fez.

**Como confiro se os valores da folha batem com o eSocial?**

Use o **Relatório S-5002**. A conferência soma todas as linhas de dedução de dependentes antes de comparar.

**Por que um dependente com início no mês seguinte à competência entrou na folha?**

Porque o sistema avalia os dependentes pelo mês da data de pagamento, e não pela competência. Uma folha de agosto paga em setembro considera os dependentes com início em setembro.

**Por que o S-1210 tem um dependente que não aparece no cálculo da folha?**

O S-1210 lê o cadastro atual dos dependentes na geração do evento. Se o dependente foi incluído ou alterado depois do cálculo, ele pode entrar só no S-1210. Se ele não deve ser considerado nesse pagamento, altere a **Data Inicial da Dependência** para um mês posterior ao da data de pagamento, retifique o S-1210 e reprocesse a consolidação do Relatório S-5002.
