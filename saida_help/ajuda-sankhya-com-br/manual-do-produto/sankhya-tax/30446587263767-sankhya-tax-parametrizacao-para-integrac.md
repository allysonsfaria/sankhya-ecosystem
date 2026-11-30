---
id: "30446587263767"
titulo: "Sankhya Tax - Parametrização para Integração NFS-e (Captura e Integração de NFS-e de Serviços Tomados)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Sankhya TAX"
atualizado_em: "2026-11-26T19:39:12Z"
rotulos: ["Configuração", "Fiscal", "Parceiro", "API", "INTEGRAÇÃO", "SERVIÇOS TOMADOS", "NOTA MODELO", "ASIS", "NFS-E", "KOLOSSUS"]
---

# Sankhya Tax - Parametrização para Integração NFS-e (Captura e Integração de NFS-e de Serviços Tomados)

```
 Módulo: Configurações > Rotinas     Versão disponível: A partir da 4.32
```

---

| **ℹ️ Nota**  A partir da versão 4.36, as NFS-e capturadas pelo Sankhya Tax chegam ao Portal de importação de XML. Para saber mais, acesse [Portal de importação de XML](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044594354-Portal-de-importa%C3%A7%C3%A3o-de-XML#importacaodenfsesankhyatax), seção **Importação de NFS-e (Sankhya Tax)**. |
| --- |

A **API de Importação de Notas Fiscais de Serviços Tomados** foi desenvolvida para **automatizar** o processo de importação de notas fiscais emitidas por fornecedores. Com essa integração, os dados fiscais são importados diretamente para o sistema de gestão, **eliminando a necessidade de inserção manual** e reduzindo erros.

O serviço ASIS captura as **Notas Fiscais de Serviços Tomados** e as envia para o **ERP Sankhya** de forma segura e eficiente.

#### Principais benefícios

- **Maior eficiência** na gestão de notas fiscais.
- **Redução de erros** causados por digitação manual.
- **Conformidade legal**, garantindo que os documentos sejam registrados corretamente.
- **Integração flexível**, permitindo adaptação a diferentes necessidades.
- **Escalabilidade**, acompanhando o crescimento da empresa.

#### Evita registros duplicados

Para garantir que cada documento seja registrado **apenas uma vez**, a API utiliza uma **chave única** formada pelos seguintes dados:

- **CNPJ do Prestador.**
- **Número da Nota.**
- **Número do RPS.**
- **Série do RPS.**
- **Data de Emissão.**

Essa estrutura impede inconsistências e duplicações, tornando o processo mais seguro e confiável.

|  |
| --- |
| **Como utilizar essa rotina?** |
| [Ativação do serviço de importação de NFS-e](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#ativacaodoserviodeimportaodenfse) |
| [Configurações ASIS](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#Configura%C3%A7%C3%B5es) |
| [NFS-e](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#NFS-e) |
| [A solução no ERP Sankhya](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#Asolu%C3%A7%C3%A3onoERPSankhya) |

---

### Ativação do serviço de importação de NFS-e

Para usar a importação de NFS-e, a licença da empresa precisa incluir dois produtos: **"IMPORTAÇÃO DE DOCUMENTOS ELETRÔNICOS/W"** e **"SANKHYA TAX CAPTURA DE NFSE"**. Para esclarecer dúvidas sobre a licença, entre em contato com o departamento Comercial da Sankhya. Com a licença em ordem, ative o serviço em três etapas, nesta ordem:

1. **Certificado digital A1 no Console NFe.** Cadastre o certificado A1 da empresa tomadora na tela **Console NFe**, aba **Registro de Certificados**. Para saber mais, acesse [Console NFe](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044597734-Console-NFe).
2. **Configurações Gateway.** Na tela **Configurações Gateway** (**Configurações › Avançado**), confira o **Endereço Sankhya** e salve o registro do ambiente. Se o ambiente estiver em rede restrita, libere no firewall os endereços do Gateway (IPs `144.22.228.211` e `144.22.217.141`). Para saber mais, acesse [Configurações Gateway](https://ajuda.sankhya.com.br/hc/pt-br/articles/10007620733463-Configura%C3%A7%C3%B5es-Gateway).
3. **Integração Sankhya Tax.**

   - Acesse **Configurações › Avançado › Configurações Gateway**, aba **Aplicações Vinculadas**. Vincule a aplicação de integração da ASIS, com **Status** ativo, e informe o **Cód. Usuário** de integração. Ao salvar, o sistema gera o token. Esse usuário aparece como **Usuário Importação** das NFS-e no Portal.
   - No Sankhya Tax, acesse **Gestão da Conta › Conectores › Sankhya**. Na tela **Integração - Sankhya**, abra **API Autenticação** e cole o token gerado em **Configurações Gateway** no campo **Token** (ambiente de produção) ou **Token Homologação** (ambiente de testes). Cada ambiente usa um token próprio.
   - Clique em **Salvar** e, em seguida, em **Checar conectividade** para confirmar a ligação entre o Sankhya Tax e o ERP.

![Tela Configurações Gateway com a aba Aplicações Vinculadas](https://ajuda.sankhya.com.br/hc/article_attachments/45336153942935)

Aba Aplicações Vinculadas em Configurações Gateway. Captura: 11/2026

![Tela Integração - Sankhya, no Sankhya Tax, na seção API Autenticação, com os campos Token e Token Homologação](https://ajuda.sankhya.com.br/hc/article_attachments/45336138709143)

Seção API Autenticação no Sankhya Tax. Captura: 11/2026

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#top)

### Configurações ASIS

As parametrizações iniciais acontecem por meio do Kolossus, na plataforma da ASIS.

Para configurar a integração NFS-e, siga estes passos:

- Acesse a opção **"Integração"** na sua **"Conta"** do Kolossus.
- Selecione a integração **Sankhya**.
- Preencha os campos de Autenticação e NFS-e, conforme descrito abaixo.

**Autenticação**

- **Token:** é necessário incluir o token na plataforma da ASIS. Para gerá-lo, acesse [Como realizar a autenticação](https://developers.asisprojetos.com.br/autenticacao.html) a e siga as instruções deste material.
- **Token Homologação:** este token é utilizado para a integração com o ambiente de homologação. Siga as mesmas orientações do material [Como realizar a autenticação](https://developers.asisprojetos.com.br/autenticacao.html).

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#top)

### NFS-e

**Nota Modelo**

A **Nota Modelo** reúne as informações do cabeçalho que a NFS-e não traz: **Tipo de Operação**, **Tipo de Negociação**, **Centro de Resultado**, **Natureza** e **Comprador**. O sistema a usa sempre que a preferência do campo estiver em **Modelo**.

1. Na tela **Modelo de Notas e Pedidos**, cadastre a Nota Modelo com os valores desejados.
2. No Sankhya Tax, acesse **Gestão da Conta › Conectores › Sankhya › NFS-e**, opção **Nota Modelo**.
3. Informe o CNPJ do prestador e o **Nº Único** da Nota Modelo.

![Tela Integração - Sankhya, no Sankhya Tax, com a seção Nota Modelo e o botão Adicionar campo](https://ajuda.sankhya.com.br/hc/article_attachments/45336144389527)

Seção Nota Modelo no Sankhya Tax. Captura: 11/2026

![Seção Nota Modelo do Sankhya Tax com os campos CNPJ e Nº Único](https://ajuda.sankhya.com.br/hc/article_attachments/45336138770711)

Campos CNPJ e Nº Único da Nota Modelo. Captura: 11/2026

![Tela Modelo de Notas e Pedidos com o campo Nro. Único em destaque](https://ajuda.sankhya.com.br/hc/article_attachments/45336144459799)

Campo Nro. Único na tela Modelo de Notas e Pedidos. Captura: 11/2026

O **n.º Único** pode ser localizado na tela [Modelo de Notas e Pedidos](https://ajuda.sankhya.com.br/hc/pt-br/articles/Modelo%20de%20Notas%20e%20Pedidos) dentro do **ERP Sankhya**.

![Imagem 6: A configuração da nota modelo, acontece dentro do ERP Sankhya. Para configurar um Modelo de Nota , consulte o artigo…](https://ajuda.sankhya.com.br/hc/article_attachments/30446587262615) A configuração da nota modelo, acontece dentro do ERP Sankhya. Para configurar um **Modelo de Nota**, consulte o artigo [Modelo de Notas e Pedidos](https://ajuda.sankhya.com.br/hc/pt-br/articles/360051706514-Modelo-de-Notas-e-Pedidos).

**Integração Automática ASIS**

Após parametrizar as **Notas Modelo**, é necessário ativar a opção **"Integração Automática"** no Portal Kolossus.

- **Quando ativada**: todas as **NFS-e** capturadas pelo **Kolossus** serão **automaticamente enviadas** para o **ERP Sankhya**.
- **Quando desativada:** a integração **não ocorre** sem a intervenção manual.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#top)

### A solução no ERP Sankhya

Para que a integração ocorra sem erros, é necessário algumas configurações prévias. São elas:

- **Parâmetro** `APISERVASTREQ` ligado. Ele vem desligado por padrão.
- **Modelo de Nota:** um por empresa contendo as informações minímas de "Empresa", "TOP" e "Tipo de Negociação". A TOP deve ser de compra e configurada como "não calcula" impostos.
- **Prestador:** o Parceiro precisa ter um CNPJ único, ou seja, o mesmo CNPJ não pode estar vinculado a mais de um parceiro. Além disso, o tipo de parceiro deve estar configurado como Fornecedor. Caso essas condições não sejam atendidas, a importação da NFS-e pode falhar. Por isso, é importante revisar e corrigir o cadastro antes de realizar a integração.
- **Serviço:** é necessário informar o código do serviço conforme a regra do município. Esse código pode ser baseado na Lei Complementar n° 116, que é uma lista federal de atividades de prestação de serviço, ou em um código específico definido pelo próprio município. Essa informação é essencial para a correta identificação do serviço a ser escriturado. Essa informação deve ser inserida no campo **"Tipo de Serviço"** do Cadastro do Serviço. O sistema conta só os dígitos do código recebido: até 4 dígitos (ou código ausente) usa o **Tipo de Serviço**; mais de 4 dígitos, como no Padrão Nacional (por exemplo, 1.05.01.01), usa o **Código Classificação Tributária Nacional**, na seção **Reforma Tributária** do cadastro do serviço; sem resultado, usa o **Cód. Trib. Município NFS-e**. O sistema mantém os zeros à esquerda.

![Imagem 7: É importante garantir que não existam múltiplos serviços cadastrados com o mesmo item da lista da Lei Complementar n°…](https://ajuda.sankhya.com.br/hc/article_attachments/30446587262615) É importante garantir que não existam múltiplos serviços cadastrados com o mesmo item da lista da Lei Complementar n° 116, pois isso pode impedir o sistema de identificar corretamente qual serviço deve ser escriturado quando há duplicidade de código.

![Cadastro de Serviço, aba Impostos, com os campos Tipo de Serviço e Código Classificação Tributária Nacional em destaque](https://ajuda.sankhya.com.br/hc/article_attachments/45336138918935)

Campos do cadastro do serviço que o sistema usa para localizar o serviço. Captura: 11/2026

Ocorrendo a importação da NFS-e, os documentos podem ser acessados nas seguintes telas do **ERP Sankhya**:

**(1)** [**Portal de importação de XML**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044594354-Portal-de-importa%C3%A7%C3%A3o-de-XML)

A NFS-e aparece na grade com o status **Pendente**. Depois de conferida e processada, segue para a **Central de Compras**. Com a preferência **Processar automaticamente** ligada, o sistema processa sem ação sua as notas sem divergência e com TOP que não exige pedido.

Para finalizar a escrituração, é necessário abrir o documento, conferir as informações e confirmar a nota.

**(1)** [**Central de Compras**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360045106793-Central-de-Compras)

Ao acessar a nota na **Central de Compras**, você encontrará no campo **Observação** uma identificação de que o documento foi **importado via API**.

![Imagem 9: Observações importantes:](https://ajuda.sankhya.com.br/hc/article_attachments/30446587262615) **Observações importantes:**

- Todas as **notas importadas via API** terão essa observação.
- Dentro do campo de observação, será exibida a seção **"Valores dos impostos retidos conforme análise ASIS"**, permitindo comparar os valores calculados na nota conforma a configuração do sistema com a análise tributária dos impostos realizada pela ASIS.

Após realizar as verificações e ajustes necessários, o documento pode ser confirmado para que a escrituração seja finalizada. Esse processo garante que todas as informações foram corretamente importadas e validadas, evitando, erros na contabilização e no cumprimento das obrigações fiscais. Uma vez confirmado, o documento segue para as próximas etapas dentro do ERP, permitindo sua utilização nos relatórios e demais processos financeiros da empresa.

[[voltar ao topo]](https://ajuda.sankhya.com.br/hc/pt-br/articles/30446587263767-Sankhya-Tax-Parametriza%C3%A7%C3%A3o-para-Integra%C3%A7%C3%A3o-NFS-e-Captura-e-Integra%C3%A7%C3%A3o-de-NFS-e-de-Servi%C3%A7os-Tomados#top)
