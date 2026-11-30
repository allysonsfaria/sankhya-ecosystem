---
id: "45175909479703"
titulo: "Vencimento digitado na nota de compra é recalculado na confirmação da nota"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45175909479703-Vencimento-digitado-na-nota-de-compra-%C3%A9-recalculado-na-confirma%C3%A7%C3%A3o-da-nota"
trilha: "Dúvidas Frequentes > Financeiro"
atualizado_em: "2026-11-30T14:18:32Z"
rotulos: ["Artigo criado KCS", "Financeiro - KCS"]
---

# Vencimento digitado na nota de compra é recalculado na confirmação da nota

Por que o vencimento digitado manualmente na nota de compra é recalculado na confirmação da nota?

Quando o parâmetro **"Tipo alteração da Data Vencimento(TOP) na Central - TIPALTDTVENCCEN"** está **desabilitado**, o sistema **não mantém** o vencimento alterado manualmente. Ao liberar a nota, ele recalcula a data conforme o **tipo de negociação**, usando como base a data definida no parâmetro **"Data Base p/ Cálculo do Vencimento no Faturamento - DTCALCVENC"**. Por isso, a data digitada pelo responsável pelo lançamento é desconsiderada.

Com o parâmetro **"TIPALTDTVENCCEN"** habilitado, o sistema **mantém a data de vencimento** após a alteração manual.

### Como manter o vencimento digitado na liberação da nota

Habilite o parâmetro para que o sistema respeite a data informada.

**(1)** Acesse a tela **"Preferências"** (Configurações » Avançado » Preferências).

**(2)** Localize o parâmetro **"Tipo alteração da Data Vencimento(TOP) na Central - TIPALTDTVENCCEN"**.

**(3)** **Habilite** o parâmetro.

**(4)** Lance uma nova nota de compra, digite o vencimento manualmente, realize a confirmação da nota e **confirme se a data foi mantida**.

### O que acontece com o parâmetro desabilitado

Com o parâmetro **"TIPALTDTVENCCEN"** desabilitado, o sistema recalcula o vencimento conforme a data definida em **"DTCALCVENC"**. Esse recálculo ocorre mesmo que a configuração da TOP de compra tenha sido ajustada, pois o comportamento depende da preferência.
