---
id: "44800952010647"
titulo: "Como configurar o Indicador de Doação para cálculo de IBS e CBS na NF-e e NFC-e"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e"
trilha: "Manual do Produto > Fiscal e Contábil > Reforma Tributária > Configurações gerais"
atualizado_em: "2026-11-05T15:42:10Z"
---

# Como configurar o Indicador de Doação para cálculo de IBS e CBS na NF-e e NFC-e

**Caminhos de acesso:**

- Comercial › Arquivo › Cadastros › Finalidade da Operação
- Livros Fiscais › Cadastros › Alíquotas de IBS
- Livros Fiscais › Cadastros › Alíquotas de CBS
- Comercial › Rotinas › Central de Vendas

**Versão mínima:** erpcore-module 5.27.0 + mgeliv-module 5.51.0

**Você encontra neste artigo:**

| [O que é e para que serve](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#o-que-%C3%A9-e-para-que-serve)  [Antes de começar](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#antes-de-come%C3%A7ar)  [Configure o Indicador de Doação na Finalidade da Operação](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#configure-o-indicador-de-doa%C3%A7%C3%A3o-na-finalidade-da-opera%C3%A7%C3%A3o) | [Vincule a classificação tributária nas Alíquotas de IBS e CBS](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#vincule-a-classifica%C3%A7%C3%A3o-tribut%C3%A1ria-nas-al%C3%ADquotas-de-ibs-e-cbs)  [Emita a nota com o item de doação](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#emita-a-nota-com-o-item-de-doa%C3%A7%C3%A3o)  [Pontos de atenção](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#pontos-de-aten%C3%A7%C3%A3o) |
| --- | --- |

## O que é e para que serve

O Indicador de Doação sinaliza, na Finalidade da Operação, que as operações vinculadas a ela são doações sujeitas ao indicador de doação (`indDoacao`) da NF-e e da NFC-e, exigido pela Lei Complementar 214/2025, Art. 6º, §2º. A Cartilha do Imposto sobre Bens e Serviços (IBS), no item 1.5, exige esse indicador tanto para a doação tributada a valor de mercado quanto para a doação com não incidência do IBS e da Contribuição sobre Bens e Serviços (CBS) — mas, até esta configuração, o sistema só identificava a doação com não incidência, pela classificação tributária 410003 ou 410026.

Use este processo para configurar o indicador uma única vez na Finalidade da Operação e deixar que ele seja aplicado automaticamente aos itens de doação na emissão. Esse processo não altera o cálculo do ICMS, do PIS, da COFINS, do IPI ou de outros tributos, nem se aplica à NFS-e.

## Antes de começar

Verifique se já existe uma Finalidade da Operação cadastrada para as operações de doação da empresa. Se não existir, cadastre-a antes de continuar — acesse [Cadastro Finalidade da Operação](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044599434).

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#sumario)

## Configure o Indicador de Doação na Finalidade da Operação

1. Acesse **Comercial › Arquivo › Cadastros ›** [**Finalidade da Operação**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044599434).
2. Localize a Finalidade usada nas operações de doação ou cadastre uma nova.
3. No campo **Indicador de Doação**, selecione **Opção pela tributação da doação a valor de mercado** ou **Opção pela não incidência na doação**, conforme a modalidade tributária adotada pela empresa.
4. Salve a Finalidade.

![Campo Indicador de Doação aberto na tela Finalidade da Operação, com as opções Nenhum, Opção pela tributação da doação…](https://ajuda.sankhya.com.br/hc/article_attachments/44801001123351)

Opções do campo Indicador de Doação na tela Finalidade da Operação (10/2026).

| **ℹ️ Nota**  Se você selecionar Opção pela não incidência na doação, vincule a classificação tributária 410003 ou 410026 às alíquotas de IBS e CBS dessa Finalidade — veja a próxima seção. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#sumario)

## Vincule a classificação tributária nas Alíquotas de IBS e CBS

Se a Finalidade usar Opção pela não incidência na doação, vincule a ela uma alíquota de IBS e uma de CBS com a classificação tributária 410003 ou 410026. Se usar Opção pela tributação da doação a valor de mercado, use a classificação tributária regular do produto doado, sem exigência adicional. O processo é igual para as telas de IBS e CBS.

1. Acesse **Livros Fiscais › Cadastros ›** [**Alíquotas de IBS**](https://ajuda.sankhya.com.br/hc/pt-br/articles/33820442146199).
2. Cadastre ou edite a alíquota vinculada à Finalidade de doação.
3. Caso a Finalidade use Opção pela não incidência na doação, informe a classificação tributária 410003 ou 410026.
4. Repita os passos 1 a 3 em **Livros Fiscais › Cadastros ›** [**Alíquotas de CBS**](https://ajuda.sankhya.com.br/hc/pt-br/articles/33822014543895).

| **⚠️ Atenção**  Se a Finalidade vinculada usa Opção pela não incidência na doação e a classificação tributária informada não é 410003 nem 410026, o sistema avisa sobre a inconsistência antes de salvar a alíquota — você pode ignorar o aviso e salvar mesmo assim. |
| --- |

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#sumario)

## Emita a nota com o item de doação

Na Central de Vendas, informe a Finalidade de doação no item correspondente. O sistema calcula o Indicador de Doação do item automaticamente, a partir da Finalidade efetiva, sempre que o IBS e a CBS são recalculados.

1. Acesse **Comercial › Rotinas ›** [**Central de Vendas**](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044612414).
2. Lance os itens da nota normalmente.
3. No item de doação, informe a Finalidade de doação configurada — ou informe-a no cabeçalho, se toda a nota for de doação.
4. Prossiga com a emissão da nota normalmente.

| **ℹ️ Nota**  O campo Indicador de Doação no item é somente leitura. Ele segue a Finalidade efetiva do item — a própria do item ou, se vazia, a do cabeçalho — e é refeito a cada novo cálculo do IBS e da CBS. |
| --- |

Para lançar venda e doação na mesma nota, informe a Finalidade de doação apenas nos itens doados — os demais itens mantêm a Finalidade original.

[↑ Voltar ao início](https://ajuda.sankhya.com.br/hc/pt-br/articles/44800952010647-Como-configurar-o-Indicador-de-Doa%C3%A7%C3%A3o-para-c%C3%A1lculo-de-IBS-e-CBS-na-NF-e-e-NFC-e#sumario)

## Pontos de atenção

Alterações feitas fora da Central de Vendas, como a edição direta do cabeçalho da nota, não recalculam o IBS, a CBS nem o Indicador de Doação. Para que o indicador reflita a Finalidade correta, altere a Finalidade pela Central de Vendas.

O Indicador de Doação se aplica apenas à NF-e e à NFC-e. Ele não afeta a Nota de Débito nem a emissão de NFS-e.
