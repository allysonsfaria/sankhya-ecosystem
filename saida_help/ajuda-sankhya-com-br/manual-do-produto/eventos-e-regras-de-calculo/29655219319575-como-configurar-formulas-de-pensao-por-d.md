---
id: "29655219319575"
titulo: "Como configurar fórmulas de pensão por dependente"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/29655219319575-Como-configurar-f%C3%B3rmulas-de-pens%C3%A3o-por-dependente"
trilha: "Manual do Produto > Pessoas+ > Configurações e Cadastros > Eventos e Regras de Cálculo"
atualizado_em: "2026-10-23T18:00:08Z"
rotulos: ["Configuração", "Eventos", "Fórmulas", "Integração Financeira", "Desconto", "Folha", "Dependentes", "eSocial", "Configuração Funcionários", "Pensão Alimentícia", "Pensionista", "IRRF"]
---

# Como configurar fórmulas de pensão por dependente

### Eventos

Antes de cadastrar as fórmulas, confira a configuração dos eventos de pensão alimentícia na tela **Eventos** (Pessoal+ > Cadastros). Cada evento de pensão (folha normal e rescisão, férias e 13º salário) deve ter:

- **Tipo:** Desconto.
- **Unidade:** Quantidade.
- **Sequência de cálculo:** 4, menor que a sequência do evento de IRRF da respectiva folha. Assim, a pensão é calculada antes do imposto e pode ser deduzida da base do IRRF.
- **Bases de cálculo:** na aba **Bases de Cálculo**, o evento deve estar vinculado à base de IRRF correspondente à folha, para que o valor da pensão seja deduzido do imposto:
  - **1904 - BASE IRRF:** eventos de pensão da folha normal, da rescisão e das férias;
  - **1906 - BASE IRRF - 13 SALARIO:** evento de pensão do 13º salário.

| **⚠️** **Atenção**  Se o evento de pensão tiver sequência de cálculo maior ou igual à do evento de IRRF, ou não estiver vinculado à base de IRRF, o imposto é calculado sobre a remuneração total, sem a dedução da pensão. Como resultado, o IRRF descontado fica maior do que o devido e o valor da pensão também pode ficar incorreto, porque as fórmulas consideram o imposto no cálculo.  📚 Para saber mais, acesse: [Erro no Cálculo de IRRF para Funcionário com Pensão Alimentícia](https://ajuda.sankhya.com.br/hc/pt-br/articles/39354152833431). |
| --- |

### Fórmulas

Essas **fórmulas representam uma sugestão de regra específica para cálculo de pensão alimentícia** com base na [Solução de Consulta COSIT nº 354/2014](https://normasinternet2.receita.fazenda.gov.br/#/consulta/externa/59828), que trata dos casos em que a decisão judicial determina que o valor da pensão seja definido como um percentual da remuneração após a dedução do Imposto de Renda Retido na Fonte (IRRF).

Nessa situação, considerando que a própria pensão pode ser deduzida da base de cálculo do imposto, cria-se uma relação de interdependência entre os valores. Para resolver essa dependência, a fonte pagadora deve utilizar uma fórmula matemática que permita calcular corretamente ambos os valores de forma simultânea.

Ressalta-se que a utilização dessas fórmulas depende da determinação expressa na decisão judicial. Caso a decisão estabeleça critérios diferentes, a regra de cálculo deverá ser personalizada para atender ao que foi definido judicialmente.

⚠️ As fórmulas auxiliares devem ser criadas antes das fórmulas principais.

#### 1 - Pensão Normal/Rescisão

Considere a legenda:

- **@E\_INSS** - Característica do evento de INSS calculado na folha;

  Caso seja MGEPessoal, ou o evento não possua característica, usar &E+código do evento (Exemplo &E9010).
- **@E\_DEPENDENTESIRRF** - Característica do evento de dedução de dependente calculado na folha;

  Caso seja MGEPessoal, ou o evento não possua característica, usar "&E+código do evento" (Exemplo &E999).
- **&FXXXX** - Código da fórmula auxiliar de pensão nas férias (Exemplo &F9570).

**XXXX - Auxiliar 1 Folha Normal**

| ((FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'M', QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'M', QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(12), &VLRSIMPLIRRF + @E\_INSS, @E\_DEPENDENTESIRRFFER))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (QueMovimento.INDICE/100)) / (1 - ((QueMovimento.INDICE/100)\* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))) |
| --- |

**YYYY - Pensão Folha Normal/Rescisão** (essa fórmula deverá ser associada ao evento de desconto de pensão)

| IF((&TIPFOL='N') OR (&TIPFOL='R'), ((FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'M', QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'M', QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(12), &VLRSIMPLIRRF + @E\_INSS, @E\_DEPENDENTESIRRFFER))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (QueMovimento.INDICE/100)) / (1 - ((QueMovimento.INDICE/100)\* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))),0) |
| --- |

**Fórmula Indice**

| QueMovimento.INDICE |
| --- |

#### 2- Pensão Folha de Férias

Considere a legenda:

- **@E\_PROVISAODEDESCONTOINSS** - Característica do evento de INSS calculado na folha;

  Caso seja MGEPessoal, ou o evento não possua característica, usar &E+código do evento (Exemplo &E9330).
- **@E\_DEPENDENTESIRRFFER** - Característica do evento de dedução de dependente calculado nas férias;

  Caso seja MGEPessoal, ou o evento não possua característica, usar "&E+código do evento" (Exemplo &E998).
- **&FXXXX** - Código da fórmula auxiliar de pensão nas férias (exemplo &F9570).

**XXXX - Auxiliar 1 Férias**

| ((FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'F', QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'F', QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(22), &VLRSIMPLIRRF + @E\_PROVISAODEDESCONTOINSS, @E\_DEPENDENTESIRRFFER))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (quemovimento.INDICE/100) / (1 - (quemovimento.INDICE/100)\* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))) |
| --- |

**YYYY - Pensão Folha Férias** (essa fórmula deverá ser associada ao evento de desconto de pensão)

| IF((&TIPFOL='F') , ((FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'F', QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'F', QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(22), &VLRSIMPLIRRF + @E\_PROVISAODEDESCONTOINSS, @E\_DEPENDENTESIRRFFER))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (quemovimento.INDICE/100)) / (1 - ((quemovimento.INDICE/100)\* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))),0) |
| --- |

**Fórmula Indice**

| QueMovimento.INDICE |
| --- |

#### 3 - Pensão Décimo Terceiro

Considere a legenda:

- **@E\_INSS13SALARIO** - Característica do evento de INSS calculado na folha;

  Caso seja MGEPessoal, ou o evento não possua característica, usar &E+código do evento (Exemplo &E9330).
- **@E\_DEPENDENTESIRRF13SAL** - Característica do evento de dedução de dependente calculado nas férias;

  Caso seja MGEPessoal, ou o evento não possua característica, usar "&E+código do evento" (Exemplo &E998).
- **&FXXXX** - Código da fórmula auxiliar de pensão nas férias (exemplo &F9570).

**XXXX - Auxiliar 1 Décimo Terceiro**

| ((FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'D', QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC, 'D', QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(13), &VLRSIMPLIRRF + @E\_INSS13SALARIO, @E\_DEPENDENTESIRRF13SAL))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (quemovimento.INDICE/100) / (1 - (quemovimento.INDICE/100)\* (FTF(2, 1, MemGetVar('BIrPen'), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))) |
| --- |

**YYYY - Pensão Décimo Terceiro** (essa fórmula deverá ser associada ao evento de desconto de pensão)

| IF((&TIPFOL='D') OR (&TIPFOL='R'), (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC,'D',QueMovimento.SEQUENCIA) - ((IF(MemSetVar('BIrPen', (FBASEPENSDEP(QueFuncionario.CODEMP, QueFuncionario.CODFUNC,'D',QueMovimento.SEQUENCIA) - IF(isBaseSimplificadaMP1171(13), &VLRSIMPLIRRF + @E\_INSS13SALARIO, @E\_DEPENDENTESIRRF13SAL))) > 0, MemGetVar('BIrPen'), 0) \* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100)) - FTF(2, 2,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB))) \* (quemovimento.INDICE/100) / (1 - ((quemovimento.INDICE/100)\* (FTF(2, 1,(MemGetVar('BIrPen') - &FXXXX), &REFEREPAGTO, QueFuncionario.TIPTAB)/100))),0) |
| --- |

**Fórmula Indice**

| QueMovimento.INDICE |
| --- |

**Planilha Conferência dos 7 cálculos**

[https://docs.google.com/spreadsheets/d/1IM2GOBjFBiWWMdtKEPBjOVntn6WdSi5B/editusp=sharing&ouid=115559160932353771197&rtpof=true&sd=true](https://docs.google.com/spreadsheets/d/1IM2GOBjFBiWWMdtKEPBjOVntn6WdSi5B/edit)

---

#### Artigos relacionados

- [Como cadastrar dependente para pensão alimentícia](https://ajuda.sankhya.com.br/hc/pt-br/articles/33792842489623)
- [Como configurar o desconto de pensão alimentícia no 13º salário?](https://ajuda.sankhya.com.br/hc/pt-br/articles/39285956235159)
- [Erro no Cálculo de IRRF para Funcionário com Pensão Alimentícia](https://ajuda.sankhya.com.br/hc/pt-br/articles/39354152833431)
- [Como realizar a verificação do cálculo do IRRF em férias com dedução de pensão](https://ajuda.sankhya.com.br/hc/pt-br/articles/39368852802327)
