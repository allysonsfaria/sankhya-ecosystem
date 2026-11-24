---
id: "44887556336023"
titulo: "Como fica o IRRF do 13º salário sobre o aviso prévio indenizado"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado"
trilha: "Manual do Produto > Pessoas+ > Encargos e Obrigações Legais > Regras de IRRF e Incidências"
atualizado_em: "2026-11-09T18:47:10Z"
rotulos: ["Eventos", "eSocial", "Rescisão", "API", "13º Salário", "Contrato Intermitente", "S-1010", "Imposto de Renda", "Pessoal+", "Pessoas+", "S-1210", "ID: br.com.sankhya.rh.CadastroEventos", "IRRF", "S-1299", "Cadastro de Eventos", "Incidência de IRRF", "CODINCIRRF", "Eventos Personalizados", "S-1298", "Incidência 74", "Rescisão Complementar", "Décimo Terceiro", "Aviso Prévio Indenizado", "Lei 12.506", "IRRF 13º", "Tributação Exclusiva", "Incidência 12", "Rendimento Tributável", "BASEIRRF13SALARIO", "13SALARIOAPI", "13SALARIOLEI12506", "MEDIA13SALARIOLEI12506", "COSIT 188/2026", "Cálculo da Rescisão", "13º Salário API", "Incidência p/ IRRF", "Base IRRF 13º Salário", "MEDIAS13SALARIOAPI", "13APIINTERMITENTE", "AJUSTE13SALRIOAPI"]
---

# Como fica o IRRF do 13º salário sobre o aviso prévio indenizado

**Módulo:** Pessoal+
**Caminho de Acesso:** Pessoal+ > Cadastros > Eventos
**ID da Tela:** br.com.sankhya.rh.CadastroEventos

---

### Sumário

- [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#o-que-e)
- [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#antes-de-comecar)
- [Jornada de Uso](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#jornada)
  1. [Conferir os eventos padrão](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa1)
  2. [Ajustar os eventos personalizados](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa2)
  3. [Enviar o S-1010 com nova validade](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa3)
  4. [Recalcular as rescisões em aberto](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa4)
  5. [Corrigir as rescisões já enviadas ao eSocial](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa5)
- [Pontos de Atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#pontos-de-atencao)
- [Perguntas frequentes](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#faq)

---

### O que é e para que serve

Quando o aviso prévio é indenizado, o colaborador recebe na rescisão o **13º salário proporcional ao período do aviso** (13º API).

A Receita Federal tratou dessa parcela na **[Solução de Consulta COSIT nº 188/2026](https://normasinternet2.receita.fazenda.gov.br/#/consulta/externa/153828)**, vigente desde **29/09/2026**. Segundo esse entendimento, o 13º API mantém a natureza de **gratificação natalina**, ou seja, de remuneração. Ele **não vira indenização** por ser pago junto com o aviso prévio indenizado. Por isso, o 13º API:

- é **tributado pelo IRRF junto com o 13º salário**, de forma **exclusiva na fonte**;
- **não pode ser classificado como rendimento isento ou indenizatório**.

Os eventos padrão de 13º API vêm configurados para seguir essa regra:

| Configuração | Onde fica no evento | Como estava | Como fica |
| --- | --- | --- | --- |
| **Incidência p/ IRRF** | Aba **eSocial** | 74 – Indenização e rescisão de contrato (isento) | **12 – Rendimento tributável – 13º salário** |
| **IRRF** | Aba **Avançado** | Não Incide | **IRRF 13º** |
| **Base de cálculo** | Aba **Bases de Cálculo** | Não compunha a base do IRRF do 13º | Compõe a **1906 – Base IRRF – 13º Salário** |

Na prática:

- o **IRRF do 13º salário** da rescisão passa a considerar o valor do 13º API;
- o eSocial recebe o 13º API como **rendimento tributável do 13º salário**, e não mais como indenização isenta.

**Eventos ajustados**

| **⚠️ Atenção**  Faça a busca pela **característica** do evento, pois o código pode ser diferente na sua base. |
| --- |

| Código | Descrição do evento | Característica |
| --- | --- | --- |
| 203 | 13° Salário - API | 13SALARIOAPI |
| 212 | Médias 13° Salário API | MEDIAS13SALARIOAPI |
| 241 | 13° Salário - Lei 12506 | 13SALARIOLEI12506 |
| 246 | Média 13° Salário - Lei 12506 | MEDIA13SALARIOLEI12506 |
| 264 | 13° API Intermitente | 13APIINTERMITENTE |
| 335 | Ajuste 13 Salário - API | AJUSTE13SALRIOAPI |

| ℹ️ **Nota**  Os eventos **201 – Aviso Prévio Indenizado** e **208 – Médias de Aviso Prévio Indenizado** não mudam. Eles continuam com a incidência **74**, porque o aviso prévio indenizado é uma indenização. A mudança vale só para o 13º salário calculado sobre o período do aviso. |
| --- |

### Antes de começar

- Tenha acesso à tela **Eventos** (Pessoal+ > Cadastros).
- Verifique se a empresa usa **eventos personalizados** de 13º API, por exemplo cópias dos eventos da tabela acima. Eventos personalizados não recebem o ajuste automaticamente e precisam ser alterados à mão, conforme a [etapa 2](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa2).

### Jornada de Uso

#### 1. Conferir os eventos padrão

Os eventos padrão são ajustados automaticamente na atualização do Pessoal+, inclusive a inclusão na base **1906 – Base IRRF – 13º Salário**. Para conferir:

1. Acesse **Pessoal+ > Cadastros > Eventos**.
2. Busque o evento pela característica, por exemplo **13SALARIOAPI**.
3. Na aba **eSocial**, confira se o campo **Incidência p/ IRRF** está com **12 – Rendimento tributável – 13º salário**.
4. Na aba **Avançado**, confira se o campo **IRRF** está com **IRRF 13º**.
5. Na aba **Bases de Cálculo**, confira se o evento compõe a base **1906 – Base IRRF – 13º Salário**.

Repita a conferência para os demais eventos da [tabela](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#o-que-e).

Se a base 1906 não aparecer, o evento não está padronizado. Nesse caso, inclua a base manualmente, como na [etapa 2](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa2).

#### 2. Ajustar os eventos personalizados

Se a empresa usa eventos personalizados de 13º API, abra cada um na tela **Eventos** e aplique a mesma configuração dos eventos padrão:

1. Na aba **eSocial**, altere a **Incidência p/ IRRF** para **12 – Rendimento tributável – 13º salário**.
2. Na aba **Avançado**, altere o campo **IRRF** para **IRRF 13º**.
3. Na aba **Bases de Cálculo**, inclua a base **1906 – Base IRRF – 13º Salário**.
4. Salve o evento.

📚 Consulte: [Cadastro de Eventos](https://ajuda.sankhya.com.br/hc/pt-br/articles/33041194565911).

#### 3. Enviar o S-1010 com nova validade

O sistema **não envia sozinho** a alteração dessas rubricas ao eSocial. Pela **Central do eSocial**:

1. Gere o **S-1010 (Tabela de Rubricas)** de alteração dos eventos ajustados, padrão e personalizados.
2. Informe a **data de início de validade a partir de 09/2026**, mês em que a COSIT nº 188/2026 entrou em vigor.
3. Envie o evento ao eSocial.

📚 Consulte: [Como enviar o evento S-1010 (Tabela de Rubricas) com nova validade no eSocial](https://ajuda.sankhya.com.br/hc/pt-br/articles/37825585095447).

#### 4. Recalcular as rescisões em aberto

As rescisões calculadas antes do ajuste mantêm a configuração anterior e **não se atualizam sozinhas**. Recalcule as rescisões com aviso prévio indenizado que ainda não foram fechadas, para que o IRRF do 13º considere o 13º API.

#### 5. Corrigir as rescisões já enviadas ao eSocial

É recomendado ajustar as rescisões com aviso prévio indenizado **enviadas a partir de 29/09/2026**, data de vigência da COSIT nº 188/2026. Para cada referência afetada, envie os eventos nesta ordem:

1. **S-1298 (Reabertura):** reabra a referência no eSocial.
2. **S-1010 e S-1210:** envie a tabela de rubricas com a nova validade, conforme a [etapa 3](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa3), e os pagamentos (S-1210) corrigidos.
3. **S-1299 (Fechamento):** feche a referência novamente.

Se houver diferença no IRRF do 13º e não for possível recalcular a rescisão, calcule uma **rescisão complementar** com a diferença.

### Pontos de Atenção

- **O IRRF do 13º salário é calculado separado do salário.** O 13º API é somado aos demais valores de 13º da rescisão na base **1906 – Base IRRF – 13º Salário**, e o imposto é apurado sobre essa base, sem misturar com o saldo de salário.
- **Só o 13º sobre o aviso mudou.** O aviso prévio indenizado (201) e as médias do aviso (208) continuam isentos, com a incidência 74.
- **Eventos personalizados precisam de ajuste manual.** Sem o ajuste da [etapa 2](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa2), o 13º API calculado por um evento personalizado continua fora da base do IRRF do 13º.
- **O S-1010 não é enviado automaticamente.** Sem o envio da [etapa 3](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa3), o eSocial continua com a incidência anterior das rubricas.

### Perguntas frequentes

**1. Por que o IRRF da rescisão ficou maior depois da atualização?**

Porque o 13º salário sobre o aviso prévio indenizado passou a compor a base do IRRF do 13º. Antes, essa parcela era tratada como isenta e ficava fora do cálculo do imposto.

**2. O aviso prévio indenizado também passou a ter IRRF?**

Não. Só o 13º salário calculado sobre o período do aviso mudou. O aviso prévio indenizado continua isento, com a incidência 74.

**3. Preciso alterar os eventos padrão manualmente?**

Não. Os eventos padrão são ajustados na atualização do Pessoal+. Basta conferir a configuração, conforme a [etapa 1](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa1). O ajuste manual só é necessário nos eventos personalizados.

**4. Como identifico um evento personalizado de 13º API?**

Na tela **Eventos**, procure eventos que não são padrão e que calculam o 13º salário sobre o aviso prévio indenizado, por exemplo cópias dos eventos 203 ou 212. Confira a característica e a fórmula do evento.

**5. Preciso corrigir as rescisões enviadas antes da atualização?**

É recomendado corrigir as rescisões enviadas a partir de **29/09/2026**, data de vigência da COSIT nº 188/2026, conforme a [etapa 5](https://ajuda.sankhya.com.br/hc/pt-br/articles/44887556336023-Como-fica-o-IRRF-do-13%C2%BA-sal%C3%A1rio-sobre-o-aviso-pr%C3%A9vio-indenizado#etapa5).

**6. A rescisão já foi paga. Como acerto a diferença do IRRF do 13º?**

Se não for possível recalcular a rescisão, calcule uma **rescisão complementar** com a diferença do IRRF do 13º.
