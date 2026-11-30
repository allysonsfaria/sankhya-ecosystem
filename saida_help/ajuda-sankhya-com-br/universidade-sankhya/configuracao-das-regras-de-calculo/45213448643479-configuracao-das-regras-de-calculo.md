---
id: "45213448643479"
titulo: "Configuração das Regras de Cálculo"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45213448643479-Configura%C3%A7%C3%A3o-das-Regras-de-C%C3%A1lculo"
trilha: "Universidade Sankhya > Jornada Pessoas+ > Configuração das Regras de Cálculo"
atualizado_em: "2026-11-26T02:18:49Z"
---

# Configuração das Regras de Cálculo

A **Regra de Cálculo** reúne as configurações que definem como o sistema processa a Folha de Pagamento. Nesta tela são configuradas as informações que refletem sobre os cálculos descritos pelas Regras sindicais e pela CLT, além dos eventos advindos da cultura interna de cada empresa.

#### 1. Criar a regra de cálculo

1. Acesse a tela **Regras de Cálculo** (Pessoal+ > Cadastros).
2. Clique em **+ Adicionar Nova Regra**.
3. Preencha:

- **Código:** gerado automaticamente pelo sistema. Não pode ser alterado.
- **Descrição:** nome da regra.
- **Responsável:** responsável pela regra.

#### 2. Configurar a base da folha (Propriedades > Geral)

Defina os critérios gerais utilizados na folha mensal, em férias, 13º salário, rescisões, provisões, reajustes sindicais e folha complementar, conforme sua empresa.

- **Tipo de Mês**: (**Comercial (30 Dias):** todos os meses são tratados com 30 dias. **Real (28, 29, 30 e 31):** considera a quantidade de dias do calendário.)
- Calcula resíduo de admissões em meses que não possuem 30 dias: (Marcada: no mês da admissão, o salário é dividido pela quantidade de dias do mês (28, 29 ou 31). Desmarcada: o salário é dividido por 30.)
- Calcula resíduo de rescisão em meses que não possuem 30 dias: (Marcada: no mês da rescisão, o saldo de salário é dividido pela quantidade de dias do mês (28, 29 ou 31). Desmarcada: o saldo de salário é dividido por 30, exceto no desligamento no último dia de um mês de 31 dias.)
- Calcula resíduo de afastamento em meses que não possuem 30 dias:(Marcada: nos meses com afastamento, o salário é dividido pela quantidade de dias do mês. Desmarcada: o salário é dividido por 30. Quando o colaborador fica afastado o mês inteiro, sem nenhum dia trabalhado na referência, o sistema usa a quantidade de dias do mês mesmo com a opção desmarcada.)
- Calcula resíduo de férias em meses que não possuem 30 dias: (Marcada: nos meses com férias, o saldo de salário é calculado sobre a quantidade de dias do mês. Desmarcada: o saldo de salário é calculado sobre 30 dias.)
- Considera 30 dias em Fevereiro: (Trata fevereiro sempre com 30 dias. Quando marcada, prevalece sobre as opções de dias reais acima.)
- Quantidade de semanas no mês: (Quantidade de semanas utilizada no cálculo do DSR e em outras rotinas.)

**Regra aplicada:** as opções de resíduo e **Considera 30 dias em Fevereiro** só ficam habilitadas quando o **Tipo de Mês** é **Comercial**. Ao alterar o Tipo de Mês, o sistema desmarca essas opções.

**Valores e arredondamentos**

- **Centavos nos Valores** (Define se os cálculos consideram centavos.)
- **Arredondamento do Salário Líquido**(**0** = sem arredondamento (mantém os centavos exatos e **1** = com arredondamento (ajuste para valor inteiro conforme o tipo de arredondamento)
- **Tipo de Arredondamento:** (**Arredondar para Maior:** o líquido é arredondado para cima (exemplo: R$ 100,99 → R$ 101,00). **Arredondar para Menor:** o líquido é arredondado para baixo (exemplo: R$ 100,99 → R$ 100,00.)
- **Projetar 13° salário até dezembro:**  (Considera os avos até dezembro no pagamento da primeira parcela.)
- **Excluir os admitidos no ano da projeção do 13º salário:** (Exibida somente quando a projeção está marcada. Quando marcada, os admitidos no próprio ano não têm os meses futuros projetados, e a primeira parcela considera apenas os avos já adquiridos.)
- **Dia limite para considerar dependentes no imposto de renda:** ( O sistema monta uma data com esse dia e o mês e ano da data de pagamento. O dependente é considerado quando a data limite dele é maior ou igual a essa data. Exemplo: dia 20 e pagamento em 07/04/2026 → data 20/04/2026. Com 0, 1, 30 ou 31, o sistema considera o mês completo.)
- **Dia limite para considerar dependentes no salário família:** (Mesma lógica, aplicada ao salário-família.)
- **Mês da Data Base**: ( Mês de referência dos reajustes da convenção ou acordo coletivo.)
- **Quantidade de Horas Semanais CCT** (Jornada semanal prevista na convenção coletiva.)
- **Prazo máximo (em dias) do período de experiência** (Limite do contrato de experiência utilizado pela empresa.)
- **Considera as Faltas p/Desconto de DSR (Sempre Considera:** as faltas injustificadas descontam o DSR, conforme a configuração de DSR da tabela de faltas. **Nunca Considera:** as faltas não descontam o DSR.)
- **Divisor para Saldo de Salário Conforme Homolognet** (Utiliza a metodologia do Homolognet no cálculo do saldo de salário na rescisão.)
- **Reajuste Sindical Proporcional ao Tempo de Serviço (**Marcada: o reajuste é proporcional aos meses trabalhados após a data base. Desmarcada: o reajuste é integral.)
- **Considerar mês admissão independente dos dias trabalhados.** (Inclui o mês de admissão no cálculo do reajuste proporcional. Fica habilitada somente quando o reajuste proporcional está marcado.)

#### 3. Configurar férias (Propriedades > Férias)

O campo **Férias Coletivas** deverá ser preenchido caso a empresa adote essa modalidade de concessão de férias aos seus colaboradores.

- **Mantém Períodos Aquisitivos em Férias Coletivas:** (Marcada, o período aquisitivo é mantido ou ajustado conforme o saldo do colaborador. Se ele não tiver saldo suficiente para as férias coletivas, o período é mantido e, após usar os dias restantes, um novo período começa na data das férias coletivas. Se tiver saldo suficiente, o período atual é encerrado e uma nova contagem começa com os dias restantes. Desmarcada, o período aquisitivo fica suspenso durante as férias coletivas.)
- **Calcular Licença Remunerada para funcionários com mais de 1 ano:** (Marcada, quando o colaborador com mais de 1 ano não tem saldo suficiente, o sistema completa os dias com licença remunerada ou distribui o saldo entre períodos, podendo gerar dois cálculos na mesma referência. Desmarcada, todos recebem apenas férias.)
- **Ativo** e **Quita resíduos menores ou iguais que (Dias):** (Quando Ativo está marcado, informe a quantidade de dias. O sistema quita automaticamente saldos pequenos de férias e ajusta os dias de férias, a data de retorno e o período aquisitivo. Essa configuração fica indisponível quando Mantém Períodos Aquisitivos em Férias Coletivas está marcada.)

**Férias individuais**

**Deverá ser preenchido de acordo com a empresa.**

- **Abono Pecuniário proporcional ao período de gozo:** (Exibida quando o parâmetro **Proporcionaliza abono por período gozado FPABONOLIMITADO** está desligado. Marcada, os dias de abono ficam limitados a ⅓ dos dias de férias. Se o limite for ultrapassado no cálculo de férias, o sistema apresenta a mensagem "Total de dias de abono informado ultrapassou o limite de ⅓ das férias". Os dias de abono também respeitam o parâmetro **FPABONO – Valor Máximo de Abono Pecuniário**, com a mensagem "Total de dias de abono ultrapassou o limite de X dias".)
- **Possibilidade de cálculo apenas com pagamento de abono:** (Permite pagar o abono pecuniário sem dias de gozo.)
- **Calcula Férias Proporcionais por Período Aquisitivo:** (Marcada, considera o período aquisitivo na rescisão. Desmarcada, considera 1/12 por mês com pelo menos 15 dias trabalhados.)
- **Lançar Parte das Férias como Adiantamento:** (Para recolher o INSS na competência do gozo, utilize Sim e Debitar no mês seguinte.)
- **Feriados não computados nas férias:** (Marcada, os feriados no período de férias não são descontados do saldo.)

#### 4. Configurar aviso prévio (Propriedades > Aviso Prévio)

- O aviso prévio deverá ser preenchido conforme a empresa.

#### 5. Configurar médias (abas Médias e Médias Especiais)

- Defina, conforme a política da empresa, os critérios de cálculo das médias que serão consideradas no pagamento de férias, 13º salário e verbas rescisórias.

#### 6. Consultar o histórico

A aba **Histórico** exibe as configurações vigentes no fechamento de cada folha. É somente para consulta.

#### 7.Configurar o TRCT (aba TRCT)

Caso seja necessário, adicione eventos da folha de pagamento aos campos do TRCT. Os campos que possuem descrições padrão seguem as disposições da Portaria MTE nº 1.057/2012 e, portanto, não permitem alterações em suas descrições.

**Clique em Salvar (F7)**

####
