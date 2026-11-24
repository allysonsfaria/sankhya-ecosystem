---
id: "37092183320087"
titulo: "Exemplos de cálculo do IRRF 2026 (Lei nº 15.270/2025)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/37092183320087-Exemplos-de-c%C3%A1lculo-do-IRRF-2026-Lei-n%C2%BA-15-270-2025"
trilha: "Manual do Produto > Pessoas+ > Encargos e Obrigações Legais > Regras de IRRF e Incidências"
atualizado_em: "2026-11-18T00:04:36Z"
rotulos: ["Cálculo", "Impostos", "Folha", "Lei n.º 15.270/2025", "IRRF", "Cálculo do IRRF 2026"]
---

# Exemplos de cálculo do IRRF 2026 (Lei nº 15.270/2025)

A [Lei n.º 15.270/2025](https://www.in.gov.br/web/dou/-/lei-n-15.270-de-26-de-novembro-de-2025-671614220) estabelece novas regras para isenção e redução do IRRF. A seguir, observe exemplos práticos de cálculo conforme a faixa de rendimentos tributáveis do colaborador.

- [Rendimentos dentro da faixa de isenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/37092183320087-Exemplos-de-c%C3%A1lculo-do-IRRF-2026-Lei-n%C2%BA-15-270-2025#h_01KCPGECHAHQH5KHPTMVV1VREM);
- [Aplicação do redutor legal para faixas intermediárias](https://ajuda.sankhya.com.br/hc/pt-br/articles/37092183320087-Exemplos-de-c%C3%A1lculo-do-IRRF-2026-Lei-n%C2%BA-15-270-2025#h_01KCPGECJ7TK1FJT1YT4V7MVP0);
- [Cálculo integral do imposto para rendimentos acima do limite de redução](https://ajuda.sankhya.com.br/hc/pt-br/articles/37092183320087-Exemplos-de-c%C3%A1lculo-do-IRRF-2026-Lei-n%C2%BA-15-270-2025#h_01KCPRFHX9061B3EME4A86ZQSQ).

Para os exemplos abaixo, usamos a Tabela de INSS e IRRF 2025.

| ℹ️ **Nota**  Para que o sistema aplique a isenção e o redutor do IRRF previstos na Lei nº 15.270/2025, confira antes de calcular a folha:   - **Tabela de isenção cadastrada:** na tela **Tabela de Faixas** (Pessoal+ > Cadastros), a tabela **7542 - Isenção IRRF** deve estar cadastrada para a referência do cálculo. Se a tabela não existir, use o botão de atualização da tela para importá-la. Se ela existir apenas para 01/2026, duplique os valores para as demais referências de 2026 pelo botão **Duplicar valores**. - **Data de pagamento:** a nova regra vale para folhas com data de pagamento a partir de 01/01/2026. Pagamentos com data até 31/12/2025 seguem a regra anterior, mesmo que a competência seja de 2026. - **Versão do módulo:** o cálculo do IRRF 2026 está disponível a partir da versão 5.72.4 do Pessoal+.   Se algum desses pontos não estiver correto, ajuste e calcule a folha novamente.  📚 **Para saber mais, acesse:** [Erro no Cálculo do IRRF 2026 - Sistema Busca Valores de Dezembro/2025](https://ajuda.sankhya.com.br/hc/pt-br/articles/39364067429143) e [Cadastro de Tabelas de Faixas](https://ajuda.sankhya.com.br/hc/pt-br/articles/36716586861335). |
| --- |

### Exemplo 1 – Rendimentos Tributáveis inferiores a R$ 5.000,00

#### Caso de uso

Este cenário se aplica quando o colaborador possui remuneração mensal composta por salário e adicionais, mas o **total de rendimentos tributáveis permanece abaixo do limite de isenção do IRRF** previsto na Lei n.º 15.270/2025.

É comum ocorrer em situações como:

- colaboradores com salário base mais baixo;
- pagamento esporádico de horas extras ou adicionais;
- mês sem comissões, prêmios ou valores variáveis elevados.

| **Exemplo de cálculo** | | |
| --- | --- | --- |
| **Rendimentos:** | (+) Salário: | R$ 2.900,00 |
| (+) Horas extras: | R$ 410,25 |
| (+) Reflexo de horas extras: | R$ 82,05 |
| (+) Adicional noturno: | R$ 265,40 |
| **Descontos e deduções:** | INSS: | R$ 332,32 |
| Desconto Simplificado: | R$ 607,20  ⚠️ Opção IRRF favorável ao colaborador |
| **Total de Rendimentos Tributáveis:** | | R$ 3.657,70 |
| **Base de cálculo do IRRF:** | | R$ 3.657,70 − R$ 607,20 = R$ 3.050,50  (R$ 3.050,50 × 15%) − R$ 394,16 = R$ 63,41  R$ 63,41 − R$ 312,89 (valor de dedução previsto em lei) |
| **Valor IRRF:** | | **R$ 0,00** |

✔️ **Resultado:** não há retenção de IRRF, pois o valor final permanece dentro da faixa de isenção.

### Exemplo 2 – Rendimentos Tributáveis entre R$ 5.000,01 e R$ 7.350,00

#### Caso de uso

Este caso se aplica quando o colaborador:

- ultrapassa o limite de isenção do IRRF;
- ainda se enquadra na **faixa de redução parcial** prevista pela Lei n.º 15.270/2025.

Situações comuns:

- pagamento de gratificações;
- mês com volume relevante de horas extras;
- comissões ocasionais que elevam a remuneração.

| **Exemplo de cálculo** | | |
| --- | --- | --- |
| **Rendimentos:** | (+) Salário: | R$ 6.200,00 |
| (+) Gratificação: | R$ 450,00 |
| **Descontos e deduções:** | INSS: | R$ 740,58  ⚠️ Opção IRRF favorável ao colaborador |
| Desconto Simplificado: | R$ 607,20 |
| **Total de Rendimentos Tributáveis:** | | R$ 6.650,00 |
| **Base de cálculo do IRRF:** | | R$ 6.650,00 - 740,58 = 5.909,42  (R$ 5.909,42 × 27,5%) - 908,73 = 716,36 |
| **Cálculo do redutor legal:** | | 978,61 - (0,133145 × 6.650,00) = 93,20 (valor de redução)  R$ 716,36 - 93,20 |
| **Valor IRRF:** | | **R$ 623,16** |

⚠️ **Resultado:** há retenção de IRRF, porém com aplicação do redutor legal, diminuindo o valor final do imposto.

### Exemplo 3 – Rendimentos Tributáveis acima de R$ 7.350,01

#### Caso de uso

Este caso se aplica quando o colaborador possui remuneração elevada e:

- ultrapassa o limite máximo de aplicação do redutor;
- está sujeito à **alíquota integral do IRRF**, sem benefício de isenção ou redução.

Situações comuns:

- pagamento de comissões altas;
- prêmios, bônus ou remuneração variável expressiva;
- cargos de maior remuneração mensal.

| **Exemplo de cálculo** | | |
| --- | --- | --- |
| **Rendimentos:** | (+) Salário: | R$ 8.400,00 |
| (+) Comissão: | R$ 380,00 |
| **Descontos e deduções:** | INSS: | R$ 951,61  ⚠️ Opção IRRF favorável ao colaborador |
| Desconto Simplificado: | R$ 607,20 |
| **Total de Rendimentos Tributáveis:** | | R$ 8.780,00 |
| **Base de cálculo do IRRF:** | | R$ 8.780,00 - 951,61 = 7.828,39  (R$ 7.828,39 × 27,5%) - 908,73 |
| **Valor IRRF:** | | **R$ 1.244,07** |

⚠️ **Resultado:** o imposto é calculado integralmente pela alíquota máxima, sem aplicação de redução prevista na lei.
