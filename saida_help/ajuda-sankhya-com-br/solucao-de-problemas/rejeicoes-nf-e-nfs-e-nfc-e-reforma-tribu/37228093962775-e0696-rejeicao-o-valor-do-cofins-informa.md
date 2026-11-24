---
id: "37228093962775"
titulo: "E0696 Rejeição: O valor do Cofins informado não corresponde ao resultado da BC Pis/Cofins x Alíquota Cofins, que foram informados na DPS."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/37228093962775-E0696-Rejei%C3%A7%C3%A3o-O-valor-do-Cofins-informado-n%C3%A3o-corresponde-ao-resultado-da-BC-Pis-Cofins-x-Al%C3%ADquota-Cofins-que-foram-informados-na-DPS"
trilha: "Solução de Problemas > Rejeições: NF-e / NFS-e / NFC-e - Reforma tributária "
atualizado_em: "2026-10-30T12:42:26Z"
rotulos: ["Configuração", "NF-e", "Alíquotas de COFINS", "Impostos", "NFS-e", "Erro", "Artigo atualizado KCS", "Base de Cálculo do PIS/COFINS", "DPS", "BC Pis/Cofins x Alíquota Cofins", "Cofins informado não corresponde ao resultado da BC", "O valor total do COFINS informado no documento fiscal não corresponde", "Alíquota de COFINS incorreta ou não cadastrada", "Base de Cálculo do PIS/COFINS calculada incorretamente", "Docs Eletrônicos - KCS"]
---

# E0696 Rejeição: O valor do Cofins informado não corresponde ao resultado da BC Pis/Cofins x Alíquota Cofins, que foram informados na DPS.

**MENSAGEM**

E0696 Rejeição: O valor do Cofins informado não corresponde ao resultado da BC Pis/Cofins x Alíquota Cofins, que foram informados na DPS

**SITUAÇÃO**

Ao emitir um documento fiscal eletrônico (NF-e, NFC-e ou NFSe) com informações da reforma tributária, o documento foi rejeitado pelo Portal nacional ou pelo portal da prefeitura com a mensagem E0696, indicando divergência no cálculo do Cofins. Esta divergência impede a autorização da nota fiscal.

**SOLUÇÃO**

Para corrigir esta rejeição, siga os passos abaixo:

**(1)Verifique inconsistências no Portal Nacional (Apenas para NFSe):**

Em casos de NFSe, o problema pode estar relacionado a um arredondamento incorreto pelo portal nacional. Se o erro afetar múltiplas notas, aguarde a normalização do portal.

**(2)Ative o parâmetro de envio de impostos mesmo quando não retidos (Apenas para NFSe):**

Caso o erro persista no envio de NFSe, acesse **"Preferências"** (Configurações >> Avançado >> Preferências) e ative o parâmetro "**Destacar impostos federais na NFS-e mesmo quando no ret"** (DESTIMPNRETIDO). Isso ajusta o cálculo para truncamento em vez de arredondamento e leva os valores dos impostos mesmo quando os mesmo não são retidos.

**(3)Valide as configurações no cadastro da empresa:**

- Acesse a tela **"Empresa"** (Comercial >> Preferências), na aba **"Documentos Fiscais Eletrônicos"**, sub-aba NFS-e.
- Ative a opção "Arredondamento de PIS/COFINS usando HALF EVEN"
- Gere novamente o lote da nota.

**(4)Recálculo e Testes:**

- Realize o cálculo manual para validar: Valor do COFINS = Base de Cálculo × (Alíquota ÷ 100).
- Duplique a nota fiscal ou redigite o item para aplicar as correções e gere um novo lote para transmissão.

**Observações:**

- O cálculo de **PIS e COFINS** é obrigatório para todas as movimentações.
- Certifique-se de que as configurações de dedução estejam alinhadas com a legislação vigente e orientação do contador.

**CAUSA**

A rejeição E0696 ocorre quando o valor do Cofins não corresponde ao resultado matemático entre base de cálculo e alíquota. As principais causas incluem:

- Divergências de arredondamento superiores a R$ 0,01 falhas de arredondamento no portal nacional (NFSe).
- Configurações inadequadas de dedução de impostos (ICMS, ISS) na base de cálculo.
- Ausência ou incorreção no cadastro de alíquotas de Cofins ou CST incompatível com PIS.
- Valores digitados manualmente na nota fiscal que divergem do cálculo automático.
