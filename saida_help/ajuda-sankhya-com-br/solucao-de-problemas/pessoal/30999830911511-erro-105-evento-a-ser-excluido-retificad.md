---
id: "30999830911511"
titulo: "Erro 105 - Evento a ser excluído/retificado não localizado na base do eSocial"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/30999830911511-Erro-105-Evento-a-ser-exclu%C3%ADdo-retificado-n%C3%A3o-localizado-na-base-do-eSocial"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-18T14:33:06Z"
rotulos: ["Configuração", "Eventos", "Atualização", "eSocial", "Central do eSocial", "Erro 105", "Evento a ser excluído/retificado", "não localizado na base do eSocial", "Erro", "Artigo atualizado KCS", "Sankhya RH - KCS"]
---

# Erro 105 - Evento a ser excluído/retificado não localizado na base do eSocial

**Mensagem**

Erro 105 -  O evento a ser excluído/retificado (alterado) não foi localizado na base de dados do eSocial. Ação Sugerida: Verifique se o número do recibo informado no evento corresponde ao número do recibo do evento original. Preencha com o número do recibo do arquivo a ser retificado.

**Situação**

Esta mensagem ocorre ao tentar enviar eventos de alteração do eSocial, especialmente os eventos **"S-1010"** (Tabela de Rubricas), **"S-1000"** (Informações do Empregador) e **"S-1005"** (Tabela de Estabelecimentos, Obras ou Unidades de Órgãos Públicos)), podendo outros eventos apresentar o mesmo erro. O erro aparece quando o sistema não consegue localizar o recibo original do evento que está sendo retificado, o que pode ocorrer após a atualização ou reconfiguração do certificado digital da empresa, ao realizar alterações em rubricas que o sistema não localiza na base do eSocial ou quando a data de início de validade informada é anterior à do último envio do evento ao eSocial.

**Solução**

Para corrigir o erro 105 no envio de eventos do eSocial, siga os passos abaixo:

**(1)** Acesse a tela **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial) e localize o evento que apresenta o erro.

**(2)** Desmarque a opção **"Utilizar a Data de Início Padrão do Sistema"**.

**(3)** Informe manualmente a **"Data de início de validade"** correta. Esta data deve corresponder à competência em que o evento foi originalmente enviado ou a uma data atual/futura válida (ex: 01/2025). Certifique-se de que a data não seja anterior ao cadastro da empresa no eSocial.

- **Verifique a validade do último envio:** se o último envio do evento ao eSocial tiver validade posterior à data que você pretende informar, o eSocial não reconhece o recibo, pois o evento ainda não existia naquela data. Nesse caso, informe uma validade **posterior** à do último envio. Por exemplo, se o último envio possui validade 07/2026, informe 08/2026 em vez de 01/2026.

**(4)** Caso o evento tenha sido excluído manualmente no portal do eSocial, envie o evento a partir da competência anterior à exclusão.

**(5)** Gere novamente o evento com a nova data informada e realize o envio ao eSocial para verificar se foi recepcionado com sucesso.

![Alterar data envio eSocial](https://ajuda.sankhya.com.br/hc/article_attachments/31001140248215)

**Causa**

O erro 105 ocorre quando o sistema tenta retificar um evento utilizando uma data de vigência diferente daquela existente na base do eSocial. As principais causas incluem:

- **Data de vigência incorreta:** Inconsistência entre a data do evento no sistema e a data registrada no eSocial.
- **Validade anterior ao último envio:** O evento é enviado com validade anterior à do último envio registrado no eSocial (ex.: envio com validade 01/2026 quando o último envio possui validade 07/2026). Como o evento ainda não existia na data informada, o eSocial não reconhece o recibo.
- **Exclusão manual no portal:** O evento foi excluído diretamente no portal do eSocial, tornando o recibo original inválido ou inexistente.
- **Recibo não localizado:** O número do recibo não corresponde ao evento original devido a configurações obsoletas.
- **Atualização de certificado:** Reconfigurações do certificado digital podem gerar pendências com datas que o sistema não consegue validar contra os envios anteriores.
- **Alterações de incidência:** Ajustes em rubricas que geraram eventos de retificação com datas incompatíveis.
