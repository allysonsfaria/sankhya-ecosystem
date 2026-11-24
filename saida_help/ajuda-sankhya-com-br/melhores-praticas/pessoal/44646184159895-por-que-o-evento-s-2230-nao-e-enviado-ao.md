---
id: "44646184159895"
titulo: "Por que o evento S-2230 não é enviado ao eSocial quando há afastamentos com datas conflitantes?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646184159895-Por-que-o-evento-S-2230-n%C3%A3o-%C3%A9-enviado-ao-eSocial-quando-h%C3%A1-afastamentos-com-datas-conflitantes"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-17T12:37:19Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Por que o evento S-2230 não é enviado ao eSocial quando há afastamentos com datas conflitantes?

O envio do S-2230 falha quando as datas dos afastamentos do trabalhador estão duplicadas ou sobrepostas?

O evento S-2230 comunica ao eSocial os afastamentos temporários do trabalhador. Se o cadastro tiver **dois afastamentos com a mesma data de início** ou **períodos que se sobrepõem**, o envio do evento pode ser impedido. A correção é **ajustar as datas no cadastro do afastamento** e gerar o evento novamente.

### Como identificar o conflito de datas

Compare as datas de início e término de todos os afastamentos do trabalhador.

Verifique principalmente dois cenários:

- **Mesma data de início:** dois afastamentos começam no mesmo dia, mas têm datas de término diferentes. Isso é comum quando o segundo afastamento é a continuação do primeiro (por exemplo, os 15 primeiros dias e o período seguinte).
- **Sobreposição de períodos:** o afastamento seguinte começa antes do término do anterior.

### Como corrigir o cadastro e reenviar o evento

Siga o passo a passo:

**(1)** Acesse o cadastro de afastamentos do trabalhador, Ocorrências (Pessoal+ » Rotinas Folha » Ocorrências) e liste todos os afastamentos, com as datas de início e término.

**(2)** Identifique os afastamentos com a **mesma data de início** ou com **períodos sobrepostos**.

**(3)** Ajuste a **data de início do afastamento posterior** para o **dia seguinte ao término do afastamento anterior**, mantendo o histórico real do trabalhador.

**(4)** Na **"Central do eSocial"** (Pessoal+ » Rotinas Folha » Central do eSocial), gere novamente o evento **S-2230** e envie-o ao eSocial.

**(5)** Confirme na **"Central do eSocial"** se o evento foi recepcionado com sucesso. Se houver outro conflito de datas, repita o ajuste e o reenvio.

### Exemplos de ajuste

**Mesma data de início:** o trabalhador tinha dois afastamentos iniciados no mesmo dia. O primeiro terminava em 17/09/2024 e correspondia aos 15 primeiros dias. O segundo era a continuação e terminava em 14/07/2025. A data de início do segundo foi alterada para **18/09/2024**, e o S-2230 foi recepcionado com sucesso.

**Sobreposição de períodos:** um afastamento ia de 01/08/2025 a 30/09/2025, e o seguinte de 29/09/2025 a 28/11/2025. A data de início do segundo foi alterada para **01/10/2025**, eliminando a sobreposição, e o S-2230 foi recepcionado com sucesso.
